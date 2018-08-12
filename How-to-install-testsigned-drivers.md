
* `cmd` as admin (https://docs.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option)
```
Bcdedit.exe -set TESTSIGNING ON
```
* reboot; now windows shows "Test mode" in the right corner (above the clock)
* import cert into certstore, just double click on the *.pfx file
* install drivers as usual