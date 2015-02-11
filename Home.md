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
    openxt-scripts
    sudo ./debian-is-stupid.sh

The following commands will get you some helpful scripts for setting up OpenXT, and it will make some mods to the box so that it is less stupid. 

