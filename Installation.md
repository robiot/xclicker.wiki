### Installing XClicker may appear to be difficult, but in reality its very simple and this is how to do it.


## Portable
If you don't want to install XClicker on your system, and just have it as a portable executable, this is how you would do it.
 * Go to the latest [release](https://github.com/robiot/XClicker/releases/latest/) and download the xclicker_portable_amd64.tar.gz
 * Once downloaded, cd into the download folder and run:
```
tar -xvf xclicker_portable_amd64.tar.gz
```
A XClicker executable should now be inside your current directory.

**An Appimage may appear soon**

## Installing
First you will have to check what Linux distribution you are using. If you are using either Debian or Arch Linux, installation will be easier.
#### Debian / Ubuntu:
 * Go to the latest [release](https://github.com/robiot/XClicker/releases/latest/) and download the .deb file.
 * Run `sudo apt-get install ./xclicker_version_amd64.deb` where **version** is the version of the downloaded release.

Or even easier, with an install script:
```
bash <(curl -s https://raw.githubusercontent.com/robiot/XClicker/main/pkg/deb-install.sh)
```

#### Arch:
On Arch its super simple to install via the Aur(Arch User Repository). Just make sure you have an [Aur helper](https://github.com/Jguer/yay#installation) installed.
```
yay -S xclicker
```
If you don't have an Aur helper, you can download the PKGBUILD manually.
```
git clone https://aur.archlinux.org/xclicker.git
cd xclicker
makepkg -si
```