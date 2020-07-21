# 1. Grant the web app access to DB
```
sudo mysql -u root
GRANT ALL ON SHDEN.* TO webuser@localhost IDENTIFIED BY 'webuser';
```

# SSL certificate installation
* SSL certificate instructions: http://www.garex.net/apache/
 * openssl configuration @ misty
* Step by step:
 * Create new CA, server and client certs using ```createSSLCert``` script
 * Copy brodSSL.tar to remote host: scp brodSSL.tar den@85.26.213.178:~/
 * ssl to the box
 * Unpack tar -xf brodSSL.tar
 * sudo mv CA/brodCA.CRT Shden/secure/CA/
 * sudo mv server/certificates/brodWEB.CRT Shden/secure/certificates/
 * sudo mv server/keys/brodWEB.KEY Shden/secure/keys/

# REST server setup

* Needed for switches for now and probably for more in the future
* I use https://github.com/jacwright/RestServer implementation
* Setup procedure:
 * Make sure RestServer.php in the web rood directory
 * Enable mod_rewrite for apache, read here for instructions: http://stackoverflow.com/questions/12592215/install-and-configure-mod-rewrite-for-apache-2-on-mac-os-x-for-zend-framework-2
 * Add rewrite rule section to .htacceess in the web root directory, example is here https://github.com/jacwright/RestServer/blob/master/README.md
 * Check index.php