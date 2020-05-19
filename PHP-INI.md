Desde la barra de comandos

```
php --ini
```

memory_limit = 128M

# More Memory
```
memory_limit = 4096M
; Uploads
; Note: "post_max_size" should be greater than "upload_max_filesize"
post_max_size           = 1000M
upload_max_filesize     = 900M
max_file_uploads        = 10
```

# Debug
```
xdebug.default_enable   = On
xdebug.profiler_enable  = On
xdebug.remote_enable    = On
xdebug.remote_autostart = On
xdebug.remote_handler   = dbgp
xdebug.remote_port      = 9000
xdebug.idekey           = PHPSTORM
xdebug.remote_log       = /var/log/php/xdebug.log

```

