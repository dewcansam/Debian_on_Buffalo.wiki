## Step 1 ) Generate Debian_on_Buffalo disk image ##

#### This is a compact and direct step-by-step of [Alternate install method via debootstrap script](https://github.com/1000001101000/Debian_on_Buffalo/wiki/Alternate-install-method-via-debootstrap-script) ####

1. Create Linux Mint VM
    1. Download [VirtualBox](https://www.virtualbox.org/)
    2. Download [Linux Mint Debian Edition](https://linuxmint.com/download_lmde.php) [64-bit](http://www.linuxmint.com/edition.php?id=279)
2. Install necessary tools. (Yes this is a little overkill but sometimes I would rather have too much than not enough.)
```
$ sudo apt-get update
$ sudo apt-get install qemu-user-static debootstrap qemu-system-arm
$ sudo apt-get install git gitweb vim vim-gui-common
$ git clone --depth 1 https://github.com/1000001101000/Debian_on_Buffalo
$ cd Debian_on_Buffalo/Tools/debootstrap
$ cp generate_disk_image.sh generate_disk_image.orgnl.sh
$ vi generate_disk_image.sh
```
3. Edit generate_disk_image.sh to **change** these lines. (They are not necessiarly in order.)
```
target_hostname="lswtglv3"
machine="Buffalo Linkstation LS-WTGL"
arch="armel"
target_rootpw="password"
target_user="debian"
target_userpw="password"
distro="buster"
use_raid="Y"
```
4. Generate disk image
```
$ sudo . ./generate_disk_image.sh
```
5. Write disk image to hard drive that will be used as drive 1 in the NAS.
```
$ sudo dd if=debian_buster_armel.img of=/dev/sdf bs=4k
```
