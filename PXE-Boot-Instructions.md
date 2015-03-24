To get OpenXT to install using PXE Boot, these instructions assume that you already have a PXE Boot server that will point to your development box. On your development box, there are a number of things you must do to get things up and running. Hopefully, this list provides all of them. First you need to install a TFTP server and a web server. Assuming that you are using Debian Wheezy 32bit, do the following (see my other instructions for getting the Debian environment up and running):

    sudo apt-get install apache2 tftpd-hpa syslinux

The package "syslinux" will provide a bunch of binaries that will be used as the PXE server and the other two packages should provide the following folders (if it doesn't, create them, and validate your default configs for tftp and apache)

    /srv/tftp
    /var/www

In each of these folders, you should create an openxt folder as follows:

    sudo mkdir /srv/tftp/openxt
    sudo mkdir /var/www/openxt

The TFTP server is used to support PXE, while the web server is used to provide access to packages that the PXE bootloader needs to download. The first thing we will setup is the TFTP server contents. Copy the following files into your tftp folder, as well as create the PCE config directory:

    sudo cp /usr/lib/syslinux/pxelinux.0 /srv/tftp/
    sudo cp /usr/lib/syslinux/menu.c32 /srv/tftp/
    sudo cp /usr/lib/syslinux/memdisk /srv/tftp/
    sudo cp /usr/lib/syslinux/mboot.c32 /srv/tftp/
    sudo cp /usr/lib/syslinux/chain.c32 /srv/tftp/
    sudo mkdir /srv/tftp/pxelinux.cfg

Next, we need to add the default menu for the PXE server. You can do this by editing the following file

    sudo vim /srv/tftp/pxelinux.cfg/default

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

    sudo ln -s /<openxt build>/build-output/openxt-dev--master/repository/packages.main /var/www/openxt/packages.main

That should be it. With all of this setup, you should be able to install OpenXT from a PXE menu.

# Troubleshooting

At one point I ended up out of now where getting:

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