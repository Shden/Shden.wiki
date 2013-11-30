* Ensure git is installed
* Clone the latest SHDEN version to the home directory:
```
cd ~
git clone https://github.com/Shden/Shden.git
```
* Make controllers:
cd Shden/shc
make
```
* Build latest OWFS
 * Nice article on how to build OWFS: [http://dtopcms.ru/docs/debian/owfs.shtml](http://dtopcms.ru/docs/debian/owfs.shtml)
 * Don't forget to get LIBUSB first apt-get install libusb-dev
* sudo mkdir /mnt/1wire
* Test OWFS is up and running: 
```
/opt/owfs/bin/owfs -u -m /mnt/1wire
```
* Make OWFS start on boot:
 * Create the boot script:
```
sudo cat /etc/init.d/owfsstart.sh <<
#!/bin/bash
echo "starting OWFS..."
/opt/owfs/bin/owfs -u -m /mnt/1wire
```
 * Make the system running the new boot script:
```
update-rc.d owfsstart.sh defaults
```