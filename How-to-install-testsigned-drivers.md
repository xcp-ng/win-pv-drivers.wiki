# Sources
* [1] https://docs.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option
* [2] https://docs.microsoft.com/en-us/windows-hardware/drivers/install/installing-a-test-certificate-on-a-test-computer


# Steps

* start a `cmd` as admin, type:
```
Bcdedit.exe -set TESTSIGNING ON
```
* reboot
* now windows shows "Test mode" in the right corner (above the clock)
* import cert into certstore (just double click on the *.pfx file), ~~accept the defaults~~
    * there is an individual *.pfx file for each driver
    * "The test certificates that are used to embed signatures in driver files and to sign a driver package's catalog file must be added to the **Trusted Root Certification Authorities certificate store** AND the **Trusted Publishers certificate store**." [2]
* install PV-tools as usual