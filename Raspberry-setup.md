## Reviewed for Raspberry Pi 3

### 1. Setting static IP
Need 192.168.1.162 to work with router in ShDen.

How to set up:
```
sudo nano /etc/dhcpcd.conf
```
Edit to get smth like:

```
interface eth0
static ip_address=192.168.1.162
static routers=192.168.1.1
static domain_name_servers=192.168.1.1
```

### 2. Enable SSH
```
sudo raspi-config
```

### 3. Get the latest sources
* Ensure git is installed
* Clone the latest SHDEN version to the home directory:
```
cd ~
git clone https://github.com/Shden/Shden.git
```
### 4. Make mercury236
```
cd ~/Shden/mercury236
git submodule init
git submodule update
make
```

#### 4.1. Install mercury-mon as a service
4.1.1. Create service file
```
sudo nano /etc/systemd/system/mercury-mon.service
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
4.1.2. Reload services:
```
sudo systemctl daemon-reload
```
4.1.3. Enable the service:
```
sudo systemctl enable mercury-mon
```
4.1.4. Start the service:
```
sudo systemctl start mercury-mon
```
4.1.5. Check the status of service:
```
systemctl status mercury-mon
```

### 5. Install OWFS
```
sudo apt-get install owfs
sudo mkdir /mnt/1wire
sudo owfs -u -m /mnt/1wire # Test OWFS is up and running
```

###  6. Make OWFS start on boot:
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
sudo chmod +x /etc/init.d/owfsstart.sh
sudo update-rc.d owfsstart.sh defaults
```
Add a line to /etc/fuse.conf
```
user_allow_other
```
### 7. Apache and PHP

#### 7.1. Install Apache
```
sudo apt-get install apache2 php
```

#### 7.2. Apache configuration:

##### 7.2.1. Make sure /etc/apache2/apache2.conf has / directory commented out:

```
#<Directory />
#	Options FollowSymLinks
#	AllowOverride None
#	Require all denied
#</Directory>
```

##### 7.2.2. Vitual host at port 80 setup:

```
sudo nano /etc/apache2/sites-available/shden-80-protected.conf
```

contents:
 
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

##### 7.2.3. Vitual host at port 81 setup:

```
sudo nano /etc/apache2/sites-available/shden-81-internal.conf
```

contents:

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

 * Add passwords for access via port 80:

```
mkdir /home/den/Shden/secure
sudo htpasswd -c /home/den/Shden/secure/apasswords [username]
```

 * Enable mod_rewrite for API

```
sudo a2enmod rewrite
```

 * Restart Apache:
```
sudo /etc/init.d/apache2 restart
```

###  8. Install MariaDB

8.1. ```sudo apt-get install mariadb-server```

8.2. MySQL support for PHP: ```sudo apt-get install php-mysql```

Restore DB, go to db directory first, then:
```
sudo mysql -u root
CREATE DATABASE SHDEN;
quit

cd ~/Shden/db
./create-db.sh
```

### 9. RS-485 dongle
* Allow non-root access to RS-485 dongle:
 * Add the following line to the end of ```/etc/udev/rules.d/40-scratch.rules```:
```
ATTRS{idVendor}=="1a86", ATTRS{idProduct}=="7523", ACTION=="add", MODE="0777"
```

### 10. Node.js

Note: Node 7 is deprecated as of now. Version should be upgraded sooner rather than later!!!

```
curl -sL https://deb.nodesource.com/setup_7.x | sudo bash -
sudo apt-get install nodejs
sudo apt-get install npm
cd ~/Shden/shc
npm install
```

### 11. Cron setup

```
crontab -e
```

```
* * * * * node /home/den/Shden/shc/heating.js --csv >> /home/den/Shden/shc/log/heating.log

* * * * * /home/den/Shden/mercury236/mercury236 /dev/ttyUSB0 --csv >> /home/den/Shden/shc/log/power.log

*/3 * * * * node /home/den/Shden/shc/ventilation.js >> /home/den/Shden/shc/log/ventilation.log

*/30 * * * * curl localhost/API/1.1/repellers/RefreshPulse

*/10 * * * * /home/den/Shden/db/logdbimport
```

### 12. Controllers setup

12.1. Create or copy (from local) ```api-credentials.json``` file in ```shc/config``` directory.

12.2. Allow www-data access to ```heating.json```

```
cd ~/Shden/shc/config
sudo chown www-data:www-data heating.json 
sudo chmod g+rw heating.json 
```