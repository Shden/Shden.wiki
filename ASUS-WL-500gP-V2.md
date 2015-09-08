ASUS WL-500gP V2

# For 4G on Huawei E3272
* Finally managed to use E3272 with the current router, same firmware. Changes:
 * ```AT^SETPORT="FF;10,12"``` - modem only mode.
 * Vendor and product code updated to ```12d1x1506```
 * NB: didn't really tested 3g/4g mode hard selection on modem, probably will have to do that later.

## Also
* Lots of reading on the topic: http://4pda.ru/forum/index.php?showtopic=508842&st=6220.
 * Universal configuration approach: http://4pda.ru/forum/index.php?s=&showtopic=508842&view=findpost&p=29880601. This didn't really worked, though seems to be close to a working approach.

# For 3G on Huawei E1550
* Firmware upgrade: 
 * http://oleg.wl500g.info/
 * http://koppel.cz/cdmawifi/download/171/ (worked with USB modem right). Last time [this one] (http://koppel.cz/cdmawifi/download/171/WL500gpV2-1.9.2.7-10-USB-1.71.trx) was used. Actually it turned out to be 2.4 kernel ;-) And this is working good enough currently.
 * http://code.google.com/p/wl500g/, **start trying this** http://wl500g.googlecode.com/files/WL500gpv2-1.9.2.7-rtn-r3497.trx
 * A new build 3702 http://wl500g.googlecode.com/files/WL500gpv2-1.9.2.7-rtn-r3702.trx
* [[Router restart]] - restart script if uplink does not work
* Router setup article: [Настройка роутера WL500g Premium](http://ru.wikibooks.org/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0_%D1%80%D0%BE%D1%83%D1%82%D0%B5%D1%80%D0%B0_WL500g_Premium)
* To check out: SMS module and OpenWRT build instructions: http://smstools3.kekekasvi.com/topic.php?id=584
* 3G modem settings for Megafon: ![](https://github.com/Shden/Shden/blob/master/asus/2014-08-13%2015.29.50.png)

## Disabling onboard CD-ROM and card reader
In order to make Megafon USB modem [[HUAWEI E1550]] work, its onboard CD-ROM and card reader should be disabled:

* AT^U2DIAG=0 (устройство в режиме только модем)
* AT^U2DIAG=1 (устройство в режиме модем + CD-ROM)
* AT^U2DIAG=255 (устройство в режиме модем + CD-ROM + Card Reader)
* AT^U2DIAG=256 (устройство в режиме модем + Card Reader).

## GPRS/EDGE/3G/WCDMA mode selection commands

* AT^SYSCFG=13,1,3FFFFFFF,2,4 (только GPRS/EDGE)
* AT^SYSCFG=14,2,3FFFFFFF,2,4 (Только 3G/WCDMA) [selected]
* AT^SYSCFG=2,1,3FFFFFFF,2,4 (предпочитать GPRS/EDGE)
* AT^SYSCFG=2,2,3FFFFFFF,2,4 (предпочитать 3G/WCDMA)

## Installing OWFS
* Flashdrive should be mounted on /opt
* ipkg should work
* modify /opt/etc/ipkg.conf to add Oleg's repository with OWFS build for ASUS WL-500G:
```
src/gz optware http://wl500g.googlecode.com/svn/ipkg/optware-d
```
* ipkg update
* ipkg install owfs

## Current Brod
Product ID:	WL500gpv2
Firmware Version:	1.9.2.7
Firmware Release:	1.9.2.7-10-USB-1.71