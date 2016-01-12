新服务器启用初始化
qsun1999 edited this page 2 days ago · 8 revisions
 Pages 4
Home
BetterDebt开发相关的工具及相关规范
新服务器启用初始化
生产环境程序初始化文档
 Add a custom sidebar
Clone this wiki locally

	
 Clone in Desktop
服务器系统
ubuntu 14.04

用sudo安装
sudo -i

更新源
更新nginx源 （Jenny － 确认一下是否自动更新）

vim /etc/apt/source.list
加入
deb http://nginx.org/packages/mainline/ubuntu/ trusty nginx
deb-src http://nginx.org/packages/mainline/ubuntu/ trusty nginx
更新php源 （Jenny － 确认一下是否自动更新）

add-apt-repository ppa:ondrej/php5-5.6
apt-get update
apt-key adv --keyserver keyserver.ubuntu.com --recv-keys **********
apt-get update
需安装程序
apt-get install curl nginx php5-fpm php5-mysql php5-curl php5-mcrypt git

curl

apt-get install curl

nginx

apt-get install nginx

php-fpm

apt-get install php5-fpm

php-mysql

apt-get install php5-mysql

php-curl

apt-get install php5-curl

php-mcrypt

apt-get install php5-mcrypt

git

apt-get install git

composer

curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/bin/composer
nginx
开启nginx

service nginx start

热加载新配置

nginx -s reload

nginx 配置路径

/etc/nginx/sites-enabled/default 

nginx 配置(参考)

server {
       listen 80;
       server_name  briteline.supernovacompanies.com;
       return 301 https://$host$request_uri;
 }

server {
    charset utf-8;
    listen       443 default_server ssl;
    server_name  briteline.supernovacompanies.com;
    ssl_certificate     /etc/ssl/star_supernovacompanies_com.crt;
    ssl_certificate_key /etc/ssl/star_supernovacompanies_com.key;
    ssl_protocols       TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    client_max_body_size 128M;

    root   /var/www/betterdebt/frontend/web;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location /education/ {
        alias /var/www/education/;
        index index.php index.html index.htm;
    }

    location /template/ {
        alias /var/www/betterdebt/template/;
        index index.php index.html index.htm;
    }

    location /admin/ {
        alias /var/www/betterdebt/backend/admin/;
        index index.php index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }

    # proxy the PHP scripts to Apache listening on 127.0.0.1:80
    #
    #location ~ \.php$ {
    #    proxy_pass   http://127.0.0.1;
    #}

    location ~ ^/education.+.php$ {
            alias /var/www/;
            #fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            include fastcgi_params;
    }



    location ~ ^/template.+.php$ {
            alias /var/www/betterdebt/;
            #fastcgi_pass 127.0.0.1:9000;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            include fastcgi_params;
    }

    location ~ ^/admin/.*\.php$ {
            alias /var/www/betterdebt/backend/;
            include fastcgi_params;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_pass unix:/var/run/php5-fpm.sock;
            try_files $uri =404;
    }



     location ~ \.php$ {
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root/$fastcgi_script_name;
        #fastcgi_pass   127.0.0.1:9000;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        try_files $uri =404;
    }

    location ~ /\.(ht|svn|git) {
        deny all;
    }
    # deny access to .htaccess files, if Apache's document root
    # concurs with nginx's one
    #
    #location ~ /\.ht {
    #    deny  all;
    #}
}
安装SSL certificate
Combine the two certificates (root certificates and intermediate certificate) change certificate owner to be root change it to be read only by root

cat 22b43cecd522d77.crt gd_bundle-g2-g1.crt >> star_supernovacompanies_com.crt
chown root:root star_supernovacompanies_com.crt
chown root:root star_supernovacompanies_com.key
mv star_supernovacompanies_com* /etc/ssl/