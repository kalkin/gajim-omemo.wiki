## Setting Up OMEMO

### Debian

There is a package `gajim-omemo` in Debian Backports and Unstable

### Ubuntu

#### Install Gajim-OMEMO Plugin

Tested on Ubuntu 16.04 LTS and Ubuntu 14.04.5 LTS

1. check if you have Gajim 0.16.5 or higher

if you have python3 installed use pip2, Gajim is a python2 application

2. `sudo apt-get install build-essential libssl-dev libffi-dev python-dev`
3. `sudo apt-get install python-cryptography`
4. `sudo apt-get install python-axolotl`
5. you have to downgrade protobuf due to a bug in python-axolotl
`sudo pip2 install protobuf==2.6.1`
6. Restart Gajim, and activate OMEMO in Gajims PluginManager

#### Install latest Gajim-Version

First you have to add the gajim repository to your repository source list.
    
     deb ftp://ftp.gajim.org/debian unstable main 

Caution: Third-party software can harm your system!

When you can update the repository and install the keyring of the gajim repository:

    sudo apt-get update && sudo apt-get install gajim-dev-keyring

Now you have to decide if you want the latest stable version or the nightly.

For stable:

    sudo apt-get install gajim

For nightly:

    sudo apt-get install gajim-nightly