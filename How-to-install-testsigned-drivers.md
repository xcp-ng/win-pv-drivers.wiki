Source: https://docs.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option

# Steps

* start a `cmd` as admin, type:
```
Bcdedit.exe -set TESTSIGNING ON
```
* reboot
* now windows shows "Test mode" in the right corner (above the clock)
* import cert into certstore (just double click on the *.pfx file), accept the defaults
    * there is an individual *.pfx file for each driver
* install drivers as usual