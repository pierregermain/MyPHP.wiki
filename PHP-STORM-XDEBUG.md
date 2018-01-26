# Steps:

## 1. Config Phpstorm

![config1](server-config.png)

![config2](run-debug.png)

## 2. Insert breaks in the code

## 3. Disable Firewall!

## 4. Create cookies for Firefox or Chrome:

![bookmarks](bookmarks.png)

###### Bookmark Debug:

```
javascript:(/** @version 0.5.2 */function() {document.cookie='XDEBUG_SESSION='+'PHPSTORM'+';path=/;';})()
```

###### Bookmark Disable Debug:

```
javascript:(/**%20@version%200.5.2%20*/function()%20{document.cookie='XDEBUG_SESSION='+''+';expires=Mon,%2005%20Jul%202000%2000:00:00%20GMT;path=/;';})()
```
## 5. Start the Debugger in Phpstorm

## 6. Insert the cookie in your navigator and reload the page

If it fails, see your php.ini!!! Maybe you need:

```
;;;;;;;;;;;;;;;;;;;;;;;;;; 
; Added to enable Xdebug ; 
;;;;;;;;;;;;;;;;;;;;;;;;;; 
; use the following command to find xdebug.so: 
; find / -name 'xdebug.so' 2> /dev/null 
zend_extension="/usr/lib64/php/modules/xdebug.so" 
xdebug.default_enable=1 
xdebug.remote_enable=1 
xdebug.idekey =PHPSTORM 
;xdebug.remote_handler=dbgp 
xdebug.remote_connect_back = 1 
xdebug.remote_autostart=1 
;el local donde se ejecuta phpstorm 
xdebug.remote_host=192.168.1.220 
;xdebug.remote_host=33.33.33.1 
xdebug.remote_port = 9000 
xdebug.remote_log="/var/log/xdebug.log"
```

