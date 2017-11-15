**Contents**

 * [Installation](#installation)
 * [Building](#building)


# Installation

## Recommended way:

Download the release image from here: https://cloud.wlanthermo.com/index.php/s/uRAYiW0gW8wouN1/download (Version 2.7.0)

Burn it to an SD Card with: https://etcher.io/

Reopen the SD Card and change the "setup.txt" to your liking.

Boot the fully assembled WLANThermo (display must be connected!)

## Alternative way (or updating without image):

1. Login by putty

2. Fetch the update:

`wget https://cloud.wlanthermo.com/index.php/s/vDRYP2g6Kczh3vG/download -O WLANThermo_install-2.7.0.run`

3. Only needed if you want to change your web gui password:

Create update flag:

`echo [Webpasswort] > update`

`sudo mv update /var/www/tmp/update`

4. Start update:

`sudo bash ./WLANThermo_install-2.7.0.run`

5. wait until update is finished, this can take a while.

6. click update in the Webview (for the Display)

7. reboot


# Building

Requires a Debian or Ubuntu system with some dependencies installed (build-essentials, docker)

## Building a custom installer

1. Clone the official Repository to your local machine: `git clone https://github.com/WLANThermo/WLANThermo_v2`
1. Run create_installer.sh in the build directory `./WLANThermo_v2/build/create_installer.sh`
1. finished installer is in `build/run`

## Building a custom image

1. Clone the Repository local: `git clone https://github.com/WLANThermo/pi-gen`
1. Create a "config" file with "IMG_NAME='WLANThermo'" inside
1. Copy the installer build above into stage3/02-install-package/files/ `cp WLANThermo_v2/build/run/WLANThermo_install-2.7.0.run  pi-gen/stage3/02-install-package/files/WLANThermo_install.run`
1. Run build.sh `./build.sh`
1. finished image is in `work/XXXX-XX-XX-WLANThermo/export-image/XXXX-XX-XX-WLANThermo-wlanthermo.img`
