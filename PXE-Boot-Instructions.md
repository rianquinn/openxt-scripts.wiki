Note that these instructions assume that your using Chris's build tree structure. The scripts located in this repo will setup that structure for you. 

To get OpenXT to install using PXE Boot, these instructions assume that you already have a PXE Boot server that will point to your development box. On your development box, there are a number of things you must do to get things up and running. Hopefully, this list provides all of them. First you need to install a TFTP server and a web server. Assuming that you are using Debian Wheezy 32bit, do the following (see my other instructions for getting the Debian environment up and running):

    sudo apt-get install apache2 tftpd-hpa syslinux

The package "syslinux" will provide a bunch of binaries that will be used as the PXE server and the other two packages should provide the following folders (if it doesn't, create them, and validate your default configs for tftp and apache)

    /srv/tftp
    /var/www

We will only use the www folder. In this folder, run the following:

sudo ln -s /<openxt build>/build-output/openxt-dev--master/repository/packages.main /var/www/openxt/packages.main

This will provide the web server with the packages that are needed from your build. Basically the way this works is the PXE boot environment just launches an application that will use your web server to actually grab the files that are needed and run them. This link makes sure that your build directory is always linked to your "latest and greatest". 

Next we need to setup the TFTP server. TFTP uses a chroot, so all paths need to be relative. For this reason, we will place the syslinux executables into your openxt folder (that is created by the build tree scripts), and then point the TFTP server to that folder. This way, the PXE target for the actually installer is in a relative path to your TFTP folder. 

    sudo vim /etc/default/tftpd-hpa

Replace it with the following (fill in your user name):

    TFTP_USERNAME="tftp"
    TFTP_DIRECTORY="/home/<username goes here>/openxt/"
    TFTP_ADDRESS="0.0.0.0:69"
    TFTP_OPTIONS="--secure"
    RUN_DAEMON="yes"

And then run the following to setup your PXE boot environment using the syslinux executables (fill in your username). 

    sudo cp /usr/lib/syslinux/pxelinux.0 /home/<username goes here>/openxt/
    sudo cp /usr/lib/syslinux/menu.c32 /home/<username goes here>/openxt/
    sudo cp /usr/lib/syslinux/memdisk /home/<username goes here>/openxt/
    sudo cp /usr/lib/syslinux/mboot.c32 /home/<username goes here>/openxt/
    sudo cp /usr/lib/syslinux/chain.c32 /home/<username goes here>/openxt/
    sudo mkdir /home/<username goes here>/openxt/pxelinux.cfg

Next, we need to add the default menu for the PXE server. You can do this by editing the following file (replace your username):

    sudo vim /home/<username goes here>/openxt/pxelinux.cfg/default

with the following contents:

    default menu.c32
    prompt 0
    timeout 0
    ONTIMEOUT local

    MENU TITLE PXE MENU

    MENU BEGIN OpenXT
    MENU TITLE OpenXT 
        LABEL Previous
        MENU LABEL Previous Menu
        TEXT HELP
        Return to previous menu
        ENDTEXT
        MENU EXIT
        MENU SEPARATOR
        MENU INCLUDE openxt/pxelinux.cfg
    MENU END

Next, we need to create the OpenXT folder for your PXE server, so that we can provide the OpenXT bits that will be needed. 

    sudo mkdir /srv/tftp/openxt

And then copy the netboot components from OpenXT into that folder

    sudo cp -Rf <openxt build>/build-output/openxt-dev--master/netboot/* openxt/

The OpenXT files that are in your build contain placeholders for some information that is specific to your dev environment. One of those is the location of your TFTP files in the PXE config. The following will fill these in based on the information provided in this document. 

    sudo sed -i 's/@TFTP_PATH@/openxt/g' /srv/tftp/openxt/pxelinux.cfg
    sudo sed -i 's/dhcp/<your ip address>/g' /srv/tftp/openxt/pxelinux.cfg

You also need to provide the answer files with the web server location (this will be configured in following steps). 

    sudo sed -i 's/@NETBOOT_URL@/http:\/\/<your ip address>\/openxt\//g' /srv/tftp/openxt/network.ans
    sudo sed -i 's/@NETBOOT_URL@/http:\/\/<your ip address>\/openxt\//g' /srv/tftp/openxt/network_download_win.ans
    sudo sed -i 's/@NETBOOT_URL@/http:\/\/<your ip address>\/openxt\//g' /srv/tftp/openxt/network_manual.ans
    sudo sed -i 's/@NETBOOT_URL@/http:\/\/<your ip address>\/openxt\//g' /srv/tftp/openxt/network_manual_download_win.ans
    sudo sed -i 's/@NETBOOT_URL@/http:\/\/<your ip address>\/openxt\//g' /srv/tftp/openxt/network_upgrade.ans

That should setup your TFTP server. The next step is to provide the web server with the files that the PXE bootloader will attempt to download during the install process. To do that, you need to do the following:

    sudo cp -Rf /<openxt build>/build-output/openxt-dev--master/repository/packages.main /var/www/openxt/

or, if you can use the following which will just pull the latest from your build. Note that when you create the link, it has to be an absolute path:

    

That should be it. With all of this setup, you should be able to install OpenXT from a PXE menu.

# Troubleshooting

At one point I got the following:

    pxenv_restart_tftp[0001] 

This basically means that PXE was unable to download the target. I then tried to tftp manually the pxelinux.0 file, and it failed with a timeout. I then checked to see if the daemon was running:

    ps aux | grep tftpd

Which came back with nothing. simply doing:

    sudo /etc/init.d/tftpd-hda restart 

Did not work. First I would try this (although it should not matter):

    sudo /etc/init.d/tftpd-hda start
    sudo /etc/init.d/tftpd-hda stop

If that doesn't fix the issue, open the following file:

    sudo vim /etc/default/tftpd-hpa

And add the following:

    RUN_DAEMON="yes"

Then do:

    sudo /etc/init.d/tftpd-hda start
    sudo /etc/init.d/tftpd-hda stop

And you should see things working.  