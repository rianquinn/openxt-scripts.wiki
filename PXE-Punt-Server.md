If your like me, you have a router that you purchased from Amazon at home, and would like to setup a simple PXE punt server so that you can PXE boot install OpenXT. For instructions on how to setup the actual PXE server that is used to install OpenXT, see these instructions. 

https://github.com/rianquinn/openxt-scripts/wiki/PXE-Boot-Instructions

This these instruction, you will be able to setup a second machine (in my case it'a VM) that acts as the PUNT server to tell your test box, how to get to your OpenXT PXE server. 

To start, download Debian Wheezy, and install it. I don't include anything other than the standard utilities when I do the initial install. Once you get to the first command prompt, do the following:

    su
    apt-get install ssh vim sudo dnsmasq syslinux
    adduser <user name> sudo
    ifconfig
    exit
    exit

As with my other instructions, I run an ifconfig so that you can get the IP address and ssh from another terminal to the box (provides cut/paste). Once you have done this, you need to setup dnsmasq. 

    sudo mkdir /srv/tftp/
    sudo vim /etc/dnsmasq.conf

Add the following to the top of the config

    dhcp-boot=pxelinux.0
    log-dhcp
    dhcp-option=vendor:PXEClient,6,2b
    dhcp-no-override
    pxe-prompt="Press F8 for boot menu", 0
    pxe-service=X86PC, "Boot from network", pxelinux
    pxe-service=X86PC, "Boot from network iPXE", undionly
    pxe-service=X86PC, "Boot from local hard disk", 0
    dhcp-range=<YOUR IP ADDRESS>,proxy,255.255.255.0
    enable-tftp
    tftp-root=/srv/tftp/

Now you need to provide the tftp server the bootloader. We get this from syslinux:

    sudo cp /usr/lib/syslinux/pxelinux.0 /srv/tftp/
    sudo cp /usr/lib/syslinux/menu.c32 /srv/tftp/
    sudo cp /usr/lib/syslinux/memdisk /srv/tftp/
    sudo cp /usr/lib/syslinux/mboot.c32 /srv/tftp/
    sudo cp /usr/lib/syslinux/chain.c32 /srv/tftp/
    sudo mkdir /srv/tftp/pxelinux.cfg

We also need to create the default menu that will be shown:

    sudo vim /srv/tftp/pxelinux.cfg/default

And add the following to the menu:

    default menu.c32
    prompt 0

    menu title OpenXT Punt Server
    MENU AUTOBOOT Starting System in # seconds

    TIMEOUT 100
    ONTIMEOUT OpenXT

    LABEL Cobbler
        MENU LABEL PUNT OpenXT
        menu default
        KERNEL pxechain.com
        APPEND <OpenXT Build IP Address>::/pxelinux.0
  
Now that everything is setup, you need to restart the server to get everything setup and running. 

    sudo /etc/init.d/dnsmasq restart