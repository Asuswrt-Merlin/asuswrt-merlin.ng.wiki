Once I wanted to upload Merlin firmware on RT-BE92U, it freezed on "Applying ...". To resolve, I entered below commands in SSH and then uploaded the firmware file via WebUI na dit worked perfectly.
               nvram set boot_wait=on
               nvram set flash_stat=1
               nvram set skip_check=1
               nvram set DOWNGRADE_CHECK_PASS=1
               nvram commit
               reboot