# Sources
* https://www.davidegrayson.com/signing - Great Blogpost!
* Quotes from this blogpost are marked with quotation marks

# How to
* What to sign (kernel modul)
    * Installer
    * "Starting with Windows Vista 64-bit, kernel modules must come with a properly-signed security catalog (CAT file)"
    * additionally "in the case of a boot-start driver you are supposed to embed the signature inside the SYS file itself"
    * "there are additional requirements for kernel module signatures in Windows 10 1607 and later"
        * "The part of Windows that checks signatures for driver package installation is apparently different from the part that checks signatures for loading kernel modules, and they each impose different requirements on the signature."
        * "When it is time load a SYS file into the kernel, it seems that Windows will scan all the files in the security catalog store (C:\Windows\System32\catroot) to see if one of them contains a hash for the SYS file and an adequate signature. If it finds what it is looking for, the loading succeeds."