# JTDE

## Preview

![Preview](src/re-preview.gif)

[Watch the full video](src/re.mp4)

`install-jt-binaries.sh` is an initial-install helper for the repositories
managed by jtupdate. On Arch, Debian/Ubuntu, and Fedora it installs the build
dependencies, clones each managed repo, builds it, and installs everything in
one elevated pass .


## Usage

```sh
./install-jt-binaries.sh --check          # list dependencies and their status
./install-jt-binaries.sh                  # install everything
```

Options: `--base-dir DIR` (default: `$HOME/jtupdate/repos`), `-h`/`--help`.
Environment: `JTUPDATE_BASE_DIR`, `JOBS` (default: `2`).

The dependency list includes `ffmpeg` and `ffprobe`, which jtimv invokes
directly for image decoding. jtimv uses the existing Wayland, Cairo, Pango,
and xkbcommon modules; it does not need GTK or GdkPixbuf.

## jtgreeter / login manager

### OpenRC (requires elogind installed and running at startup)

OpenRC is supported. From the jtgreeter checkout, run the install command with
the extra `greeter` target, then switch over your login manager immediately:

```sh
sudo make install greeter

** DISABLE YOUR CURRENT LOGIN MANAGER ** and enable jtgreeter with:
sudo rc-update add jtgreeter default

** project dir in ~/jtupdate/repos/jtgreeter
```

`make install greeter --greeter` comments out the active `tty1` getty/agetty entries in
`/etc/inittab` (backed up to `/etc/inittab.bak.jtgreeter`) and reloads init
right away. **Do not reboot or log out before disabling your old login manager
and enabling `jtgreeter`**, or you may be left without a login prompt on
`tty1`.

### systemd


**Do not enable the systemd service.** systemd support is still experimental
and may cause issues on your system. Leave your current display manager in
place.

# Fun Facts:

##LOC:

jtlabwc
-----------------------
jtlabwc.c = 20992

jtlabwctl.c = 153

wlroots.c = 86136


jtlfiles
-----------------------
jtfiles.c = 10965

jtfilesctl.c 133


jtwpi
-----------------------
jtwpi.c = 6697

jtwpictl.c = 117


jtupdate
-----------------------
jtupdate.c = 4998

jtupdatectl.c = 137 


jtnetworks
-----------------------
jtnetworks.c = 7671

jtnetworksctl.c = 133


jtimv 
-----------------------
jtimv.c = 3637


JTLab
-----------------------
jtlab.c = 16270

jtlabctl.c = 70


jtspeedtest
-----------------------
jtspeedtest.c = 2827

jtspeedtestctl.c = 133


jtportal
-----------------------
jtportal.c = 12835

jtportalctl.c = 155


jtgreeter
-----------------------
jtgreeter.c = 838

jtgreeterctl.c = 112

lock.c = 447

ui.c = 70

ui.h = 448

wlroots.c = 43435


jtpolkit
-----------------------
jtpolkit.c = 2643

jtpolkitctl.c = 148 

TOTAL: 222 200 Lines of Code : )
