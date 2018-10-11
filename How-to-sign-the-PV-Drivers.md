# Sources
* https://www.davidegrayson.com/signing - Great Blogpost!
* Quotes from this blogpost are marked with quotation marks

# How to
* Knowledge for kernel module
    * "Starting with Windows Vista 64-bit, kernel modules must come with a properly-signed security catalog (CAT file)"
    * additionally "in the case of a boot-start driver you are supposed to embed the signature inside the SYS file itself"
    * "The part of Windows that checks signatures for driver package installation is apparently different from the part that checks signatures for loading kernel modules, and they each impose different requirements on the signature."
    * "When it is time load a SYS file into the kernel, it seems that Windows will scan all the files in the security catalog store (C:\Windows\System32\catroot) to see if one of them contains a hash for the SYS file and an adequate signature. If it finds what it is looking for, the loading succeeds."
    * "there are additional requirements for kernel module signatures in Windows 10 1607 and later"
        * "Windows 10 kernel modules must be signed by the [portal](https://msdn.microsoft.com/en-us/windows/hardware/drivers/dashboard/index)"
        * "The portal will only accept driver submissions from you if you sign them with an Extended Validation (EV) certificate"
        * **!!! IMPORTANT !!!** EV Certificates are only issued to organisations, not to natural persons!
        * "This [post about driver signing by Christoph Lüders](http://wrogn.com/tag/driver-signing/) documents his experience purchasing an EV certificate, getting an account on the portal, and going through the attestation route"
    * https://www.globalsign.com/en/code-signing-certificate/ - EV certificate for 3 years ~ 950$
         * "an EV certificate will give you "immediate reputation with Microsoft SmartScreen", making it less likely for users to see random errors when they download signed executables from you."
         * "In particular, you won't be able to download the private key and certificate online; the private key will be provided to you on a USB token (SafeNet eToken 5100) that must be connected to your computer while making signatures."
    * https://www.certum.eu/en/cert_offer_en_open_source_cs/
         * ~~Opensource Code Signing - 120€ incl. Hardware token~~
         * EV Code Signing - 3years - ~1000€ incl. Hardware token
