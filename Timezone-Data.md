# Timezone Data

To set image default timezone, set `DEFAULT_TIMEZONE` in your local.conf file.

`echo 'DEFAULT_TIMEZONE = "America/Los_Angeles"' >> conf/local.conf`

Timezone Data comes from the recipe [tzone](http://cgit.openembedded.org/openembedded-core/tree/meta/recipes-extended/timezone/tzdata.bb?h=master).

Review the recipe to determine which region contains your desired timezone.

Example
```
echo 'CORE_IMAGE_EXTRA_INSTALL += " \
          tzdata-core \
          tzdata-americas \
          "' >> conf/local.conf
```

## On systemd based systems

List available timezones
```
timedatectl list-timezones
```

timezone status
```
timedatectl status
               Local time: Sun 2022-04-24 10:11:06 PDT     
           Universal time: Sun 2022-04-24 17:11:06 UTC     
                 RTC time: Sun 2022-04-24 17:11:06         
                Time zone: America/Los_Angeles (PDT, -0700)
System clock synchronized: yes                             
              NTP service: active                          
          RTC in local TZ: no        
```

Set timezone
```
set-timezone America/Los_Angeles
```
