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