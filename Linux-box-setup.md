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

#### Install mercury-mon as a service
1. Create service file
```
$ sudo nano /etc/systemd/system/mercury-mon.service
```
content as follows:
```
Description=mercury-mon

Wants=network.target
After=syslog.target network-online.target

[Service]
Type=simple
ExecStart=/home/den/Shden/mercury236/mercury-mon /dev/ttyUSB0 17250
Restart=on-failure
RestartSec=10
KillMode=process

[Install]
WantedBy=multi-user.target
```
2. Reload services:
```
$ sudo systemctl daemon-reload
```
3. Enable the service:
```
$ sudo systemctl enable mercury-mon
```
4. Start the service:
```
$ sudo systemctl start mercury-mon
```
5. Check the status of service:
```
$ systemctl status mercury-mon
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
# Provides:          OFWS start on boot
# Required-Start:    $all
# Required-Stop:     
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: OFWS start on boot
### END INIT INFO
echo "starting OWFS..."
owfs -u -m /mnt/1wire --allow_other
```
Make the system running the new boot script:
```
sudo update-rc.d owfsstart.sh defaults
```
Add a line to /etc/fuse.conf
```
user_allow_other
```
### Install Apache and PHP:
```
sudo apt-get install apache2 php
```

* Apache configuration:
 * Config file /etc/apache2/sites-available/shden-80-protected.conf:
 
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
                AllowOverride All
                AuthType Basic
                AuthName "Restricted Content"
                AuthUserFile /home/den/Shden/secure/apasswords
                Require valid-user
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

 * Config file /etc/apache2/sites-available/shden-81-internal.conf:
```
Listen 81

<VirtualHost *:81>
	ServerAdmin denis.afanassiev@gmail.com
	ServerName shden_internal
	DocumentRoot /home/den/Shden/shweb
	<Directory />
		Options FollowSymLinks
		AllowOverride None
	</Directory>
	<Directory /home/den/Shden/shweb/>
		Options Indexes FollowSymLinks MultiViews
		AllowOverride All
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

 * Enable config:
```
sudo a2ensite shden-80-protected.conf
sudo a2ensite shden-81-internal.conf
```

 * Restart Apache:
```
sudo /etc/init.d/apache2 restart
```

###  Install MySQL
Note that in Debian Stretch MySQL was replaced with MariaDB
 * ```$ sudo apt-get install mysql-server```
 * MySQL support for PHP: ```$ sudo apt-get install php7.0-mysql```

Restore DB, go to db directory first, then:
```
$ sudo mysql -u root
CRTEATE DATABASE SHDEN;
quit

$ sudo mysql -u root -D SHDEN < create_db.sql 
$ sudo mysql -u root -D SHDEN < sp_change_presence.sql 
$ sudo mysql -u root -D SHDEN < sp_get_power_statistics.sql 
$ sudo mysql -u root -D SHDEN < sp_get_statistics.sql 
$ sudo mysql -u root -D SHDEN < sp_heating_consumption.sql 
$ sudo mysql -u root -D SHDEN < sp_add_heating_record.sql
```

### RS-485 dongle
* Allow non-root access to RS-485 dongle:
 * Add the following line to the end of ```/etc/udev/rules.d/40-scratch.rules```:
```
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ACTION=="add", MODE="0777"
```

### Node.js
```
$ curl -sL https://deb.nodesource.com/setup_7.x | sudo bash -
$ sudo apt-get install nodejs
$ sudo apt-get install npm
cd ~/ShDen/shc
npm install
```

### Cron setup

```
* * * * * node /home/den/Shden/shc/heating.js --csv >> /home/den/Shden/shc/log/heating.log

* * * * * /home/den/Shden/mercury236/mercury236 /dev/ttyUSB0 --csv >> /home/den/Shden/shc/log/power.log

*/3 * * * * node /home/den/Shden/shc/ventilation.js >> /home/den/Shden/shc/log/ventilation.log

*/30 * * * * curl localhost/API/1.1/repellers/RefreshPulse

*/10 * * * * /home/den/Shden/db/logdbimport
```