# Cutefish on Artix (dinit + KDE Plasma): Complete Port Playbook

Prepared from the working session on an Artix VM, with rizitis's Slackware elogind port (PORTING.md and cutefish.SlackBuild) as the map. This version replaces the earlier draft: every step is now in run order. State as of 2026-11-30. Items marked tested ran on the working VM; items marked not tested did not. The run order itself has not been replayed from scratch on a fresh install.

## Status

Working, tested after picking Cutefish at the SDDM login screen:

- The session: cutefish-compositor (Wayland) shows up as the window manager in fastfetch.
- cutefish-filemanager, including Open in Terminal.
- cutefish-settings: wallpaper, theme, time zone and device name (the last two need esettingsd, step 13).
- The portal: a Cutefish-style file chooser appears in LibreWolf.
- cutefish-terminal, cutefish-calculator, cutefish-preview, cutefish-text-editor and cutefish-system-monitor.
- cutefish-video-player, with picture and sound.
- qt-plugins: konsole follows the Cutefish light and dark setting.
- cutefish-computer-use: starts and waits for an agent.

Skipped: the calendar (notes in appendix E).

Not tested: launching from a TTY by hand, the menu bar, dock, launcher and control center (not reported), the lock screen, Wi-Fi, Bluetooth and sound controls, fingerprint, external monitor brightness, using computer-use from a real agent app, terminal search and shell integration, and a replay of this playbook on a fresh install.

## How the port works

- No C++ is patched, except one line in qt-plugins for Qt 6.12. Everything else is done in the build commands, on cloned sources.
- elogind replaces systemd: libsystemd becomes libelogind in seven CMake files. elogind exports the sd-bus and sd-journal symbols the code uses (checked in the Slackware notes).
- There is no systemd --user bus and no journal, so cutefish-wayland-session gets a dbus-run-session fallback and writes its output to \~/.local/state/cutefish/session.log.
- systemd units and drop-ins are deleted from the staged tree. System services start by D-Bus activation: the D-Bus service files for ApplicationsFolder, Locales, Privacy, the four filemanager services and the portal all have a plain Exec= line (checked).
- Only cutefish-privacy used StateDirectory=, so /var/lib/cutefish-privacy is created by hand.
- Every component is built with prefix /usr and libdir lib, and installed with DESTDIR into \~/cutefish-stage. Later components find earlier ones through CMAKE\_PREFIX\_PATH and PKG\_CONFIG\_PATH pointing at the stage. Everything is copied into the system once, in step 12.
- Not covered by the Slackware notes: seatd (for libseat), lzfse built from source, libghostty-vt built with Zig for the terminal, esettingsd for time zone and hostname, and Rust for computer-use.

## Run order

Steps 1 to 5 prepare. Steps 6 to 10 build into the stage. Step 11 checks the stage, step 12 installs it, step 13 adds esettingsd, step 14 is the reboot and verification, and step 15 is cleanup. Build everything before the first login: the compositor reads its list of trusted executables at startup (see step 10). Run each command and check its result before the next; paste long commands as single lines, because a wrapped line once split a filename in half.

## Step 1: prerequisites and packages

A fresh Artix with dinit, KDE Plasma, SDDM and elogind (part of that install; the build linked libelogind.so.0), with network access.

Disk: the working VM had a 15.8 GiB root. It was 88% full at the worst point and 82% when everything was installed, with the sources and build output still on disk. Allow 30 GiB or more (my suggestion, not tested). Zig (with its clang22 dependency) adds about 700 MiB and Rust about 440 MiB.

```
sudo pacman -S --needed base-devel git cmake ninja clang libheif wayland-protocols seatd zig rust mpv ffmpeg
pkg-config --modversion libelogind libseat
```

Zig was 0.17.1 and Rust 1.100.0 on the working VM, both from the world repo. mpv provides libmpv for the video player at run time. ffmpeg is only used to make a test clip. Python is assumed by the Skia fetch script and was not confirmed. Configure found these already present: harfbuzz, freetype2, fontconfig, icu and wayland-server 1.26. On a fresh install a few more development packages may turn up; each configure error names the missing one, so keep a list for the PKGBUILD.

The Debian image lists these runtime services: accountsservice, polkit, upower, udisks2, NetworkManager, bluez, power-profiles-daemon and PipeWire. They came with Plasma on the working VM, but only PipeWire and WirePlumber were seen running (wpctl status). The rest were not checked one by one.

## Step 2: clone the sources

```
cd ~
R="cutefish-toolkit cutefish-framework cutefish-core cutefish-compositor icons wallpapers settings filemanager terminal xdg-desktop-portal-cutefish qt-plugins text-editor video-player calculator preview system-monitor cutefish-computer-use"
for r in $R; do [ -d $r ] || git clone --depth 1 https://github.com/cutefishos/$r.git; done
for r in $R; do echo $r $(git -C ~/$r rev-parse --short HEAD); done > ~/cutefish-commits.txt
```

These are shallow clones of the default branch, not pinned. The commits the working build used were not recorded, so the last line saves them this time. The upstream ISO's package list (nightly 20261128) shows toolkit 99bbba3, framework 14c7d57, core a4c6245, compositor 1c0a077, filemanager badb972 and settings 922afd6, if you want to pin to those. The calendar is deliberately not cloned.

## Step 3: patch the sources

libsystemd to libelogind in seven files (safe to repeat):

```
cd ~
for f in cutefish-toolkit/CMakeLists.txt cutefish-core/common/CMakeLists.txt cutefish-core/session/CMakeLists.txt cutefish-core/appruntime/CMakeLists.txt cutefish-core/cutefish-services/CMakeLists.txt xdg-desktop-portal-cutefish/CMakeLists.txt settings/src/pages/bluetooth/page.cmake; do sed -i 's/IMPORTED_TARGET libsystemd)/IMPORTED_TARGET libelogind)/' $f; done
grep -rn libsystemd --include=CMakeLists.txt --include='*.cmake' cutefish-toolkit cutefish-core xdg-desktop-portal-cutefish settings | grep -v test
```

The grep should print nothing outside tests.

The session script (NOT safe to repeat: a second run inserts the block twice):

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

Line 2 of the original file is a comment, so the block lands after it and before the export lines.

The qt-plugins patch for Qt 6.12. The platform theme was written against Qt 6.8.2 (the Debian image); in Qt 6.12.1 the function QWindowSystemInterface::handleThemeChange takes no window, so one handler fails to compile. The edit replaces the loop over all windows in the cursorThemeChanged handler with one windowless call, the same call the dark mode handler already makes. I assumed this behaves like the loop and did not check Qt's source.

```
perl -0pi -e 's/for \(auto \*window : qGuiApp->allWindows\(\)\) \{\s*QWindowSystemInterface::handleThemeChange\(window\);\s*\}/QWindowSystemInterface::handleThemeChange();/' ~/qt-plugins/platformtheme/platformtheme.cpp
sed -n 56,64p ~/qt-plugins/platformtheme/platformtheme.cpp
cd ~/qt-plugins && git diff > ~/qt-plugins-qt6.12.patch
```

The sed line should show the loop gone.

## Step 4: fetch Skia and PDFium

These need network. The SlackBuild runs them from the parent directory:

```
cd ~
cutefish-toolkit/scripts/fetch-skia.sh
cutefish-framework/scripts/fetch-pdfium.sh
```

## Step 5: the build helper

```
cat > ~/build-component.sh <<'EOF'
#!/bin/bash
set -e
STAGE=$HOME/cutefish-stage
export CMAKE_PREFIX_PATH=$STAGE/usr
export PKG_CONFIG_PATH=$STAGE/usr/lib/pkgconfig:$STAGE/usr/share/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}
c=$1
[ -n "$CLEAN" ] && rm -rf ~/$c/build
cmake -S ~/$c -B ~/$c/build -G Ninja -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF -DCMAKE_PREFIX_PATH=$STAGE/usr
cmake --build ~/$c/build -j$(nproc)
DESTDIR=$STAGE cmake --install ~/$c/build
rm -rf $STAGE/usr/lib/systemd $STAGE/lib/systemd
EOF
chmod +x ~/build-component.sh
```

The helper keeps any PKG\_CONFIG\_PATH you pass in, and deletes the systemd files after each install. On the working VM the toolkit and framework were first configured in an earlier session and then re-run with prefix /usr, libdir lib and DESTDIR, without -G Ninja or the other flags here; this exact form was not run for those two, but it matches the SlackBuild. Do not use CLEAN=1 on the toolkit: it throws away the Skia build (978 steps).

## Step 6: build the core stack

Run these one at a time and stop at the first failure:

```
~/build-component.sh cutefish-toolkit 2>&1 | tee ~/toolkit-build.log | tail -n 5
~/build-component.sh cutefish-framework 2>&1 | tee ~/framework-build.log | tail -n 5
~/build-component.sh cutefish-core 2>&1 | tee ~/core-build.log | tail -n 5
mkdir -p ~/cutefish-stage/var/lib/cutefish-privacy
~/build-component.sh icons 2>&1 | tee ~/icons-build.log | tail -n 5
find ~/cutefish-stage/usr/share/icons -type f -exec chmod 644 {} +
find ~/cutefish-stage/usr/share/icons -xtype l -delete
~/build-component.sh wallpapers 2>&1 | tee ~/wallpapers-build.log | tail -n 5
~/build-component.sh cutefish-compositor 2>&1 | tee ~/compositor-build.log | tail -n 5
```

The compositor fails at configure with a message that the libseat package was not found if seatd is missing (step 1). Wallpapers prints a warning about unused BUILD\_TESTING and CMAKE\_INSTALL\_LIBDIR, which is harmless. The icon cleanup matches the SlackBuild (the theme ships executable files and dangling links). Core also stages udev rules in /usr/lib/udev/rules.d, which Artix reads, so they stay where they are, and /usr/lib/modules-load.d/cutefish-ddc.conf, whose contents were never read (probably for external monitor brightness).

## Step 7: lzfse, filemanager, settings, portal

lzfse is not in the Artix repos (pacman -Ss lzfse printed nothing). The filemanager requires it, so build it first into the stage:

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
~/build-component.sh filemanager 2>&1 | tee ~/filemanager-build.log | tail -n 5
~/build-component.sh settings 2>&1 | tee ~/settings-build.log | tail -n 5
~/build-component.sh xdg-desktop-portal-cutefish 2>&1 | tee ~/portal-build.log | tail -n 5
```

The libsystemd edits for settings and the portal were made in step 3. The portal's systemd user unit is removed by the helper; its D-Bus file starts it directly.

## Step 8: the terminal (libghostty-vt)

The terminal needs a pkg-config module named cutefish-ghostty-vt, which is Cutefish's own packaging of libghostty-vt and does not exist on Artix. The Artix ghostty package is not usable and should not be installed: its .pc files have the maintainer's build directory baked in, and it ships no library or headers. The terminal also needs Ghostty at tag vt-1.0.2. The v1.4.0 tag is too old: it lacks ghostty\_search\_select\_next and ghostty\_search\_select\_prev and ghostty\_formatter\_set, and it still uses the old setopt names for the key and mouse encoder functions (found by comparing the ghostty\_ names the terminal calls with the headers).

```
git clone --depth 1 --branch vt-1.0.2 https://github.com/ghostty-org/ghostty.git ~/ghostty-vt
cd ~/ghostty-vt
zig build -Demit-lib-vt -Doptimize=ReleaseFast --prefix $HOME/ghostty-vt-install 2>&1 | tee ~/ghostty-vt-build.log
cp ~/ghostty-vt-install/lib/pkgconfig/libghostty-vt.pc ~/ghostty-vt-install/lib/pkgconfig/cutefish-ghostty-vt.pc
PKG_CONFIG_PATH=$HOME/ghostty-vt-install/lib/pkgconfig pkg-config --cflags --libs cutefish-ghostty-vt
CLEAN=1 PKG_CONFIG_PATH=$HOME/ghostty-vt-install/lib/pkgconfig ~/build-component.sh terminal 2>&1 | tee ~/terminal-build.log | tail -n 5
cp -a ~/ghostty-vt-install/lib/libghostty-vt.so.1 ~/ghostty-vt-install/lib/libghostty-vt.so.1.0.2 ~/cutefish-stage/usr/lib/
LD_LIBRARY_PATH=$HOME/cutefish-stage/usr/lib ldd ~/cutefish-stage/usr/bin/cutefish-terminal | grep -E 'ghostty|not found'
```

Notes:

- Git warns that the tag is not a commit. It is an annotated tag and the checkout is correct. The ReleaseFast option is my choice, since Zig's default is a debug build. Zig downloads its dependencies, so it needs network and about 1 GB of temporary disk. A successful build prints nothing.
- The vt-1.0.2 install puts its pkg-config files in lib/pkgconfig (v1.4.0 used share/pkgconfig).
- Use the shared libghostty-vt.pc, not the static one. The static file's Libs line is a bare path to the .a file, CMake puts it first on the link command, and the link then fails with hundreds of undefined ghostty\_ references.
- CLEAN=1 matters if an earlier configure cached the library location.
- The install strips build paths from the terminal, so it finds libghostty-vt.so.1 only through the system library path. The cp line puts it into the stage so step 12 installs it. The last command should show the library resolved and nothing not found.
- The Slackware port edits the terminal's CMake line to link its own shared library. Here no edit is needed, because the module is provided under Cutefish's own name.
- Tags vt-1.0.0 and vt-1.0.1 also exist and were not tried.

## Step 9: the remaining apps

```
for c in calculator preview text-editor system-monitor video-player; do ~/build-component.sh $c 2>&1 | tee ~/$c-build.log | tail -n 5; [ ${PIPESTATUS[0]} -eq 0 ] || break; done
PATH=$PATH:/usr/lib/qt6/bin ~/build-component.sh qt-plugins 2>&1 | tee ~/qt-plugins-build.log | tail -n 8
```

If the loop stops, the last name printed is the one that failed, and its log is \~/NAME-build.log.

- Systemd audit: calculator, preview, text-editor, system-monitor and qt-plugins have no systemd references. The video player only calls login1 Inhibit, which elogind provides (appendix C has the audit command and the other findings).
- video-player loads libmpv.so at run time, so ldd does not list it, and a window that opens does not prove playback works. The mpv package is a run-time dependency that the linker will not report. Test it in step 14.
- qt-plugins looks for qtpaths6 in PATH. On Artix it is in /usr/lib/qt6/bin, which is not on PATH, hence the PATH prefix. Its stage includes the image-format plugins libqsvg-rsvg.so, libqheif.so and libqjxl.so under /usr/lib/qt6/plugins/imageformats; the collision check in step 11 found no overlap with pacman files.
- The session sets QT\_QPA\_PLATFORMTHEME=cutefish itself (cutefish-core/session/application.cpp), only inside the Cutefish session, so a Plasma session is not affected.

## Step 10: cutefish-computer-use

This is the agent tool, written in Rust. Its .cargo/config.toml makes Cargo build offline against Debian's packaged crates, so that directory is deleted and the crates come from crates.io (needs network). Rust itself was installed in step 1.

```
cd ~/cutefish-computer-use && rm -rf .cargo && CARGO_HOME=$HOME/cargo-home cargo build --release 2>&1 | tee ~/computer-use-build.log | tail -n 15
install -D -m 755 ~/cutefish-computer-use/target/release/cutefish-computer-use ~/cutefish-stage/usr/bin/cutefish-computer-use
```

It built in 16.65 seconds. The binary has to end up in /usr/bin, because the compositor only trusts that path.

Important for the order of steps: the compositor decides at startup which executables may use computer control. In cutefish-compositor/src/wayland/security\_delegate.cpp the allow-list is built with realpath(), so a file that does not exist when the compositor starts is dropped from it. The check also needs capture to be enabled and the client to run as the same user. Running the tool before a fresh login printed: This session does not let cutefish-computer-use control the computer. After logging out and back in, that message did not appear and the tool started and waited for a client (it printed no help text and ended when a 3 second timeout killed it). So install this binary before the first login, or log in again after installing it.

Not tested: using it from a real agent app. It calls busctl, which exists on Artix. It also runs systemctl --user show-environment, which does not exist, and the code falls back.

## Step 11: check the stage

```
ls ~/cutefish-stage
find ~/cutefish-stage -path '*systemd*'
export LD_LIBRARY_PATH=$HOME/cutefish-stage/usr/lib
for f in ~/cutefish-stage/usr/bin/* ~/cutefish-stage/usr/libexec/*; do [ -x "$f" ] && ldd "$f" 2>/dev/null | grep 'not found' | sed "s|^|$(basename $f): |"; done
unset LD_LIBRARY_PATH
grep -n include ~/cutefish-stage/etc/pam.d/cutefish-auth
(cd ~/cutefish-stage && find . \( -type f -o -type l \) | sed 's|^\.||') | while read -r f; do o=$(pacman -Qqo "$f" 2>/dev/null) && echo "$f -> $o"; done
```

Expected: ls shows only etc, usr and var; the find prints nothing; the ldd loop prints nothing; the PAM file already includes system-auth, which Artix has, so no PAM edit is needed (the fingerprint PAM file uses pam\_fprintd.so and only matters if fprintd is installed); and the last command prints nothing when no staged file is owned by a pacman package. That last check matters because rsync in step 12 replaces files silently; it printed nothing on the working VM. The ldd loop was run on the core stack and the terminal and video player were checked on their own, so run the whole loop again.

## Step 12: install into the system

```
(cd ~/cutefish-stage && find . \( -type f -o -type l \) | sed 's|^\.||') > ~/cutefish-manifest.txt
sudo rsync -aK --chown=root:root ~/cutefish-stage/ /
sudo ldconfig
```

The manifest lists files and symlinks, not directories. To remove the install later, feed it to rm with xargs -a \~/cutefish-manifest.txt sudo rm -f (not tested).

## Step 13: esettingsd (time zone, hostname, locale)

Settings changes these through org.freedesktop.timedate1 and hostname1, which elogind does not provide. Without them Settings accepts the change and nothing happens. The Artix package esettingsd (world repo) ships all three D-Bus services, started by D-Bus activation, plus the polkit policies. It writes /etc/localtime, /etc/hostname, /etc/locale.conf and /etc/machine-info, the same files Artix uses.

```
pacman -Qq blocaled && sudo pacman -R blocaled
sudo pacman -S esettingsd
dbus-send --system --print-reply --dest=org.freedesktop.DBus /org/freedesktop/DBus org.freedesktop.DBus.ListActivatableNames | grep -E 'timedate1|hostname1|locale1'
```

blocaled (a stand-alone locale1 provider) was removed first because esettingsd ships the same locale1 service file; nothing required it. Installing esettingsd without removing blocaled first was not tested. All three names should be listed. On the working VM the time zone changed from Moncton to Bogota and back, and the device name applied after a polkit prompt. The set time automatically toggle probably does not work, because the daemon looks for an OpenRC service for NTP (not verified).

## Step 14: reboot, log in, verify

Reboot so the system bus picks up the new org.cutefish.\* config. At the SDDM login screen pick the Cutefish session (installed as /usr/share/wayland-sessions/cutefish-wayland.desktop). Then, from a terminal inside the session:

```
fastfetch
grep -iE 'error|fail|cannot|denied|not found|systemd|no scope' ~/.local/state/cutefish/session.log | head -40
timeout 3 cutefish-computer-use --help 2>&1 | head -5
ffmpeg -loglevel error -y -f lavfi -i testsrc=duration=5:size=640x360:rate=30 -f lavfi -i sine=frequency=440:duration=5 -c:v mpeg4 -c:a aac /tmp/test.mp4
cutefish-video-player /tmp/test.mp4
```

Expected: fastfetch shows Cutefish as the desktop and cutefish-compositor as the window manager; the log shows only the noise in appendix A; computer-use does not print the refusal message; and the video player shows a test pattern with a beep. If you hear nothing, check the VM volume first (wpctl status). The log is \~/.local/state/cutefish/session.log, with the previous login in session.log.old.

Also open each app (file manager, Settings, terminal, calculator, preview, text editor, system monitor). In Settings change the wallpaper, the time zone and the device name. Right-click in a folder and choose Open in Terminal. Run GTK\_USE\_PORTAL=1 librewolf and press Ctrl+O to see the Cutefish file chooser. With konsole open, switch Settings between light and dark and watch konsole follow. Launching by hand from a TTY (cutefish-wayland-session) was never tested; the session output goes to the log file, so tail it from a second TTY.

## Step 15: cleanup

After step 14 passes, these are safe to delete: \~/cargo-home, \~/cutefish-computer-use/target, \~/ghostty-vt, \~/ghostty-vt-install and \~/lzfse-lzfse-1.0 (the libraries are already in the stage and the system). Keep \~/ghostty-vt-install if you may rebuild the terminal. The per-component build directories, with the Skia build under the toolkit, are the biggest users of space; du -sh \~/\*/ shows them.

## Appendix A: expected log noise

Seen in the working session and judged harmless:

- Crash reports: cannot open the journal (no systemd-coredump).
- AppRuntime: no systemd scope for APP (apps still start).
- MESA-EGL: failed to create dri2 screen, libinput saying the system is too slow, and a libva virtio\_gpu init warning in the video player: the VM is probably rendering in software with no hardware video decoding (not confirmed).
- appmenu-gtk-module missing: only affects the global menu for GTK apps.
- cmst and connman-gtk failed to start: probably autostart entries for programs that are not installed (cause not traced).
- A Qt portal registration message about the app ID.

## Appendix B: errors hit and fixes

- Core install: permission denied on /usr/lib/systemd/user/xdg-document-portal.service.d. The install rule uses an absolute path, so a directory under a custom prefix does not help. Fix: configure with prefix /usr, install with DESTDIR, delete usr/lib/systemd from the stage.
- Compositor configure: libseat not found. Fix: seatd.
- Settings time zone and device name accepted but not applied. Fix: esettingsd (step 13).
- Terminal compile errors on ghostty\_search\_select\_next and others with Ghostty v1.4.0. Fix: use tag vt-1.0.2 (step 8).
- Terminal link errors (hundreds of undefined ghostty\_ references) with the static .pc. Fix: use the shared .pc (step 8).
- qt-plugins compile error on handleThemeChange(window). Fix: the one-line patch in step 3.
- cutefish-computer-use refusal message. Fix: install it before the first login, or log in again (step 10).
- The first session installed into \~/cutefish-prefix. Do not repeat that: runtime paths such as /usr/bin are baked into D-Bus and session files.
- Predicted by the Slackware notes but never hit: the filemanager needs lzfse (it was built first).
- The calendar fails to compile against libical 4.0.8 (appendix E).

## Appendix C: systemd audit

The same check the Slackware to-do list asks for on each component:

```
grep -rIlE 'libsystemd|sd_bus|sd_journal|systemd1|login1|timedate1|hostname1|SystemdService|systemctl|loginctl|journalctl' ~/REPO --exclude-dir=.git --exclude-dir=tests
```

- qt-plugins, text-editor, calculator, preview and system-monitor: no matches.
- video-player (src/sleepinhibitor.cpp) calls login1 Inhibit with sleep and block, and the calendar (src/remindersmain.cpp) listens for the login1 PrepareForSleep signal. elogind provides login1. The video player's call was not exercised beyond playback.
- cutefish-computer-use (src/session.rs) runs systemctl --user show-environment (absent, the code falls back to an empty list) and busctl (present at /usr/bin/busctl).
- Older repositories, searched for systemctl, loginctl and journalctl: only cutefish-core/session/application.cpp, which runs systemctl only if an executable with that name exists, and a developer test script in the compositor that is not installed.
- Settings reaches org.freedesktop.timedate1 and hostname1, and the cutefish-services scheduler listens for timedate1 property changes; esettingsd covers both (step 13).

## Appendix D: differences from the Slackware port

- libdir is lib, not lib64.
- udev rules stay in /usr/lib/udev/rules.d; the Slackware move to /lib/udev does not apply.
- PAM files already use system-auth; the Debian common-auth rewrite is not needed.
- Licenses stay in /usr/share/licenses (Arch convention), not moved to /usr/doc.
- modules-load.d is left in place for now.
- The Slackware notes did not cover the ApplicationsFolder service, the two PAM files (cutefish-auth and cutefish-auth-fingerprint), the timedate1 and hostname1 gap, the libghostty-vt version, or the compositor's startup allow-list for computer-use.
- Open items: the contents of cutefish-ddc.conf (never read) and how Artix loads modules at boot; the filemanager's FileManager1 service claims a D-Bus name that Dolphin also uses (conflict not tested); IBus versus fcitx5 (upstream's Debian image ships fcitx5, the Slackware port used IBus, not examined); the two Firefox bugs in the Slackware notes (clipboard copy kills it, IBus key repeat), not tested here; mounting (USB, MTP, SMB, SFTP) in the filemanager.

## Appendix E: calendar (skipped)

The calendar is not built. It needs libical, and its source only compiles against libical 3.x: the Debian image ships libical3t64 3.0.20, and Artix has 4.0.8. With 4.0.8 the build stops in src/eventfile.cpp with 43 errors: icaldurationtype\_as\_int and icalcomponent\_new\_clone no longer exist, icalproperty\_get\_rrule returns a reference-counted pointer instead of a struct, and the by\_day, by\_month and similar arrays became by\[\] entries. Patching looked risky because it rewrites how repeat rules are read and written.

A private libical 3.0.20 built and installed cleanly into \~/libical3-prefix on the working VM:

```
git clone --depth 1 --branch v3.0.20 https://github.com/libical/libical.git ~/libical3
cmake -S ~/libical3 -B ~/libical3/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/libical3-prefix -DCMAKE_INSTALL_LIBDIR=lib -DICAL_GLIB=OFF -DICAL_BUILD_DOCS=OFF -DSHARED_ONLY=ON -DLIBICAL_BUILD_TESTING=OFF -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build ~/libical3/build -j$(nproc) && cmake --install ~/libical3/build
```

The system libical files are versioned .so.4.0, and this build produces .so.3, so only the runtime files libical\*.so.3\* could go into the stage without touching pacman-owned files. The headers, libical.pc and the unversioned .so links must stay in the private prefix. The next step would have been building the calendar with CLEAN=1 PKG\_CONFIG\_PATH=$HOME/libical3-prefix/lib/pkgconfig, which was not tried.

## Appendix F: notes for the PKGBUILDs

- The SlackBuild puts everything into one package. Arch convention is one package per component, with the build order above becoming depends=() relationships.
- Skia and PDFium must be declared in source=() or fetched in prepare(); the fetch scripts need network.
- Build-time dependencies seen so far: clang, libheif, wayland-protocols, seatd, zig (terminal), rust (computer-use). Run-time: mpv, esettingsd, plus whatever each configure error names.
- lzfse becomes its own package, with the CMake policy flag. libghostty-vt becomes its own package built from vt-1.0.2 with the cutefish-ghostty-vt module name and the shared library.
- The seven libsystemd seds, the session-script change and the qt-plugins edit go in prepare() or in patch files (\~/session-dbus.patch and \~/qt-plugins-qt6.12.patch were saved).
- The computer-use binary must be present when the compositor starts, which suits packaging it with or before the compositor.
