## The following are steps for **_Chrome OS and Chromium OS \([Neverware CloudReady](https://www.neverware.com/freedownload)\)_**. If this is not your device, [go back.](How-to-join-the-Aurum-Minecraft-Network-Server)<br>This guide might not work on institution-managed (i.e. school-issued) Chromebooks.
Method 1 is recommended for most Chromebooks, Chromebases, and Chromeboxes. Method 2 is only recommended for those who use a powerful device (e.g. with Intel i3/ i5/ i7 CPUs), or use Chromium OS.

### Method 1: Installing Minecraft Bedrock Android ***(Chrome OS only)***
1. Check whether your device supports the installation of Android apps. <a href=https://sites.google.com/a/chromium.org/dev/chromium-os/chrome-os-systems-supporting-android-apps>Learn which devices support Android apps.</a>
2. Enable Developer Mode on your device.
    - <a href=https://chromium.googlesource.com/chromiumos/docs/+/master/developer_mode.md>General instructions</a>
    - <a href=https://www.howtogeek.com/210817/how-to-enable-developer-mode-on-your-chromebook/>Chromebook instructions</a>
3. Obtain the .apk file for the Android version of Minecraft on the internet. (Hints: Monster, MCPE)
4. Open the .apk file with *Package Installer* (Right click/ two-finger tap the file).
5. Install the app.
6. Login to your Xbox Live account.
7. Continue by following [these instructions](Bedrock-Edition-(Windows-10,-Android,-iOS,-iPadOS)).

### Method 2a: Installing Minecraft Java by Crostini
1. For Chrome OS devices, <a href=https://sites.google.com/a/chromium.org/dev/chromium-os/chrome-os-systems-supporting-linux>check whether your device supports Crostini.</a>
2. You might need to enable the Chrome flag `chrome://flags/#enable-experimental-crostini-ui`.
3. Find either *Linux (Beta)* or *Linux Development Environment* in your Chrome OS/ Chromium OS settings.
4. Follow the prompts to enable Crostini on your device.
5. Enable the Chrome flag `chrome://flags/#exo-pointer-lock`.
6. Open the Crostini terminal in your *Linux apps*.
7. Run `sudo apt update`.
8. Run `sudo apt upgrade`.
9. Run `sudo apt-get install default-jdk`.
10. <a href=https://launcher.mojang.com/download/Minecraft.deb>Download the Debian version of the Minecraft Launcher.</a>
11. In your downloads folder, find `Minecraft.deb` and double click to install it.
12. Minecraft should be installed in a folder called *Linux Apps* in the Chrome OS/ Chromium OS launcher.
13. Continue by following [these instructions](Java-Edition-(Windows,-macOS,-Linux)).

### Method 2b: Installing Minecraft Java by Crouton
1. Enable Developer Mode on your device.
    - <a href=https://chromium.googlesource.com/chromiumos/docs/+/master/developer_mode.md>General instructions</a>
    - <a href=https://www.howtogeek.com/210817/how-to-enable-developer-mode-on-your-chromebook/>Chromebook instructions</a>
2. Enable the Chrome/ Chromium flag `chrome://flags/#exo-pointer-lock`.
3. Install Crouton on your device. Instructions are device-specific, so use the internet to your aid. (Keywords: Install Crouton Chrome OS/ Chromium OS)
4. Once you have installed Crouton, run `enter-chroot` in the bash shell.
5. You should be now in the chroot shell.
6. Run `sudo apt update`.
7. Run `sudo apt upgrade`.
8. Run `sudo apt-get install default-jdk`.
9. <a href=https://launcher.mojang.com/download/Minecraft.deb>Go download the Debian version of the Minecraft Launcher using Chrome.</a>
10. Go back to the chroot shell, run `sudo dpkg -i ./Downloads/Minecraft.deb`.
11. If you encounter any problems with missing dependencies, run the command `sudo apt install -f`.
12. Now you should be able to run Minecraft, either by your GUI or by running `xiwi minecraft-launcher` in the chroot shell.
13. Continue by following [these instructions](Java-Edition-(Windows,-macOS,-Linux)).
## Didn't work?
Try [troubleshooting](Common-Issues).