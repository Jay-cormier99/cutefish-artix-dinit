# Cutefish on Artix (dinit + KDE Plasma): Port Playbook

Prepared from the working session on an Artix VM, using rizitis's Slackware elogind port (PORTING.md and cutefish.SlackBuild) as the map. State as of 2026-11-29. Run each step and check its result before starting the next one.

## 1. Status

Working, tested in the VM after picking Cutefish at the SDDM login screen:

- The session starts: fastfetch reports Cutefish as the desktop and cutefish-compositor (Wayland) as the window manager.
- cutefish-filemanager opens.
- cutefish-settings opens and changes wallpaper and theme.
- Time zone and device name change and apply (needs esettingsd, step 9).

Built in the last step, result not reported yet: xdg-desktop-portal-cutefish.

Not built: terminal (needs libghostty-vt, availability on Artix not checked), qt-plugins, text-editor, video-player, calendar, system-monitor, calculator, preview, cutefish-computer-use.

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

The portal build was started in the last step of the session; its result was not reported.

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

- Portal: confirm the build finished, then install and test the file chooser from another app.
- Terminal: check what libghostty-vt it expects (grep -n ghostty \~/terminal/lib/CMakeLists.txt); the Slackware build patches the CMake line to link the shared library. Whether Artix has the package is unknown.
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
