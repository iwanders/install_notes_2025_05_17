# Steam notes

Non-steam application reporting wrong disk space (because `/home/` is small, but `/workspace` is large):

Use launch options:
```
STEAM_COMPAT_DATA_PATH="/workspace/ivor/program_name/prefix" %command%
```

To move the prefix to the large disk, then the reporting of disk space usage in the installer is correct.


Running winecfg for a prefix:
```
STEAM_COMPAT_DATA_PATH="/workspace/ivor/program_name/prefix/pfx"  WINEPREFIX="${STEAM_COMPAT_DATA_PATH}"  ~/.steam/steam/steamapps/common/"Proton - Experimental"/files/bin/wine winecfg
```


# The case of the disappearing startup application

Displaylight starts by running [this](https://github.com/iwanders/displaylight_rs/blob/8e64b70d49c4279d32f6fe26b802f587bf0ef119/displaylight/run.sh) as a startup application.

When I added another startup application that had the same `run.sh` as entrypoint with the screen name and binary changed, one of the two would disappear.

Turns out that startup applications writes to `~/.config/autostart/`, and uses the name `run.sh.desktop` name, so one overwites the other. 

Manually creating a  `~/.config/autostart/` seems to work, at least it shows up in the startup applications.


# Logitech USB presenter

Got an R400 presentation dongle, but the 'start presentation' button cycles between escape and f5, both of which are not buttons I want to be able to press while presenting from a fullscreen browser.

So we're going to intercept those keys and zero them out.
```
# apt install evemu-tools evtest
```

```
# evemu-describe
<select 26>
# Input device name: "Logitech USB Receiver"
# Input device ID: bus 0x03 vendor 0x46d product 0xc538 version 0x111
# I: 0003 046d c538 0111
```

Next, collect the keys with:
```
# evtest
<select 26>

# Left 'present' button alternates between f5 and esc
Event: time 1788623612.359251, type 4 (EV_MSC), code 4 (MSC_SCAN), value 70029
Event: time 1788623612.359251, type 1 (EV_KEY), code 1 (KEY_ESC), value 0

Event: time 1788623613.167253, type 4 (EV_MSC), code 4 (MSC_SCAN), value 7003e
Event: time 1788623613.167253, type 1 (EV_KEY), code 63 (KEY_F5), value 1

# Next is page down, actually maps to 'Next' in xev.
Event: time 1788623614.983246, type 4 (EV_MSC), code 4 (MSC_SCAN), value 7004e
Event: time 1788623614.983246, type 1 (EV_KEY), code 109 (KEY_PAGEDOWN), value 0

# Prev is pageup, maps to 'Prior' in xev.
Event: time 1788623615.831244, type 4 (EV_MSC), code 4 (MSC_SCAN), value 7004b
Event: time 1788623615.831244, type 1 (EV_KEY), code 104 (KEY_PAGEUP), value 1

# The bottom right button is dot.
Event: time 1788624345.223303, type 4 (EV_MSC), code 4 (MSC_SCAN), value 70037
Event: time 1788624345.223303, type 1 (EV_KEY), code 52 (KEY_DOT), value 0

```


So we make an evdev rule;
```

evdev:input:b0003v046DpC538*
 KEYBOARD_KEY_70029=reserved  # Drop key
 KEYBOARD_KEY_7003e=reserved  # Drop key
 KEYBOARD_KEY_70037=reserved  # Drop key
 #KEYBOARD_KEY_70029=b  # Remap present button escape button to 'b', for a black screen.
 #KEYBOARD_KEY_7003e=b  # Remap present button f5 button to 'b', for a black screen.
 #KEYBOARD_KEY_70037=w  # Remap period button to 'w', for a white screen.

```
Note; hex in the input rule MUST be upper case, the lines that are not commented out must directly follow the input line, and be indented with a single space.

Copy the `99-logitech-r400-mods.hwdb` file to `/etc/udev/hwdb.d/`.

Then make it take effect with, don't actually need to replug it.
```
# systemd-hwdb update
# udevadm trigger

# like: 
cp 99-logitech-r400-mods.hwdb /etc/udev/hwdb.d/ && systemd-hwdb update && udevadm trigger && echo $?
```



# Pipewire

Trying to switch to pipewire after reading [this article](https://lobste.rs/s/zhnpv1/easyeffects_should_be_part_every_linux) on equalisers in pipewire.
The first comment points to https://autoeq.app/, which indeed has an equaliser profile for my headphones that sounds significantly better than it does without.

Coming from Debian 12 pipewire is not actually the default on my current system. 

Debian docs [here](https://wiki.debian.org/PipeWire#Debian_13) state it's just a matter of instlaling the pipewire package;
```
# apt install pipewire
Installing:                     
  pipewire

Installing dependencies:
  libconfig++11  libpipewire-0.3-modules  libxml++2.6-2v5  wireplumber
  libffado2      libroc0.4                pipewire-bin
  libopenfec1    libwireplumber-0.5-0     pipewire-pulse
```

After a reboot, we see;
```
$ pactl info
...
Server Name: PulseAudio (on PipeWire 1.4.2)
```
and audio still works.

Installed easy effects with
```
apt install easyeffects
```

That's version 7.2.3 though, before the per-output configuration was introduced. In settings enable run at system start.

To handle the two outputs I have we make two presets, between which we can toggle with:
```
$ easyeffects -l headphones
$ easyeffects -l monitors
```

And we can just call that from the [ayatana_audio_sink_switcher](https://github.com/iwanders/ayatana_audio_sink_switcher) indicator I use for switching.



# Adding swap

Compiling pytorch with all cores can use all 64 GB of ram, adding a swap file to ensure we have a
- somewhat graceful - degraded performance instead of just freezing and never coming back.

There's sufficient diskspace on an NVMe drive, so lets go with a swap of 64 GB as well.

Inspect current swap partitions/files;
```
swapon  --show
```

None active, so we create one and enable it.

```
fallocate -l 64G /swapfile
chmod 600 /swapfile
mkswap /swapfile
```

And lets make that permanent by adding it to `/etc/fstab`;
```
/swapfile      none    swap    sw      0       0
```

Full fstab now look like;
```
# <file system>             <mount point>  <type>  <options>  <dump>  <pass>
UUID=34BA-42A2                            /boot/efi      vfat    defaults,noatime 0 2
UUID=9fa62073-67d7-439a-80fa-2bce770afe99 /boot          ext4    defaults,noatime,discard 0 2
/dev/mapper/luks-46fb5dac-36c9-4ac2-9046-f76ba66ff1e4 /              ext4    defaults,noatime,discard 0 1
tmpfs                                     /tmp           tmpfs   defaults,noatime,mode=1777 0 0

# And add the home partition, from crypttab.
/dev/mapper/sdb2_crypt /home ext4 defaults 0 2

# Swapfile of 64 gb at /swapfile
/swapfile      none    swap    sw      0       0
```



# Switching nvidia drivers.

Need a newer version of CUDA, so switching from Debian's drivers which offer 12.4 only to NVIDIA's apt mirror.

Main instructions: https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/debian.html
Note that URLs have `${distro}` and `${arch}` in them.


Cleaned house with:
```
apt remove  nvidia-cuda-toolkit  nvidia-cuda-toolkit-doc  nvidia-cuda-gdb  nvidia-cuda-dev:amd64
```
followed by an autoremove, which nuked:
```
REMOVING:
  nvidia-cuda-dev  nvidia-cuda-gdb  nvidia-cuda-toolkit  nvidia-cuda-toolkit-doc
REMOVING:                       
  fonts-font-awesome       libcu++-dev      libcupti12          libibverbs1   libnppisu12            libnvtoolsext1             linux-headers-6.1.0-37-amd64   nvidia-profiler
  fonts-lato               libcub-dev       libcurand10         libllvm17t64  libnppitc12            libnvvm4                   linux-headers-6.1.0-37-common  nvidia-visual-profiler
  g++-13                   libcublas12      libcusolver11       libnppc12     libnpps12              libopenh264-7              linux-image-6.1.0-37-amd64     ocl-icd-opencl-dev
  g++-13-x86-64-linux-gnu  libcublaslt12    libcusolvermg11     libnppial12   libnvblas12            librdmacm1t64              linux-kbuild-6.1               opencl-c-headers
  ibverbs-providers        libcudart12      libcusparse12       libnppicc12   libnvfatbin12          libstdc++-13-dev           nsight-compute                 opencl-clhpp-headers
  libaccinj64-12.4         libcufft11       libflac12           libnppidei12  libnvidia-ml-dev       libtbb-dev                 nsight-compute-target          sphinx-rtd-theme-common
  libamd-comgr2            libcufftw11      libhsa-runtime64-1  libnppif12    libnvjitlink12         libthrust-dev              nsight-systems
  libamdhip64-5            libcuinj64-12.4  libhsakmt1          libnppig12    libnvjpeg12            libucx0                    nsight-systems-target
  libatk-wrapper-java      libcupti-dev     libibmad5           libnppim12    libnvrtc-builtins12.4  libvdpau-dev               nvidia-opencl-dev
  libatk-wrapper-java-jni  libcupti-doc     libibumad3          libnppist12   libnvrtc12             linux-compiler-gcc-12-x86  nvidia-openjdk-8-jre


```

The keyring url is a 404 for debian, but it's probably the same keyring as ubuntu?
```
wget https://developer.download.nvidia.com/compute/cuda/repos/debian13/x86_64/cuda-archive-keyring.gpg
```
is a 404, I used
```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-archive-keyring.gpg
```
And got no key warnings when installing.

I pinned on the latest stable;
```
apt install nvidia-driver-pinning-595.58.03
```
Note the instructions state to do this prior to installing the driver for the best experience, I presume it explodes if you do this after installing the wrong driver. This resulted in:
```
Upgrading:
  firmware-nvidia-gsp   libgles-nvidia2       libnvidia-allocator1:i386  libnvidia-encode1:i386    libnvidia-ml1                   nvidia-driver-libs       nvidia-persistenced
  libcuda1              libgles-nvidia2:i386  libnvidia-cfg1             libnvidia-glcore          libnvidia-nvvm4                 nvidia-driver-libs:i386  nvidia-smi
  libcuda1:i386         libglx-nvidia0        libnvidia-egl-gbm1         libnvidia-glcore:i386     libnvidia-pkcs11-openssl3       nvidia-egl-icd           nvidia-vdpau-driver
  libegl-nvidia0        libglx-nvidia0:i386   libnvidia-egl-gbm1:i386    libnvidia-glvkspirv       libnvidia-ptxjitcompiler1       nvidia-kernel-dkms       nvidia-vulkan-icd
  libegl-nvidia0:i386   libnvcuvid1           libnvidia-eglcore          libnvidia-glvkspirv:i386  libnvidia-ptxjitcompiler1:i386  nvidia-kernel-support    nvidia-vulkan-icd:i386
  libgles-nvidia1       libnvcuvid1:i386      libnvidia-eglcore:i386     libnvidia-gpucomp         libnvidia-rtcore                nvidia-modprobe          xserver-xorg-video-nvidia
  libgles-nvidia1:i386  libnvidia-allocator1  libnvidia-encode1          libnvidia-gpucomp:i386    nvidia-driver                   nvidia-opencl-icd

Installing:
  nvidia-driver-pinning-595.58.03

Installing dependencies:
  libnvidia-api1           libnvidia-egl-wayland21:i386  libnvidia-egl-xcb1:i386  libnvidia-egl-xlib1:i386  libnvidia-ngx1     libnvidia-vksc-core
  libnvidia-egl-wayland21  libnvidia-egl-xcb1            libnvidia-egl-xlib1      libnvidia-ml1:i386        libnvidia-nvvm704

REMOVING:
  libgl1-nvidia-glvnd-glx       nvidia-alternative  nvidia-driver-bin  nvidia-egl-icd:i386       nvidia-kernel-common  nvidia-opencl-common  nvidia-suspend-common
  libgl1-nvidia-glvnd-glx:i386  nvidia-detect       nvidia-egl-common  nvidia-installer-cleanup  nvidia-legacy-check   nvidia-support        nvidia-vulkan-common

```

And then 
```
apt -V install nvidia-open
```

Which gives
```
Upgrading:
   libxnvctrl0 (535.171.04-1+b2 => 595.58.03-1)
   nvidia-settings (550.163.01-1 => 595.58.03-1)

Installing:
   nvidia-open (595.58.03-1)

Installing dependencies:
   libcudadebugger1 (595.58.03-1)
   libnvidia-fbc1 (595.58.03-1)
   libnvidia-opticalflow1 (595.58.03-1)
   libnvidia-present (595.58.03-1)
   libnvidia-sandboxutils (595.58.03-1)
   libnvidia-tileiras (595.58.03-1)
   libnvoptix1 (595.58.03-1)
   nvidia-driver-cuda (595.58.03-1)
   nvidia-kernel-open-dkms (595.58.03-1)
   nvidia-xconfig (595.58.03-1)

Suggested packages:
   libnvidia-fbc
   nvidia-driver-pinning-595 (595-1)

REMOVING:
   nvidia-kernel-dkms (595.58.03-1)
   nvidia-smi (595.58.03-1)

```

Seems to have succeeded, going for the reboot.

Well, that resulted in lightdm not starting. Switching to the non-open kernel modules with;
```
apt -V install cuda-drivers
```
hopefully that works.

Okay, that took an hour to resolve... I forgot I did a kernel update and then dkms was out of sync... and then nouveau hijacked the graphics card.

Had to blacklist nouveau and then do `update-initramfs -u` and the last commands I did were:
```
  451  apt install nvidia-open
  452  dkms autoinstall 
  453  apt install nvidia-driver
  454  apt install nvidia-kernel-dkms
```

It still takes considerable time to go from lightdm to the actual desktop, but it does get there. Oh, and we're now on mesa...  lets  try this again, but now with a different pin;
```
apt remove nvidia-*
apt remove libnvidia-*
apt autoremove
```

And then the fresh run:

```
apt install nvidia-driver-pinning-610
apt install nvidia-open

Upgrading:                      
  libglx-nvidia0:i386  nvidia-vulkan-icd:i386

Installing:
  nvidia-open

Installing dependencies:
  dkms                  libgles-nvidia2            libnvidia-cfg1                libnvidia-eglcore    libnvidia-nvvm704               libnvidia-vksc-core      nvidia-kernel-support
  firmware-nvidia-gsp   libgles-nvidia2:i386       libnvidia-egl-gbm1            libnvidia-encode1    libnvidia-opticalflow1          libnvoptix1              nvidia-modprobe
  libcuda1              libgles1:i386              libnvidia-egl-gbm1:i386       libnvidia-fbc1       libnvidia-pkcs11-openssl3       libopengl0:i386          nvidia-opencl-icd
  libcuda1:i386         libgles2:i386              libnvidia-egl-wayland21       libnvidia-glcore     libnvidia-present               nvidia-driver            nvidia-persistenced
  libcudadebugger1      libglx-nvidia0             libnvidia-egl-wayland21:i386  libnvidia-glvkspirv  libnvidia-ptxjitcompiler1       nvidia-driver-cuda       nvidia-settings
  libegl-nvidia0        libnvcuvid1                libnvidia-egl-xcb1            libnvidia-gpucomp    libnvidia-ptxjitcompiler1:i386  nvidia-driver-libs       nvidia-vdpau-driver
  libegl-nvidia0:i386   libnvidia-allocator1       libnvidia-egl-xcb1:i386       libnvidia-ml1        libnvidia-rtcore                nvidia-driver-libs:i386  nvidia-vulkan-icd
  libgles-nvidia1       libnvidia-allocator1:i386  libnvidia-egl-xlib1           libnvidia-ngx1       libnvidia-sandboxutils          nvidia-egl-icd           nvidia-xconfig
  libgles-nvidia1:i386  libnvidia-api1             libnvidia-egl-xlib1:i386      libnvidia-nvvm4      libnvidia-tileiras              nvidia-kernel-open-dkms  xserver-xorg-video-nvidia

Suggested packages:
  menu  nvidia-driver-pinning-595  libnvidia-fbc  vulkan-tools

Summary:
  Upgrading: 2, Installing: 64, Removing: 0, Not Upgrading: 0
  Download size: 326 MB
  Space needed: 1,154 MB / 1,544 GB available

Continue? [Y/n] 

```

Yes, now things look good, we see 13.2 in nvidia-smi, and `glxinfo | grep -i vendor` reports NVIDIA Corporation


Installing the cuda toolkit is now in `cuda-toolkit`;
```
Installing:                     
  cuda-toolkit

Installing dependencies:
  ca-certificates-java          cuda-cuxxfilt-13-2        cuda-nvml-dev-13-2      cuda-toolkit-13-2-config-common  libcublas-13-2           libcusolver-dev-13-2   libnvptxcompiler-13-2
  cuda-cccl-13-2                cuda-documentation-13-2   cuda-nvprune-13-2       cuda-toolkit-13-config-common    libcublas-dev-13-2       libcusparse-13-2       libnvvm-13-2
  cuda-command-line-tools-13-2  cuda-driver-dev-13-2      cuda-nvrtc-13-2         cuda-toolkit-config-common       libcufft-13-2            libcusparse-dev-13-2   nsight-compute-2026.1.0
  cuda-compiler-13-2            cuda-gdb-13-2             cuda-nvrtc-dev-13-2     cuda-tools-13-2                  libcufft-dev-13-2        libnpp-13-2            nsight-systems-2025.6.3
  cuda-crt-13-2                 cuda-libraries-13-2       cuda-nvtx-13-2          cuda-visual-tools-13-2           libcufile-13-2           libnpp-dev-13-2        openjdk-21-jre
  cuda-cudart-13-2              cuda-libraries-dev-13-2   cuda-opencl-13-2        default-jre                      libcufile-dev-13-2       libnvfatbin-13-2       openjdk-21-jre-headless
  cuda-cudart-dev-13-2          cuda-nsight-13-2          cuda-profiler-api-13-2  default-jre-headless             libcuobjclient-13-2      libnvfatbin-dev-13-2
  cuda-culibos-dev-13-2         cuda-nsight-compute-13-2  cuda-sandbox-dev-13-2   gds-tools-13-2                   libcuobjclient-dev-13-2  libnvjitlink-13-2
  cuda-cuobjdump-13-2           cuda-nsight-systems-13-2  cuda-sanitizer-13-2     java-common                      libcurand-13-2           libnvjitlink-dev-13-2
  cuda-cupti-13-2               cuda-nvcc-13-2            cuda-tileiras-13-2      libatk-wrapper-java              libcurand-dev-13-2       libnvjpeg-13-2
  cuda-cupti-dev-13-2           cuda-nvdisasm-13-2        cuda-toolkit-13-2       libatk-wrapper-java-jni          libcusolver-13-2         libnvjpeg-dev-13-2

Suggested packages:
  fonts-wqy-microhei  | fonts-wqy-zenhei  fonts-indic

Summary:
  Upgrading: 0, Installing: 73, Removing: 0, Not Upgrading: 0
  Download size: 3,277 MB
  Space needed: 6,619 MB / 1,515 GB available

```


# Upgrade to Debian 13 (Trixie)

Notes on my Debian Bookworm Install [below](#install-notes-debian-1210-bookworm).

It's time to upgrade from Bookworm to Trixie!

Relevant links:
- https://www.debian.org/releases/trixie/release-notes/upgrading.en.html
- https://www.debian.org/releases/trixie/release-notes/issues.en.html
- https://michael-prokop.at/blog/2025/07/20/what-to-expect-from-debian-trixie-newintrixie/

My system is pretty boring in its current state, without any third party debs, and `apt-mark showhold` is empty.

Note on encrypted systems [here](https://www.debian.org/releases/trixie/release-notes/issues.en.html#encrypted-filesystems-need-systemd-cryptsetup-package)
> Please make sure the systemd-cryptsetup package is installed before rebooting, if you use encrypted filesystems.


## Update process
I renamed `/etc/apt/sources.list` to `/etc/apt/sources.list.d` and created `/etc/apt/sources.list.d/debian.sources` with the following contents:
```
Types: deb
URIs: https://deb.debian.org/debian
Suites: trixie trixie-updates
Components: main non-free-firmware non-free contrib
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: https://security.debian.org/debian-security
Suites: trixie-security
Components: main non-free-firmware non-free contrib
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

```
Followed by
```
apt update
```

Which showed:
```
Reading state information... Done
1978 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

Next, the first stage:

```
apt upgrade --without-new-pkgs
```

Which shows:
```
927 upgraded, 0 newly installed, 0 to remove and 1051 not upgraded.
Need to get 849 MB of archives.
After this operation, 284 MB of additional disk space will be used.
Do you want to continue? [Y/n]
```

While running this I lost the font used by gtk in Mate, so all ui-fonts became rectangles for characters, wait patiently, it'll come back at a later stage in the install process.

Okay, that ran without any problems, on to the second stage;
```
apt full-upgrade
```

Doesn't appear to be any shocking events in it, some packages like mate desktop are being uninstalled, as well as installed. Lets go with it. The `systemd-cryptsetup` package is among the ones to be installed.

Prompts;
```
Configuration file '/etc/bluetooth/main.conf'
 ==> Modified (by you or by a script) since installation.
 ==> Package distributor has shipped an updated version.

```
Diff shows that it would remove the `ReverseServiceDiscovery` flag I set to false.

```
-ReverseServiceDiscovery = false
-
```

Lets take maintainer's version for now, I can always toggle this back.

Warning about `/etc/default/grub`, but it seems to be one variable change that's just specified differently, looks fine, taking maintainer's version.

One for `/etc/lightdm/lightdm.conf`, also taking maintainers version.

Building the nvidia modules now, so far so good.

Entire update ran cleanly, exit code is zero.

Confirmed `systemd-cryptsetup` is installed:
```
# dpkg -l | grep systemd-cr
ii  systemd-cryptsetup                     257.7-1                         amd64        Provides cryptsetup, integritysetup and veritysetup utilities
```

Going for the reboot.

## Fixes after update

Reboot worked fine, my desktop even looks the same. Like nothing changed, excellent.

I did have to provide my username in lightdm, so that's probably the changes I made to that config file, from below:
> To prevent having to type the username in the login screen, modify `/etc/lightdm/lightdm.conf`, look
for the `[Seat:*]` section and in it uncomment `greeter-hide-users=false`, eliminating the password
by using autologin doesn't help much as the keyring needs to be unlocked manually later.

This does resolve that.

It's recommended to do an `apt autoremove` after updating, that seems fairly benign as well. Rebooting again, hopefully it's all good now.


The `lsb_release -a` command still states bookworm. `base-files` appears to be on trixie, and `/usr/lib/os-release` is stating Trixie? But `/etc/os-release` is still on Bookworm.

```
$ dpkg -S /etc/os-release
local diversion from: /etc/os-release
local diversion to: /etc/os-release.debootstrap
base-files: /etc/os-release
```
Well, I can't find if this is intended, or whether I missed a prompt somewhere, but we can surely swap this file to make `lsb_release -a` work;
```
cd /etc/
mv os-release os-release.bookworm.bak
cp ../usr/lib/os-release os-release
```
After which:
```
# lsb_release -a
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 13 (trixie)
Release:	13
Codename:	trixie
```

# Install notes Debian 12.10 (Bookworm)

Recording some notes about a reinstallation.

## Installation

From the live boot:

- Partition `/boot/efi` marked as 'boot', `FAT32` (500mb).
- Partition `/boot` partition, `ext4`, (2500mb).
- Partition `/`, `ext4`, (1.9 TB).
- Scratch space `TRANSFER`, `NTFS`, (110GB).

After that's done, it should come up.

## Driver fixes

To prevent the staring at a single monitor poststamp, next fix the drivers.

First add `contrib non-free` to all lines in `/etc/apt/sources.list`, do an `apt update`.

Next, run `nvidia-detect` and follow whatever instruction it recommends. After a reboot the NVIDIA
drivers should work.

## Mounting the homedir

My homedir is on a separate disk, this makes reinstallations a breeze and also allows me to backup
that entire disk or re-use it from a new installation which is what we use here.

The drive that holds my (luks encrypted) homedir has uuid `85d22368-7fc3-44e2-8924-15e672fe20f0`.

So we modify `/etc/crypttab` and add the following line:
```
# Add the encrypted homedir on the spinning drive.
sdb2_crypt UUID=ae07707c-6e74-4cf1-b06e-40fbfc924f92 none luks,discard
```

This creates a new device that holds the decrypted volume, which is then mounted by an additional
rule in `/etc/fstab`:

```
# And add the home partition, from crypttab.
/dev/mapper/sdb2_crypt /home ext4 defaults 0 2
```

Lastly, do a `rm -rf /home/*` to ensure the directory is empty before rebooting. After a reboot
the home directory should be available as usual. (And in my case a bunch of indicators crashed).

## Desktop setup

Clone the repo at [lah7/Ambiant-MATE](https://github.com/lah7/Ambiant-MATE), and copy the
`./usr/share/{icons,themes}` directories into `/usr/share/`, the other path `~/.local/share/` did
not seem to work on Debian.

Select these in the `System -> Preferences -> Look and Feel -> Appearance` menu, also modify
the button window decoration as you see fit. Install `mate-tweak` and use it to hide the homedir
from the Desktop, and set a solid background color.

Next up, rightclick the workspace switcher to set the desired number of workspaces. Go into the
`Preferences -> Hardware -> Keyboard Shortcut` settings and modify the work space switching to use
`mod4+{up,left,right,down}` (mod4=winkey) for switching workspaces. Do not forget to disable the
minimize and maximize hotkeys, since they overlap with `mod4+{up,down}` and glitch the switching
such that it requires two pressess to switch. Also change `move window to workspace` to `shift+mod4+{...}`.


At this point you probably want to get bash tab completeion; `apt install bash-completion`.
Obviously, this is also the point where one installs things like text editors, browsers etc.
It's also a good point to modify `root`'s `.bashrc` file to hold the contents of `./root_bashrc.sh`
such that it gets a different color and we still get tab completion.


## Rust / Displaylight
By now things are starting to shape up, and my [displaylight](https://github.com/iwanders/displaylight_rs) is next.

Since this new drive is much larger I decided to create a `/workspace/` directory on the drive that's
shared with the OS, this allows me to keep persistant build artifacts and volatile data / programs.

Before installing rust we put the following in our `.bashrc`:
```
export RUSTUP_HOME=/workspace/ivor/.rustup
export CARGO_HOME=/workspace/ivor/.cargo
```

After which we install Rust using the recommended shellscript to install `rustup` from the website.
This installs `rustup` and `cargo` into the `/workspace/ivor/` directory instead of into my homedir.

Now that we can build, the linker fails, which is fixed by adding the `libudev-dev libx11-dev libxext-dev` dependencies.
Then we run `usermod -aG dialout ivor` to add ourselves to the `dialout` group such that we can
interact with the serial interface, log out, log back in, and it comes up because the default startup
applications are still set from mounting the homedir.

For the [NRF bluetooth sniffer](https://www.nordicsemi.com/Products/Development-tools/nRF-Sniffer-for-Bluetooth-LE),
I also needed `usermod -a -G wireshark ivor`.

## Cleanup & Minor things

Opening a terminal from the file editor is useful, to add `Open in Terminal` in the context menu of
the file editor; `apt install caja-open-terminal`.

There's a bunch of terminal emulators I don't care about, we can determine the package names from
the binary names that are found in the menu shortcuts that themselves live in `/usr/share/applications/`.

```
apt remove goldendict xterm anthy anthy-common mozc-*  xiterm+thai mlterm mlterm-tiny
apt autoremove
```

In case the Bitstream Vera font is needed:
```
apt install ttf-bitstream-vera
```

To prevent having to type the username in the login screen, modify `/etc/lightdm/lightdm.conf`, look
for the `[Seat:*]` section and in it uncomment `greeter-hide-users=false`, eliminating the password
by using autologin doesn't help much as the keyring needs to be unlocked manually later.

For `perf`, it's not `linux-tools`, instead use `linux-perf`,
(`echo -1 > /proc/sys/kernel/perf_event_paranoid` still works).

HEIC/HEIF support in Caja and Eye of Mate, last package contains `heif-convert` for conversion:
```
apt install heif-gdk-pixbuf heif-thumbnailer libheif-examples
```

For valgrind (at least immediately after install) it complains with:
```
valgrind: failed to start tool 'memcheck' for platform 'amd64-linux': No such file or directory
```
This can be fixed with;
```
export VALGRIND_LIB=/usr/libexec/valgrind
```

Newer software can be obtained from [backports](https://backports.debian.org/Instructions/), no need
to add the apt sources manually, they're there by default. For example:
```
apt install kicad/bookworm-backports
```

## Printing
Printing, for my HP Laserjet P1102w, `apt install printer-driver-hpcups`, lets also add ourselves to
the printing group with, `usermod -aG lpadmin ivor`, which didn't actually help, still need permissions
to modify the printer settings.

Polkit again, we can find the policy ids in `/usr/share/polkit-1/actions/`, specifically the
`org.opensuse.cupspkhelper.mechanism.policy` file for cups? So we write `50-cups-allow.rules`, now
we can at least edit things without typing passwords.

Error from the `cups.service` is:
```
common/utils.c 79: unable to open /etc/hp/hplip.conf: No such file or directory
```

Which clearly points towards a missing hplip file.

```
apt install hplip
```

Okay, that still complains, internet says `hp-setup -u -i` to run, which claims my password is incorrect.
And running it as root fails...

Inspecting `/usr/share/hplip/base/password.py` shows that it is trying to use `su` to do things, which is
a no-go, changing that line in the `AUTH_TYPES` dictionary to `'debian': 'sudo'` makes things work.


## Mounting drives from the desktop environment.

In Ubuntu, the desktop environment can mount drives (like the NTFS `TRANSFER` drive from earlier)
without requiring a root password. On Debian not so much, to fix this we need to know that `polkit`
is used to request the permissions.

We follow an example from [this wiki page](https://github.com/coldfix/udiskie/wiki/Permissions).
- Create the group `storage`
- Add ourselves to it; `usermod -aG storage ivor`
- Place [50-udiskie_modified.rules](50-udiskie_modified.rules) into `/etc/polkit-1/rules.d`, this
file is slightly modified from the linked example.
- Logout, log back in, restart the `polkit` service.
- We can mount drives without typing the sudo password.

## Note on thermal
For the sensors on the motherboard (tuf gaming b760m-plus wifi) the following modules need to be loaded:
```
coretemp
nct6775
```
which can be done by adding these lines to `/etc/modules`, after that we can see the motherboard temperatures and chassis fans.
This can also be done automatically by `sensors-detect`.

## Bash completion for aliases

I used to have this on Ubuntu:
```bash
alias transfersync='rsync -a --append -v --progress --old-args '
_completion_loader rsync
complete -o nospace -F _rsync transfersync
```

but `_completion_loader` seems to no longer do anything and the names changed, it should now be:

```bash
alias transfersync='rsync -a --append -v --progress --old-args '
. /usr/share/bash-completion/completions/rsync
complete -o nospace -F _comp_cmd_rsync transfersync
```



# Shortcuts

## Screenshot region
```
mate-screenshot -a
```

## Window screenshot
Targeter:
```
#!/bin/bash

xwininfo | grep -P "Window id: (0x[^ ]+)"  | grep -Po "0x[^ ]+" > /tmp/screenshot_window_handle.txt

```


Screenshot:
```
#!/bin/bash

mkdir -p /tmp/screenshots
import -silent -window $(cat /tmp/screenshot_window_handle.txt) /tmp/screenshots/screenshot_$(date +%s.%N).png
```
