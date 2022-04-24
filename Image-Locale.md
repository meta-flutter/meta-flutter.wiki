# Image Locale

To set the available locales for an image assign the following variables in conf/local.conf
```
echo 'ENABLE_BINARY_LOCALE_GENERATION = "1"' >> conf/local.conf
echo 'GLIBC_GENERATE_LOCALES = "en_US.UTF-8 es_US.UTF-8"' >> conf/local.conf
echo 'IMAGE_LINGUAS_append = " en-us es-us"' >> conf/local.conf
```

If you use direct assignment opposed to append, chances are the locale will not change as many images use a direct assignment in image recipe.

## On systemd based system

list available locale
```
localectl list-locales
```