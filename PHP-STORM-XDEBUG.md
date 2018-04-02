# Steps:

## Step 1: Config PHPSTORM Debugger

Go to Menu > Run > Edit Configurations:

 - Press "+" and select "PHP Remote Debug"

```
Server: Vagrant
IDE Key: PHPSTORM
```
![config2](run-debug.png)


### Step 1.1: Config PHPSTORM Vagrant Server

Press the Add Button > Select PHP Remote Debug


Add a Server with the "..." Icon with this information:

```
Name: Vagrant
Host: 192.168.56.105
Port: 80
Debugger: XDEBUG
```

![config1](server-config.png)

Optional: Use Path Mapping:

```
File:/home/pierre/webapps/webroot
Absolute path on server: /home/vagrant/public_html/webroot
```


## Step 2. Insert a break in the code

## Step 3. Disable Firewall (Optional)

## Step 4. Create cookies / bookmarks for Firefox or Chrome:

![bookmarks](bookmarks.png)

###### Bookmark Debug:

```
javascript:(/** @version 0.5.2 */function() {document.cookie='XDEBUG_SESSION='+'PHPSTORM'+';path=/;';})()
```

###### Bookmark Disable Debug:

```
javascript:(/**%20@version%200.5.2%20*/function()%20{document.cookie='XDEBUG_SESSION='+''+';expires=Mon,%2005%20Jul%202000%2000:00:00%20GMT;path=/;';})()
```

###### Bookmark Debug this page:

```
javascript:(/** @version 0.5.2 */function() {document.cookie='XDEBUG_SESSION='+'PHPSTORM'+';path=/;';document.location.reload();document.cookie='XDEBUG_SESSION='+''+';expires=Mon, 05 Jul 2000 00:00:00 GMT;path=/;';})()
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

