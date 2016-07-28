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