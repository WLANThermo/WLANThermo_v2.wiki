**Contents**

 * [Installing](#installing)
 * [Building](#building)


# Installing

## Recommended way:

Download the release image from here: https://cloud.wlanthermo.com/index.php/s/uRAYiW0gW8wouN1/download (Version 2.7.0)

Burn it to an SD Card with: https://etcher.io/

Reopen the SD Card and change the "setup.txt" to your liking.

Boot the fully assembled WLANThermo (display must be connected!)

## Alternative way (or updating without image):

1.  Login by putty

2. Fetch the update:

`wget https://cloud.wlanthermo.com/index.php/s/vDRYP2g6Kczh3vG/download -O WLANThermo_install-2.7.0.run`

3. Open the Webview, leave this open!

4. create update flag:

`echo [Webpasswort] > update`

`sudo mv update /var/www/tmp/update`

5. Start update:

`sudo bash ./WLANThermo_install-2.7.0.run`

6. wait until update is finished, this can take a while.

7. click update in the Webview (for the Display)

8. reboot


# Building

1. Clone the Repository local: `git clone https://github.com/WLANThermo/WLANThermo_v2`
1. Run create_installer.sh  in the build directory `./WLANThermo_v2/build/create_installer.sh`
1. finished installer is in `build/run`
1. Clone the Repository local: `git clone https://github.com/WLANThermo/pi-gen`
1. Create a "config" file with "IMG_NAME='WLANThermo'" inside
1. Copy the above build installer into stage3/02-install-package/files/ `cp WLANThermo_v2/build/run/WLANThermo_install-2.7.0.run  pi-gen/stage3/02-install-package/files/WLANThermo_install.run`
1. Run build.sh `./build.sh`
1. finished image is in `work/XXXX-XX-XX-WLANThermo/export-image/XXXX-XX-XX-WLANThermo-wlanthermo.img`
