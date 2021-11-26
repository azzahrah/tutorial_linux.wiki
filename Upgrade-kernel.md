[Sumber Artikel](https://sypalo.com/how-to-upgrade-ubuntu)

How to upgrade Ubuntu to 21.10 and kernel to 5.15
 22 November 2021

In this article, I will show you how to upgrade Ubuntu to 21.10 (latest) or 20.04 (LTS). As a bonus, we will also update the kernel to the latest mainline 5.16-rc2 or latest stable 5.15.4 or previous 5.14.21. The latest greatest Ubuntu Impish 21.10 contains the following improvements:

Updated installer
Linux Kernel 5.13
GNOME 40
NVIDIA Closed-Source Driver Now Supports Wayland
Zstd compression for packages
Firefox Is Now Shipped as a Snap
The Yaru Light Theme Is Now Default
Multitouch gestures
PulseAudio 15 With Bluetooth LDAC Support
Graphical Applications in Windows Subsystem for Linux
Before we start I want to let you know that DigitalOcean gives you $100 for free to try their services. You can run VMs or containers, deploy websites and do a lot of cool stuff, including checking how smooth the Ubuntu do 21.04 upgrade will go.
Digital Ocean services
To perform Ubuntu upgrade to 21.10 you will need around 1 hour to follow these steps:

 Preparation
Update packages list
sudo apt-get update
Upgrade packages
sudo apt-get upgrade
Install update-manager-core package
sudo apt-get install update-manager-core
 Upgrade Ubuntu
Upgrade distro
sudo apt-get dist-upgrade
Upgrade Ubuntu to the latest LTS release
It's recommended to upgrade your Ubuntu to the latest LTS (long term supported) release to avoid any issues with packages upgrade jumping on too new release compared to currently installed one.
If you have 18.x or lower release please run the next command

sudo do-release-upgrade
Change default branch from lts to normal
Otherwise, if you are already on 20.04 and an experienced Linux user, you can skip this step and go straight to upgrading Ubuntu to Impish Indri 21.10

sudo sed -i 's/lts/normal/g' /etc/update-manager/release-upgrades
Change default distro from your current
18.04 - bionic
18.10 - cosmic
19.04 - disco
19.10 - eoan
20.04 - focal
20.10 - groovy
21.04 - hirsute
21.10 - impish
22.04 - jammy (development branch)
in the example below, we are upgrading from Ubuntu 20.04 (focal) to 21.10 (impish)

sudo sed -i 's/focal/impish/g' /etc/apt/sources.list
Update packages list
sudo apt-get update
Upgrade packages
sudo apt-get upgrade
Run full upgrade
sudo apt-get dist-upgrade
If any error re-run
sudo apt-get update
sudo apt-get dist-upgrade
Run cleanup
sudo apt-get autoremove
sudo apt-get clean
Reboot the system
sudo shutdown -r now
 Upgrade kernel
Change current directory to /tmp
cd /tmp
Download kernel
Latest mainline from 5.16.х branch
```
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.16-rc2/amd64/linux-headers-5.16.0-051600rc2_5.16.0-051600rc2.202111212230_all.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.16-rc2/amd64/linux-headers-5.16.0-051600rc2-generic_5.16.0-051600rc2.202111212230_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.16-rc2/amd64/linux-image-unsigned-5.16.0-051600rc2-generic_5.16.0-051600rc2.202111212230_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.16-rc2/amd64/linux-modules-5.16.0-051600rc2-generic_5.16.0-051600rc2.202111212230_amd64.deb
```								
or latest stable from 5.15.х branch
```
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.15.4/amd64/linux-headers-5.15.4-051504_5.15.4-051504.202111211331_all.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.15.4/amd64/linux-headers-5.15.4-051504-generic_5.15.4-051504.202111211331_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.15.4/amd64/linux-image-unsigned-5.15.4-051504-generic_5.15.4-051504.202111211331_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.15.4/amd64/linux-modules-5.15.4-051504-generic_5.15.4-051504.202111211331_amd64.deb
```								
or previous from 5.14.х branch
```
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.14.21/amd64/linux-headers-5.14.21-051421_5.14.21-051421.202111210831_all.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.14.21/amd64/linux-headers-5.14.21-051421-generic_5.14.21-051421.202111210831_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.14.21/amd64/linux-image-unsigned-5.14.21-051421-generic_5.14.21-051421.202111210831_amd64.deb
wget -c https://kernel.ubuntu.com/~kernel-ppa/mainline/v5.14.21/amd64/linux-modules-5.14.21-051421-generic_5.14.21-051421.202111210831_amd64.deb
```
								
Install new kernel
```
sudo dpkg -i *.deb
```
Reboot the system
```
sudo shutdown -r now
```
 Finishing up
Update packages list
```
sudo apt-get update
```
Upgrade packages
```
sudo apt-get upgrade
```
Reboot the system if needed
```
sudo shutdown -r now
```
Check the OS distro
```
lsb_release -a
```
Check kernel version
```
uname -r
```