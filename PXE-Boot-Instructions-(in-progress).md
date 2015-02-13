To get OpenXT to install using PXE Boot, these instructions assume that you already have a PXE Boot server that will point to your development box. On your development box, there are a number of things you must do to get things up and running. Hopefully, this list provides all of them. First you need to install a TFTP server and a web server. Assuming that you are using Debian Wheezy 32bit, do the following (see my other instructions for getting the Debian environment up and running):

    sudo apt-get install apache2 tftpd-hpa

This should provide the following folders (if it doesn't, create them)

    /srv/tftp
    /var/www

In each of these folders, you should create an openxt folder as follows:

    sudo mkdir /srv/tftp/openxt
    sudo mkdir /var/www/openxt

The TFTP server is used to support PXE, while the web server is used to provide access to packages that the PXE bootloader needs to download. The first thing we will setup is the TFTP server contents. Modify the following file to provide a default menu entry:

    sudo vim /srv/tftp/pxelinux.cfg/default

with the following contents:

    default vesamenu.c32
    prompt 0
    timeout 0
    ONTIMEOUT local

    MENU TITLE MY PXE MENU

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

