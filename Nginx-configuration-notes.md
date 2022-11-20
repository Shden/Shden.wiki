# Install Nginx & remove Apache2
```
sudo apt-get remove nginx-common
sudo apt-get update
sudo apt-get install nginx

sudo systemctl stop apache2
sudo systemctl disable apache2
sudo apt-get remove apache2

sudo systemctl start nginx
sudo systemctl enable nginx
```
# Nginx configuration
```
sudo unlink /etc/nginx/sites-enabled/default
cd /etc/nginx/sites-available/
sudo nano webUI-API.conf
```
## webUI-API.conf
```
server {
    listen 443 ssl;
    ssl_certificate /etc/WebAPISSL/server.crt;
    server_name ec2-18-184-115-169.eu-central-1.compute.amazonaws.com;
    ssl_certificate_key /etc/WebAPISSL/server.nopass.key;
    ssl_client_certificate /etc/WebAPISSL/ca.crt;
    ssl_verify_client on;

    keepalive_timeout 70;

    access_log /var/log/nginx/ec2-18-184-115-169-access.log;

    location /API/ {

      proxy_pass          http://localhost:3001;
      proxy_read_timeout  90;
    }

    location ~ \.php$ { 
      root /home/den/Shden/shweb/;
      try_files $uri =404; 
      include /etc/nginx/fastcgi.conf;
      fastcgi_pass unix:/run/php/php7.4-fpm.sock; 
    }

    location ~ \.(css|js)$ {
      root /home/den/Shden/shweb/;
    }
}
```

## Link, test and start configuration:
```
sudo ln -s /etc/nginx/sites-available/webUI-API.conf /etc/nginx/sites-enabled/webUI-API.conf
sudo service nginx configtest
sudo service nginx restart
```

## Quick check
```curl https://localhost/API/1.2/status/GetHouseStatus``` - this should return ```400 Bad request No required SSL certificate was sent.```


# Generate nginx SSL certificates
Go to SSL/nginx folder on MBP 

## Create CA
```
openssl req -new -newkey rsa:4096 -nodes -keyout ca.key -x509 -days 500 -subj /C=RU/ST=St.Petersburg/L=St.Petersburg/O=ShWade/OU=Den/CN=Den/emailAddress=denis.afnassiev@gmail.com -out ca.crt
```
## Server
### Create server key 
```
openssl genrsa -des3 -out server.key 4096
```
### Create server certificate signing request
note that CN should match server domain and OU to be unique
```
openssl req -new -key server.key -out server.csr -subj '/C=RU/ST=St.Petersburg/L=St.Petersburg/O=ShWade/OU=WebUI-API/CN=172.31.40.108/emailAddress=denis.afanassiev@gmail.com'
```
### Sign the request
```
openssl x509 -sha256 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -set_serial 01 -out server.crt
```
### Create key version with no password
```
openssl rsa -in server.key -out server.nopass.key
```
### Transfer 3 items to the server (EC2 public address should be used):
```
scp -i ~/AWS/DA-AWS-key.pem server.crt den@ec2-3-68-66-142.eu-central-1.compute.amazonaws.com:~
scp -i ~/AWS/DA-AWS-key.pem server.nopass.key den@ec2-3-68-66-142.eu-central-1.compute.amazonaws.com:~
scp -i ~/AWS/DA-AWS-key.pem ca.crt den@ec2-3-68-66-142.eu-central-1.compute.amazonaws.com:~
```
## Client
### Create client key and certificate signing request
```
openssl req -new -newkey rsa:4096 -nodes -keyout client.key -subj /C=RU/ST=St.Petersburg/L=St.Petersburg/O=ShWade/OU=Client/CN=172.31.40.108/emailAddress=denis.afnassiev@gmail.com -out client.csr
```
### Sign the request
```
openssl ca -config ca.config -in client.csr -out client.crt -batch
```
### Create .p12 for browsers
```
openssl pkcs12 -export -in client.crt -inkey client.key -certfile ca.crt -out webapi.p12 -passout pass:q1w2e3
```

# Install PHP 
```
sudo apt-get install nginx php7.4-fpm
```

Now restart nginx and test https API works:
```
sudo service nginx restart
curl -k --key client.key --cert client.crt --url https://ec2-18-184-115-169.eu-central-1.compute.amazonaws.com/API/1.2/status/GetHouseStatus
```
