Note that these instructions assume that your using Chris's build tree structure. The scripts located in this repo will setup that structure for you. The big thing here is that these scripts setup the following

    /home/<username>/openxt
    /home/<username>/openxt/builds

To get OpenXT to install using PXE Boot, these instructions assume that you already have a PXE Boot server that will point to your development box. On your development box, there are a number of things you must do to get things up and running. Hopefully, this list provides all of them. First you need to install a TFTP server and a web server. Assuming that you are using Debian Wheezy 32bit, do the following (see my other instructions for getting the Debian environment up and running):

    sudo apt-get install apache2 tftpd-hpa syslinux

The package "syslinux" will provide a bunch of binaries that will be used as the PXE server and the other two packages should provide the following folders (if it doesn't, create them, and validate your default configs for tftp and apache)

    /srv/tftp
    /var/www

We will only use the www folder. In this folder, we need to setup a place for the installer to fetch the compiled files for your specific build tree: 

    sudo ln -s /home/<username>/openxt/builds/<tree name>/build-output/openxt-dev--master/repository/ /var/www/<tree name>

And the <tree name> is the name of the tree that you setup when you used the build scripts. This will provide the web server with the packages that are needed from your build. Basically the way this works is the PXE boot environment just launches an application that will use your web server to actually grab the files that are needed and run them. This link makes sure that your build directory is always linked to your "latest and greatest". 

Next we need to setup the TFTP server. TFTP uses a chroot, so all paths need to be relative. For this reason, we will place the syslinux executables into your openxt folder (that is created by the build tree scripts), and then point the TFTP server to that folder. This way, the PXE target for the actually installer is in a relative path to your TFTP folder. 

    sudo vim /etc/default/tftpd-hpa

Replace it with the following (fill in your user name):

    TFTP_USERNAME="tftp"
    TFTP_DIRECTORY="/home/<username goes here>/openxt/"
    TFTP_ADDRESS="0.0.0.0:69"
    TFTP_OPTIONS="--secure"
    RUN_DAEMON="yes"

And then run the following to setup your PXE boot environment using the syslinux executables:

    sudo cp /usr/lib/syslinux/pxelinux.0 ~/openxt/
    sudo cp /usr/lib/syslinux/menu.c32 ~/openxt/
    sudo cp /usr/lib/syslinux/memdisk ~/openxt/
    sudo cp /usr/lib/syslinux/mboot.c32 ~/openxt/
    sudo cp /usr/lib/syslinux/chain.c32 ~/openxt/
    sudo mkdir ~/openxt/pxelinux.cfg

Next, we need to add the default menu for the PXE server. You can do this by editing the following file:

    sudo vim ~/openxt/pxelinux.cfg/default

with the following contents:

    default menu.c32
    prompt 0
    timeout 0
    ONTIMEOUT local

    MENU TITLE OpenXT Menu

    MENU BEGIN <TREE NAME GOES HERE>
    MENU TITLE <TREE NAME GOES HERE> 
        LABEL Previous
        MENU LABEL Previous Menu
        TEXT HELP
        Return to previous menu
        ENDTEXT
        MENU EXIT
        MENU SEPARATOR
        MENU INCLUDE ./builds/<tree name>/build-output/openxt-dev--master/netboot/
    MENU END

You need to replace <TREE NAME GOES HERE>. Note that the build tree scripts require a tree name as well. For example, if you created a build tree called qemu14, it would make sense to replace the name above with something like QEMU14. Note that if you have more than one tree, you can add more than one of these blocks, which will then let you PXE boot the selected tree that you want. 

The OpenXT files that are in your build contain placeholders for some information that is specific to your dev environment. The final step is to run the "step4" script that is provided:

    ./step4-update-netboot-targets.sh <tree name> <ip address>

Anytime that you run ./do_build.sh -s ship, you need to run the above script as the netboot files will get overridden, and you need to set them up again. Also, if you move your development machine and it gets another IP address, the quick fix is to run ./do_build.sh -s ship and then run this script as it will set everything up for you. 