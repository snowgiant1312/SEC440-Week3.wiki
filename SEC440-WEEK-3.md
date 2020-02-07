u1,u2,u3 base configurations

IPV4 - 10.0.5.115, 10.0.5.116, 10.0.5.117

Gateway - virtual address 10.0.5.1

Database servers mariadb install config:

>sudo apt install mariadb-server

>sudo mysql_secure_installation (-y to all)

edit bind-address to database server's address in /etc/mysql/mariadb.conf.d/50-server.cnf file

my.cnf


web02,03 configurations

yum install php-gd, yum install php-mysql, yum install php, yum install mariadb

wget http://wordpress.org/latest.tar.gz ---> tar xzvf latest.tar.gz

mkdir /var/www/html/wp-content/uploads

chown -R apache:apache /var/www/html/*

cp wp-config-sample.php wp-config.php


HAPROXY SETTINGS:
frontend http_front

bind *:80

stats uri /haproxy?stats

acl url_blog path_beg /blog

use_backend blog_back if url_blog

default_backend http_back

backend http_back

balance roundrobin

server web02-rob 10.0.5.110:80 check

server web03-rob 10.0.5.111:80 check


