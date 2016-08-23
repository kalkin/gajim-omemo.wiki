## Setting Up OMEMO

### Debian

#### Debian stretch

You don't need anything with pip at the moment, just use apt:

 1. ```sudo apt install gajim```
 2. ```sudo apt install python-axolotl```
 3. ```sudo apt install python-protobuf```
 4. start gajim
   1. Open plugin manager
   2. Update plugin manager
   3. Install "OMEMO Multi-End and Object Encryption" plugin
   4. restart gajim

Verify Fingerprints in the Fingerprint Menu, before you can Chat.

If the Plugin doesnt show under Plugins, or its not possible to activate

```pip install protobuf==2.6.1 python-axolotl```

### Ubuntu

Tested on Ubuntu 16.04 LTS and Ubuntu 14.04.5 LTS

1. check if you have Gajim 0.16.5 or higher

if you have python3 installed use pip2, Gajim is a python2 application

2. `sudo apt-get install build-essential libssl-dev libffi-dev python-dev`
3. `sudo pip install cryptography --upgrade`
4. `sudo pip install python-axolotl`
5. Restart Gajim, and activate OMEMO in Gajims PluginManager