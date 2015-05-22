* http://www.jquerymobile.com - not sure this is relevant
* JPGraph: http://jpgraph.net/download/download.php?p=5
 * GD support installation:

```
sudo apt-get install php5-gd
``` 
 * JpGraph 25128 error fix: http://colekcolek.com/2012/05/16/how-to-fix-jpgraph-error-the-function-imageantialias-is-not-available/

* SSL certificate instructions: http://www.garex.net/apache/
 * openssl configuration @ misty

# REST server setup

* Needed for switches for now and probably for more in the future
* I use https://github.com/jacwright/RestServer implementation
* Setup procedure:
 * Make sure RestServer.php in the web rood directory
 * Enable mod_rewrite for apache, read here for instructions: http://stackoverflow.com/questions/12592215/install-and-configure-mod-rewrite-for-apache-2-on-mac-os-x-for-zend-framework-2
 * Add rewrite rule section to .htacceess in the web root directory, example is here https://github.com/jacwright/RestServer/blob/master/README.md
 * Check index.php