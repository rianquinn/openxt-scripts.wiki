When you first create a Debian box, you will be presented with a command line (assuming that you do not have a GUI, and if you do, just open a terminal), and run the following:

    su
    apt-get install build-essential git vim ssh sudo
    adduser <user name> sudo
    ifconfig
    exit
    exit

This will get the basics running on your box, as well as provide sudo (stupid Debian doesn't come with this). I added an ifconfig so that you can get the IP address of the box, so that you can ssh into the it from another location if desired. 

Once you have the initial box setup, do the following:

    git clone https://github.com/rianquinn/openxt-scripts.git
    cd openxt-scripts
    sudo ./debian-is-stupid.sh

The following commands will get you some helpful scripts for setting up OpenXT, and it will make some mods to the box so that it is less stupid. 

At this point, everything is ready to go to start building OpenXT. The following scripts were written by Chris, and they basically will do everything for you, that you see in the OpenXT Wiki, and have been tailored to Debian Wheezy. Note that they ask for a "tree name". I have used "vanilla" in this case, since most poeple will just be working on vanilla OpenXT, but if you want to create another build tree, you can do so by running steps 2 & 3 again, and replacing vanilla, with something else. 

    ./step1-prep.sh
    ./step2-create-source-tree.sh vanilla
    ./step3-create-build-tree.sh vanilla

When these are complete, you should have a working build tree that you can compile against.

    cd ~/openxt/builds/vanilla

The final step for building OpenXT is to run the following command

    ./do_build.sh -s initramfs,stubinitramfs,dom0,uivm,ndvm,syncvm,sysroot,installer,installer2,ship