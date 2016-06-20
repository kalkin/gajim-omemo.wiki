# About
This document is a **DRAFT**. It describes how to compile the `gajim-omemo` dependencies for Windows. 

# Steps
1. Install [python 2.7.x](https://www.python.org/downloads/release/python-279/)
2. Install [mingw](https://github.com/develersrl/gccwinbinaries) compiler
3. In PYTHONPATH\Lib\distutils create a file called distutils.cfg and add these lines:
    
    ```
    [build]
    compiler=mingw32
    ```
4. `pip install python-axolotl`
    
    or
    
    Checkout `git@github.com:tgalal/python-axolotl.git`
    
    Install ```python setup.py install```

7. If pycrypto fails to install with some "chmod error". You can install it separately using something like 
```easy_install http://www.voidspace.org.uk/downloads/pycrypto26/pycrypto-2.6.win32-py2.7.exe```
and then rerun the install command again
8. You should have the following files `axolotl pkg_resources.py google pkg_resources.py axolotl_curve25519.pyd` in `PYTHONPATH\Lib\site-packages`. Copy this files to the plugin dir