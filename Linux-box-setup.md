## Reviewed for Stretch from Raspbian & on Raspberry Pi 2

### Setting static IP
Need 192.168.1.162 to work with router in ShDen.
TODO: what to edit.

### Enable SSH
```
sudo raspi-config
```

### Get the latest sources
* Ensure git is installed
* Clone the latest SHDEN version to the home directory:
```
cd ~
git clone https://github.com/Shden/Shden.git
```
### Make mercury236
```
cd ~/Shden/mercury236
git submodule init
git submodule update
make
```

### Install OWFS
```
sudo apt-get install owfs
sudo mkdir /mnt/1wire
sudo owfs -u -m /mnt/1wire # Test OWFS is up and running
```

###  Make OWFS start on boot:
Create the boot script /etc/init.d/owfsstart.sh:
```
#!/bin/bash
### BEGIN INIT INFO
# Provides:          <your script name>
# Required-Start:    $all
# Required-Stop:     
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Manage my cool stuff
### END INIT INFO
echo "starting OWFS..."
owfs -u -m /mnt/1wire --allow_other
```
 * Add a line to /etc/fuse.conf
```
user_allow_other
```

 * Make the system running the new boot script:
```
sudo update-rc.d owfsstart.sh defaults
```
* Install Apache and PHP:
```
sudo apt-get install apache2 php5
```

* Apache configuration:
 * Config file location: /etc/apache2/sites-available/default
 * Config file:
```
<VirtualHost *:80>
	ServerAdmin webmaster@localhost

	DocumentRoot /home/den/Shden/shweb
	<Directory />
		Options FollowSymLinks
		AllowOverride None
	</Directory>
	<Directory /home/den/Shden/shweb/>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride AuthConfig
		Order allow,deny
		allow from all
	</Directory>

	ScriptAlias /cgi-bin/ /usr/lib/cgi-bin/
	<Directory "/usr/lib/cgi-bin">
		AllowOverride None
		Options +ExecCGI -MultiViews +SymLinksIfOwnerMatch
		Order allow,deny
		Allow from all
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log

	# Possible values include: debug, info, notice, warn, error, crit,
	# alert, emerg.
	LogLevel warn

	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
 * Restart Apache:
```
sudo /etc/init.d/apache2 restart
```

* Install MySQL
 * ...
 * MySQL support for PHP: ```$ sudo apt-get install php5-mysql```

* Allow non-root access to RS-485 dongle:
 * Add the following line to the end of ```/etc/udev/rules.d/40-scratch.rules```:
```
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ACTION=="add", MODE="0777"
```