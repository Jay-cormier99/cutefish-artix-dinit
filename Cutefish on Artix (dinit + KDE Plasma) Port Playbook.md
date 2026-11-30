# Cutefish on Artix (dinit + KDE Plasma): Port Playbook

Prepared from the working session on an Artix VM, using rizitis's Slackware elogind port (PORTING.md and cutefish.SlackBuild) as the map. State as of 2026-11-29. Run each step and check its result before starting the next one.

## 1. Status

Working, tested in the VM after picking Cutefish at the SDDM login screen:

- The session starts: fastfetch reports Cutefish as the desktop and cutefish-compositor (Wayland) as the window manager.
- cutefish-filemanager opens.
- cutefish-settings opens and changes wallpaper and theme.
- Time zone and device name change and apply (needs esettingsd, step 9).

Also working: xdg-desktop-portal-cutefish. After installing it and rebooting, LibreWolf (GTK\_USE\_PORTAL=1, Ctrl+O) shows a Cutefish-style file chooser.

Also working: text-editor, system-monitor, calculator and preview (they open in the Cutefish session; their features were not exercised). video-player also works: it plays a test clip with picture and sound (section 11). qt-plugins also works: it loads, and konsole follows the Cutefish light and dark setting (section 11). Not built: cutefish-computer-use, and calendar (skipped for now).

Not tested: launching from a TTY by hand, menu bar / dock / launcher / control center behavior, lock screen, Wi-Fi / Bluetooth / sound controls, fingerprint, external monitor brightness, and replaying this playbook on a fresh install.

## 2. How the port works

- No C++ is patched. Everything is done in the build commands, on the cloned sources.
- elogind replaces systemd: libsystemd becomes libelogind in seven CMake files. elogind exports the sd-bus and sd-journal symbols the code uses (checked in the Slackware notes).
- There is no systemd --user bus and no journal, so cutefish-wayland-session gets a dbus-run-session fallback and writes its output to \~/.local/state/cutefish/session.log.
- systemd units and drop-ins are deleted from the staged tree. System services start by D-Bus activation: the D-Bus service files for ApplicationsFolder, Locales and Privacy, and the four filemanager session services, all have a plain Exec= line (checked).
- Only cutefish-privacy used StateDirectory=, so /var/lib/cutefish-privacy is created by hand.
- Every component is built with prefix /usr and libdir lib, and installed with DESTDIR into \~/cutefish-stage. Later components find earlier ones through CMAKE\_PREFIX\_PATH and PKG\_CONFIG\_PATH pointing at the stage.
- Three things the Slackware notes do not cover: seatd (for libseat), lzfse built from source, and esettingsd (provides timedate1, hostname1 and locale1 so Settings can change time zone and device name).

## 3. Prerequisites

- Fresh Artix with dinit, KDE Plasma, SDDM and elogind, with network access. The build linked libelogind.so.0 on the working VM.
- Disk: the working VM had a 15.8 GiB root that was 71% used (11.2 GiB) with sources, build trees and the stage. Allow 30 GiB or more (my suggestion, not tested).
- Skia (about 1 GB) and PDFium are downloaded during the build.

Packages confirmed needed in this run:

```
sudo pacman -S --needed base-devel git cmake ninja clang libheif wayland-protocols seatd
pkg-config --modversion libelogind libseat
```

Assumed but not confirmed: python (for the Skia fetch). Found already present by configure: harfbuzz, freetype2, fontconfig, icu, wayland-server 1.26. Expect to hit a few more missing -devel style packages on a fresh install; the configure error names them, so keep a list for the PKGBUILD.

Runtime services the Debian image lists (accountsservice, polkit, upower, udisks2, NetworkManager, bluez, power-profiles-daemon, PipeWire) were already there via Plasma on the working VM. Not verified one by one.

## 4. Playbook

### Step 1: clone the sources

```
cd ~
for r in cutefish-toolkit cutefish-framework cutefish-core cutefish-compositor icons wallpapers settings filemanager terminal xdg-desktop-portal-cutefish; do [ -d $r ] || git clone --depth 1 https://github.com/cutefishos/$r.git; done
for r in cutefish-toolkit cutefish-framework cutefish-core cutefish-compositor icons wallpapers settings filemanager terminal xdg-desktop-portal-cutefish; do echo $r $(git -C ~/$r rev-parse --short HEAD); done > ~/cutefish-commits.txt
```

These are shallow clones of the default branch, not pinned. The commits the working build used were not recorded, so the second command saves them this time. The upstream ISO's package list (nightly 20261128) shows toolkit 99bbba3, framework 14c7d57, core a4c6245, compositor 1c0a077, filemanager badb972, settings 922afd6, if you want to pin to those.

### Step 2: patch the sources

libsystemd to libelogind (safe to repeat):

```
cd ~
for f in cutefish-toolkit/CMakeLists.txt cutefish-core/common/CMakeLists.txt cutefish-core/session/CMakeLists.txt cutefish-core/appruntime/CMakeLists.txt cutefish-core/cutefish-services/CMakeLists.txt xdg-desktop-portal-cutefish/CMakeLists.txt settings/src/pages/bluetooth/page.cmake; do sed -i 's/IMPORTED_TARGET libsystemd)/IMPORTED_TARGET libelogind)/' $f; done
grep -rn libsystemd --include=CMakeLists.txt --include='*.cmake' cutefish-toolkit cutefish-core xdg-desktop-portal-cutefish settings | grep -v test
```

The grep should print nothing outside tests. If a component still asks for libsystemd at configure time, the error names the file.

Session script (NOT safe to repeat: a second run inserts the block twice):

```
head -3 ~/cutefish-core/session/cutefish-wayland-session
cat > /tmp/session-snippet <<'EOF'
if [ -z "$DBUS_SESSION_BUS_ADDRESS" ]; then
    exec dbus-run-session "$0" "$@"
fi
log="${XDG_STATE_HOME:-$HOME/.local/state}/cutefish/session.log"
mkdir -p "${log%/*}"
[ -f "$log" ] && mv -f "$log" "$log.old"
exec >"$log" 2>&1
EOF
sed -i '2r /tmp/session-snippet' ~/cutefish-core/session/cutefish-wayland-session
sed -n 1,14p ~/cutefish-core/session/cutefish-wayland-session
cd ~/cutefish-core && git diff > ~/session-dbus.patch
```

Line 2 of the original file is a comment, so the block lands after it and before the export lines. Check with the head and sed -n output.

### Step 3: fetch Skia and PDFium

These need network. The SlackBuild runs them from the parent directory:

```
cd ~
cutefish-toolkit/scripts/fetch-skia.sh
cutefish-framework/scripts/fetch-pdfium.sh
```

### Step 4: create the build helper

```
cat > ~/build-component.sh <<'EOF'
#!/bin/bash
set -e
STAGE=$HOME/cutefish-stage
export CMAKE_PREFIX_PATH=$STAGE/usr
export PKG_CONFIG_PATH=$STAGE/usr/lib/pkgconfig:$STAGE/usr/share/pkgconfig
c=$1
[ -n "$CLEAN" ] && rm -rf ~/$c/build
cmake -S ~/$c -B ~/$c/build -G Ninja -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF -DCMAKE_PREFIX_PATH=$STAGE/usr
cmake --build ~/$c/build -j$(nproc)
DESTDIR=$STAGE cmake --install ~/$c/build
rm -rf $STAGE/usr/lib/systemd $STAGE/lib/systemd
EOF
chmod +x ~/build-component.sh
```

Note: on the working VM, toolkit and framework were first configured in an earlier session and then re-run with prefix /usr, libdir lib and DESTDIR, without -G Ninja or the other flags in this script. The script matches what the SlackBuild does, but this exact form was not run for those two. Do not use CLEAN=1 on the toolkit: it throws away the Skia build (978 steps).

### Step 5: build in this order

Paste long commands as single lines. A wrapped line once split a filename in the middle.

```
~/build-component.sh cutefish-toolkit 2>&1 | tee ~/toolkit-build.log
~/build-component.sh cutefish-framework 2>&1 | tee ~/framework-build.log
~/build-component.sh cutefish-core 2>&1 | tee ~/core-build.log
mkdir -p ~/cutefish-stage/var/lib/cutefish-privacy
~/build-component.sh icons 2>&1 | tee ~/icons-build.log
find ~/cutefish-stage/usr/share/icons -type f -exec chmod 644 {} +
find ~/cutefish-stage/usr/share/icons -xtype l -delete
~/build-component.sh wallpapers 2>&1 | tee ~/wallpapers-build.log
~/build-component.sh cutefish-compositor 2>&1 | tee ~/compositor-build.log
```

The compositor fails at configure with "Package 'libseat' not found" if seatd is not installed (step in section 3). Wallpapers prints a warning about unused BUILD\_TESTING and CMAKE\_INSTALL\_LIBDIR, which is harmless. The cleanup on icons matches the SlackBuild (the theme ships executable files and dangling links).

lzfse is not in the Artix repos (pacman -Ss lzfse printed nothing). The filemanager requires it, so build it first and put it in the stage:

```
cd ~
curl -L -o lzfse-1.0.tar.gz https://github.com/lzfse/lzfse/archive/lzfse-1.0.tar.gz
echo "9d7ca44e6d3d2bdf4b82b0eb66c14922369b8b6fe2cf891187a77c6708b8d26c2c1b2ccddec6059e85dbbbb37c497419549f02812b5f34d06238ac246a8cf912  lzfse-1.0.tar.gz" | sha512sum -c
tar xf lzfse-1.0.tar.gz
cd ~/lzfse-lzfse-1.0
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_POLICY_VERSION_MINIMUM=3.5 -DBUILD_SHARED_LIBS=ON
cmake --build build
DESTDIR=$HOME/cutefish-stage cmake --install build
```

The checksum line must print OK. The policy flag is needed because lzfse declares an old cmake\_minimum\_required that CMake 4 refuses. Then:

```
~/build-component.sh filemanager 2>&1 | tee ~/filemanager-build.log
~/build-component.sh settings 2>&1 | tee ~/settings-build.log
~/build-component.sh xdg-desktop-portal-cutefish 2>&1 | tee ~/portal-build.log
```

The portal's D-Bus file has a plain Exec= line, so D-Bus can start it; its systemd user unit is removed by the helper script. The file chooser worked after installing it (step 7) and rebooting.

### Step 6: check the stage before installing

```
ls ~/cutefish-stage
find ~/cutefish-stage -path '*systemd*'
export LD_LIBRARY_PATH=$HOME/cutefish-stage/usr/lib
for f in ~/cutefish-stage/usr/bin/* ~/cutefish-stage/usr/libexec/*; do [ -x "$f" ] && ldd "$f" 2>/dev/null | grep 'not found' | sed "s|^|$(basename $f): |"; done
unset LD_LIBRARY_PATH
grep -n include ~/cutefish-stage/etc/pam.d/cutefish-auth
```

Expected: ls shows only etc, usr and var; the find prints nothing; the ldd loop prints nothing (on the working VM it printed nothing); the PAM file already includes system-auth, which Artix has, so no PAM edit is needed. The fingerprint PAM file uses pam\_fprintd.so and only matters if fprintd is installed.

### Step 7: install into the system

```
(cd ~/cutefish-stage && find . \( -type f -o -type l \) | sed 's|^\.||') > ~/cutefish-manifest.txt
sudo rsync -aK --chown=root:root ~/cutefish-stage/ /
sudo ldconfig
```

The manifest lists files and symlinks, not directories. To remove the install later, feed it to rm with xargs -a \~/cutefish-manifest.txt sudo rm -f (not tested). Redo this step after every component you add.

### Step 8: seatd

Installing the seatd package was enough to build the compositor; no seatd service was enabled in dinit. With elogind running, libseat should use its logind backend (not verified; if the compositor cannot open a DRM device, the log will say so).

### Step 9: esettingsd (time zone, hostname, locale)

Settings changes these through org.freedesktop.timedate1 and hostname1, which elogind does not provide. Without them, Settings accepts the change and nothing happens. The Artix package esettingsd (from the world repo) ships all three D-Bus services, started by D-Bus activation, plus the polkit policies. It writes /etc/localtime, /etc/hostname, /etc/locale.conf and /etc/machine-info, the same files Artix uses.

```
pacman -Qq blocaled && sudo pacman -R blocaled
sudo pacman -S esettingsd
dbus-send --system --print-reply --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.ListActivatableNames | grep -E 'timedate1|hostname1|locale1'
```

blocaled (stand-alone locale1 provider) was removed first because esettingsd ships the same locale1 service file; nothing required blocaled. Installing esettingsd without removing it first was not tested. All three names should be listed. Result on the working VM: time zone changed from Moncton to Bogota and back, and the device name applied after a polkit prompt. The set time automatically toggle probably does not work, since the daemon looks for an OpenRC service for NTP (not verified).

### Step 10: reboot and log in

Reboot so the system bus picks up the new org.cutefish.\* config. At the SDDM login screen pick the Cutefish session (installed as /usr/share/wayland-sessions/cutefish-wayland.desktop). The session log is \~/.local/state/cutefish/session.log, with the previous login in session.log.old. Check it:

```
grep -iE 'error|fail|cannot|denied|not found|systemd|no scope' ~/.local/state/cutefish/session.log | head -40
```

Launching by hand from a TTY with cutefish-wayland-session was never tested; the session output goes to the log file, so tail it from a second TTY.

## 5. Expected log noise

Seen in the working session and judged harmless:

- Crash reports: cannot open the journal (no systemd-coredump).
- AppRuntime: no systemd scope for \<app> (apps still start).
- MESA-EGL: failed to create dri2 screen, and libinput saying the system is too slow: the VM is probably rendering in software (not confirmed).
- appmenu-gtk-module missing: only affects the global menu for GTK apps.
- cmst and connman-gtk failed to start: probably autostart entries for programs not installed (cause not traced).
- A Qt portal registration message about the app ID.
- cutefish-filemanager failed to start appeared before the filemanager was installed, and is expected until then.

## 6. Open items

- Portal: only the file chooser was tested; Settings, Inhibit and ScreenCast (the other interfaces in cutefish.portal) were not.
- Terminal: built and working in the VM, see section 10.
- The other components from the Slackware COMPONENTS list (qt-plugins, text-editor, video-player, calendar, system-monitor, calculator, preview, cutefish-computer-use). Run the same libsystemd, sd\_\* and unit check on each before building. Computer-use is a Cargo build and its .cargo/config.toml points at Debian's offline crates.
- /usr/lib/modules-load.d/cutefish-ddc.conf is staged. Its contents were never read; it is probably for external monitor brightness (i2c-dev). How Artix loads modules at boot was not checked.
- The filemanager's FileManager1 service claims org.freedesktop.FileManager1, a name Dolphin also uses. Whether this causes conflicts was not tested.
- IBus versus fcitx5: upstream's Debian image ships fcitx5, the Slackware port used IBus. Not examined here. The Slackware notes also list two compositor bugs with Firefox (clipboard copy kills it; IBus key repeat). Not tested here.
- Check that mounting (USB, MTP, SMB, SFTP) works in the filemanager.

## 7. Errors hit and fixes

- Core install: permission denied on /usr/lib/systemd/user/xdg-document-portal.service.d. The install rule uses an absolute path, so a directory under a custom prefix does not help. Fix: configure with prefix /usr, install with DESTDIR, delete usr/lib/systemd from the stage.
- Compositor configure: libseat not found. Fix: sudo pacman -S seatd.
- Settings time zone and device name accepted but not applied. Fix: esettingsd (step 9).
- First session used \~/cutefish-prefix as the install prefix. Do not repeat that: runtime paths such as /usr/bin are baked into D-Bus and session files.
- Predicted but not hit on this run: filemanager needs lzfse (lzfse was built first).

## 8. What differs from the Slackware port

- libdir is lib, not lib64.
- udev rules stay in /usr/lib/udev/rules.d; the Slackware move to /lib/udev does not apply.
- PAM files already use system-auth; the Debian common-auth rewrite is not needed.
- Licenses stay in /usr/share/licenses (Arch convention), not moved to /usr/doc.
- modules-load.d is left in place for now.
- The Slackware notes did not cover the ApplicationsFolder service, the two PAM files (cutefish-auth and cutefish-auth-fingerprint), or the timedate1 / hostname1 gap.

## 9. Notes for the PKGBUILDs

- The SlackBuild puts everything into one package. Arch convention is one package per component, with the build order above becoming depends=() relationships.
- Skia and PDFium must be declared in source=() or fetched in prepare(); the fetch scripts need network.
- Dependencies to add: seatd, lzfse (new package, with the policy flag), esettingsd, libheif, wayland-protocols and clang as makedepends, plus whatever each configure error names.
- The session-script change and the seven libsystemd seds go in prepare(), or in a patch file.

## 10. Terminal and libghostty-vt (added after the first draft)

Result: cutefish-terminal builds, installs and opens in the VM, and commands work (user report). Open in Terminal from the file manager also works and opens cutefish-terminal. Search and shell integration were not individually tested.

Why this takes extra steps: the terminal needs a pkg-config module named cutefish-ghostty-vt, which is Cutefish's own packaging of libghostty-vt and does not exist on Artix. The Artix ghostty package is not usable and should not be installed: its two .pc files have the maintainer's build directory baked in, and it ships no library or headers. The terminal also needs Ghostty at tag vt-1.0.2. The v1.4.0 tag is too old: it lacks ghostty\_search\_select\_next and ghostty\_search\_select\_prev and ghostty\_formatter\_set, and it still uses the old setopt names for the key and mouse encoder functions. This was found by comparing the ghostty\_ names the terminal source calls with the headers.

### Step 10a: Zig

```
sudo pacman -S zig
zig version
```

It reported 0.17.1 on the working VM. Zig pulls in clang22, llvm22-libs, lld22 and compiler-rt22, about 700 MiB installed in total, so check free disk first: the VM root was at 78% before this and 88% at the worst point. Ghostty vt-1.0.2 needs Zig 0.17.0 or newer.

### Step 10b: build libghostty-vt

```
git clone --depth 1 --branch vt-1.0.2 https://github.com/ghostty-org/ghostty.git ~/ghostty-vt
cd ~/ghostty-vt
zig build -Demit-lib-vt -Doptimize=ReleaseFast --prefix $HOME/ghostty-vt-install 2>&1 | tee ~/ghostty-vt-build.log
find ~/ghostty-vt-install -name 'libghostty*'
```

Git prints a warning that the tag is not a commit. It is an annotated tag, and the checkout is the right commit. The ReleaseFast option is my choice, because Zig's default is a debug build. Zig downloads its dependencies, so it needs network and roughly 1 GB of temporary disk. A successful build prints nothing. The install has lib/libghostty-vt.so.1.0.2, lib/libghostty-vt.a, the headers, and pkg-config files in lib/pkgconfig (v1.4.0 used share/pkgconfig).

### Step 10c: provide the module name

```
cp ~/ghostty-vt-install/lib/pkgconfig/libghostty-vt.pc ~/ghostty-vt-install/lib/pkgconfig/cutefish-ghostty-vt.pc
PKG_CONFIG_PATH=$HOME/ghostty-vt-install/lib/pkgconfig pkg-config --cflags --libs cutefish-ghostty-vt
```

Use the shared libghostty-vt.pc, not the static one. The static file's Libs line is a bare path to the .a file, CMake puts it first on the link command, and the link then fails with hundreds of undefined ghostty\_ references. The shared file prints -I, -L and -lghostty-vt.

### Step 10d: let the helper script keep an existing PKG\_CONFIG\_PATH

```
sed -i 's|^export PKG_CONFIG_PATH=.*|&${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}|' ~/build-component.sh
grep PKG_CONFIG_PATH ~/build-component.sh
```

Run the sed once only; a second run appends the text again. If you rebuild the playbook from scratch, put this change into the helper script in step 4 instead.

### Step 10e: build the terminal

```
CLEAN=1 PKG_CONFIG_PATH=$HOME/ghostty-vt-install/lib/pkgconfig ~/build-component.sh terminal 2>&1 | tee ~/terminal-build.log
```

CLEAN=1 matters if an earlier configure cached the library location.

### Step 10f: runtime library, install, test

```
cp -a ~/ghostty-vt-install/lib/libghostty-vt.so.1 ~/ghostty-vt-install/lib/libghostty-vt.so.1.0.2 ~/cutefish-stage/usr/lib/
LD_LIBRARY_PATH=$HOME/cutefish-stage/usr/lib ldd ~/cutefish-stage/usr/bin/cutefish-terminal | grep -E 'ghostty|not found'
```

The ldd line should show libghostty-vt.so.1 resolved and nothing not found. Then repeat step 7 (manifest, rsync, ldconfig) and run cutefish-terminal inside the Cutefish session. The install strips build paths from the binary, so the terminal only finds the library if it is in the system library path.

Notes:

- The Slackware port edits the terminal's CMake line to link its own shared library. Here no edit is needed, because the module is provided under Cutefish's own name.
- Tags vt-1.0.0 and vt-1.0.1 also exist and were not tried; vt-1.0.2 worked.
- The Slackware notes say Open in Terminal in the file manager picks the first entry of \~/.config/xdg-terminals.list, and that cutefish-terminal.desktop must be in that file if another terminal entry would otherwise be chosen. On the working VM it opened cutefish-terminal without creating that file. If it ever opens something else, echo cutefish-terminal.desktop > \~/.config/xdg-terminals.list is the fix.

## 11. The smaller apps (added after the first draft)

Clone the remaining repositories and build the four that have no extra dependencies. All four built, installed and open in the Cutefish session on the working VM.

```
cd ~
for r in qt-plugins text-editor video-player calendar calculator preview system-monitor cutefish-computer-use; do [ -d $r ] || git clone --depth 1 https://github.com/cutefishos/$r.git; done
for c in calculator preview text-editor system-monitor; do ~/build-component.sh $c 2>&1 | tee ~/$c-build.log | tail -n 5; done
```

Then repeat step 7 (manifest, rsync, ldconfig). The installed programs are cutefish-calculator, cutefish-preview, cutefish-text-editor and cutefish-system-monitor.

Systemd audit of these repositories (the same check the Slackware to-do list asks for):

```
grep -rIlE 'libsystemd|sd_bus|sd_journal|systemd1|login1|timedate1|hostname1|SystemdService|systemctl|loginctl|journalctl' ~/<repo> --exclude-dir=.git --exclude-dir=tests
```

- qt-plugins, text-editor, calculator, preview and system-monitor: no matches.
- video-player (src/sleepinhibitor.cpp) calls login1 Inhibit with sleep and block; calendar (src/remindersmain.cpp) listens for the login1 PrepareForSleep signal. elogind provides login1. Not tested yet.
- cutefish-computer-use (src/session.rs) runs systemctl --user show-environment, which does not exist on Artix; the code falls back to an empty list instead of failing. It also runs busctl, which exists on Artix (/usr/bin/busctl, checked with command -v).
- Re-checking the older repositories for systemctl, loginctl and journalctl found only cutefish-core/session/application.cpp, which runs systemctl only if an executable with that name is found, and a developer test script in the compositor that is not installed.

Still to build (video-player and qt-plugins are done, see the subsections below): calendar (skipped for now, see the calendar notes at the end), and cutefish-computer-use (a Cargo build whose .cargo/config.toml points at Debian's offline crate registry and has to be removed).

### video-player (works)

```
~/build-component.sh video-player 2>&1 | tee ~/video-player-build.log | tail -n 15
```

It needs libmpv, which the mpv package provides (mpv 0.42.0 was already installed on the working VM). The installed binary does not list libmpv in ldd, because it loads libmpv.so at run time, so a window that opens does not prove playback works. Test it with a generated clip:

```
ffmpeg -loglevel error -y -f lavfi -i testsrc=duration=5:size=640x360:rate=30 -f lavfi -i sine=frequency=440:duration=5 -c:v mpeg4 -c:a aac /tmp/test.mp4
cutefish-video-player /tmp/test.mp4
```

Result on the working VM: picture and sound both worked. The sound seemed missing at first only because the VM volume was very low; wpctl status shows the default sink and its volume. A warning that libva could not initialise virtio\_gpu\_drv\_video.so is expected in the VM (no hardware video decoding) and playback still works. For the PKGBUILD, mpv is a runtime dependency that the linker will not report.

### qt-plugins (builds with one patch; plugin loads)

The Cutefish Qt platform theme was written against Qt 6.8.2 (what the Debian image ships). Artix had Qt 6.12.1, where QWindowSystemInterface::handleThemeChange takes no window argument, so one handler fails to compile. The project also looks for qtpaths6 in PATH, and on Artix it lives in /usr/lib/qt6/bin, which is not on PATH.

```
perl -0pi -e 's/for \(auto \*window : qGuiApp->allWindows\(\)\) \{\s*QWindowSystemInterface::handleThemeChange\(window\);\s*\}/QWindowSystemInterface::handleThemeChange();/' ~/qt-plugins/platformtheme/platformtheme.cpp
cd ~/qt-plugins && git diff > ~/qt-plugins-qt6.12.patch
PATH=$PATH:/usr/lib/qt6/bin ~/build-component.sh qt-plugins 2>&1 | tee ~/qt-plugins-build.log | tail -n 8
```

The edit replaces the loop over all windows in the cursorThemeChanged handler with one windowless call, the same call the darkModeChanged handler already makes. I assumed this behaves the same as the loop; I did not check Qt's source. This stage also installs the image-format plugins libqsvg-rsvg.so, libqheif.so and libqjxl.so under /usr/lib/qt6/plugins/imageformats.

Before copying a stage into the system, check that it does not overwrite files owned by pacman packages (rsync replaces them silently). It prints nothing when there is no overlap, and it printed nothing for the whole stage here:

```
(cd ~/cutefish-stage && find . \( -type f -o -type l \) | sed 's|^\.||') | while read -r f; do o=$(pacman -Qqo "$f" 2>/dev/null) && echo "$f -> $o"; done
```

Then repeat step 7. The session sets QT\_QPA\_PLATFORMTHEME=cutefish itself (cutefish-core/session/application.cpp), only inside the Cutefish session, so a Plasma session is not affected. Check that the plugin loads:

```
QT_DEBUG_PLUGINS=1 konsole 2>&1 | grep -i cutefishplatformtheme
```

On the working VM it reported libcutefishplatformtheme.so found with the key cutefish and loaded, with no errors. It also works visibly: with konsole open in the Cutefish session, switching Settings between light and dark changed konsole's theme.

### calendar (skipped for now; notes)

The calendar is not built. It needs libical (sudo pacman -S libical gives 4.0.8), and its source only compiles against libical 3.x: the Debian image ships libical3t64 3.0.20. With libical 4.0.8 the build stops in src/eventfile.cpp with 43 errors: icaldurationtype\_as\_int and icalcomponent\_new\_clone no longer exist, icalproperty\_get\_rrule returns a reference-counted pointer instead of a struct, and the by\_day, by\_month and similar arrays became by\[\] entries. Patching it looked risky because it rewrites how repeat rules are read and written.

A private libical 3.0.20 was built and installed to \~/libical3-prefix on the working VM (this built cleanly):

```
git clone --depth 1 --branch v3.0.20 https://github.com/libical/libical.git ~/libical3
cmake -S ~/libical3 -B ~/libical3/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/libical3-prefix -DCMAKE_INSTALL_LIBDIR=lib -DICAL_GLIB=OFF -DICAL_BUILD_DOCS=OFF -DSHARED_ONLY=ON -DLIBICAL_BUILD_TESTING=OFF -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build ~/libical3/build -j$(nproc) && cmake --install ~/libical3/build
```

The system libical files are versioned .so.4.0, and this build produces .so.3, so only the runtime files libical\*.so.3\* could go into the stage and /usr/lib without touching pacman-owned files. The headers, libical.pc and the unversioned .so links must stay in the private prefix. The next step would have been building the calendar with CLEAN=1 PKG\_CONFIG\_PATH=$HOME/libical3-prefix/lib/pkgconfig, which was not tried.
