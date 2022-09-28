# _**Wordpress Setup**_

## **_How To Install WordPress And Configure With Lamp Stack On Ubuntu machine_**

Use the below steps to install lamp(Linux, apache 2, PHP and MySQL) and WordPress on ubuntu 20.04:

* Step 1: Mount the disk
* Step 2: Setup mysql to /data directory
* Step 3: Install PHP
* Step 4: Install Apache 2 on ubuntu 20.04
* Step 5: Setup Apache keep the folder /data/apache2
* Step 6: Setup wordpress keep the folder /data/apache2/html/

## Step 1 – _Mount the disk_

> $ sudo lsblk

First setup is to attach the disk

For eg: /dev/sda to /data location. Create the filesystem in ext4 format.

> $ sudo mkfs.ext4 /dev/sda

To Mount the disk /dev/sda /data

> $ sudo mount /dev/sda /data

To change the directory

> $ sudo cd /data

Create a directory in /data in the format of /data/mysql

> $ sudo mkdir /mysql

## Step 2 - _Setup Mysql to /data directory_

To install it, update the package index on your server if you’ve not done so recently:

Then install the mysql-server package:

> $ sudo apt install mysql-server

Ensure that the server is running using the systemctl start command:

> $ sudo systemctl start mysql.service

To check the mysql.service systemctl status command:

> $ sudo systemctl status mysql.service

### Configuring MySQL

Warning: As of July 2022, an error will occur when you run the mysql_secure_installation script without some further configuration. The reason is that this script will attempt to set a password for the installation’s root MySQL account but, by default on Ubuntu installations, this account is not configured to connect using a password.

 ### <span style="font-family:Helvetica;color:dodgerblue;">Output</span>

 ```text
 ... Failed! Error: SET PASSWORD has no significance for user 'root'@'localhost' as the authentication method used doesn't store authentication data in the MySQL server. Please consider using ALTER USER instead if you want to change authentication parameters.
 New password:
 ```

 This will lead the script into a recursive loop which you can only get out of by closing your terminal window.

Because the **_mysql_secure_installation_** script performs a number of other actions that are useful for keeping your MySQL installation secure, it’s still recommended that you run it before you begin using MySQL to manage your data. To avoid entering this recursive loop, though, you’ll need to first adjust how your root MySQL user authenticates.

First, open up the MySQL prompt:

> $ sudo mysql

> mysql> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';

After making this change, exit the MySQL prompt:

> mysql> exit

Run the security script with sudo:

> $ sudo mysql_secure_installation

### <span style="font-family:Helvetica;color:dodgerblue;">Output</span>

```text
Securing the MySQL server deployment.

Connecting to MySQL using a blank password.

VALIDATE PASSWORD COMPONENT can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD component?

Press y|Y for Yes, any other key for No: Y

There are three levels of password validation policy:

LOW    Length >= 8
MEDIUM Length >= 8, numeric, mixed case, and special characters
STRONG Length >= 8, numeric, mixed case, special characters and dictionary                  file

Please enter 0 = LOW, 1 = MEDIUM and 2 = STRONG:

enter 2
```

Regardless of whether you choose to set up the Validate Password Plugin, the next prompt will be to set a password for the MySQL root user. Enter and then confirm a secure password of your choice:

### <span style="font-family:Helvetica;color:dodgerblue;">Output</span>

```text
Please set the password for root here.


New password:

Re-enter new password:
```

### <span style="font-family:Helvetica;color:dodgerblue;">Output</span>

```text
Estimated strength of the password: 100
Do you wish to continue with the password provided?(Press y|Y for Yes, any other key for No) : Y
```

Once the script completes, your MySQL installation will be secured.

> $ mysql -u root -p

You can now move on to creating a dedicated database user with the MySQL client.

### _Creating a Dedicated MySQL User and Granting Privileges_

Run the following command to create a user that authenticates with caching_sha2_password. Be sure to change name to your preferred username and password to a strong password of your choosing:

> mysql> CREATE USER 'Preetha'@'localhost' IDENTIFIED BY 'password';

### <span style="font-family:Helvetica;color:dodgerblue;">Note</span>: 

```text
There is a known issue with some versions of PHP that causes problems with caching_sha2_password. If you plan to use this database with a PHP application — phpMyAdmin, for example — you may want to create a user that will authenticate with the older, though still secure, mysql_native_password plugin instead:

mysql> CREATE USER 'Preetha'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```

Now, type the following command on ssh terminal to grant permission of user.

> mysql> GRANT ALL PRIVILEGES ON *.* TO 'Preetha'@'localhost' WITH GRANT OPTION;

Following this, it’s good practice to run the FLUSH PRIVILEGES command.

> mysql> FLUSH PRIVILEGES;

Now create a new database for wordpress website. So, type the following command on your ssh terminal to create database that named wordpress:

> mysql> CREATE DATABASE wordpress;

Then you can exit the MySQL client:

> mysql> exit

In the future, to log in as your new MySQL user, you’d use a command like the following:

> $ mysql -u **Preetha** -p

Finally, let’s test the MySQL installation.

### _Testing MySQL_

> $ sudo systemctl status mysql.service
T
### <span style="font-family:Helvetica;color:dodgerblue;">Output</span>

```text
● mysql.service - MySQL Community Server
     Loaded: loaded (/lib/systemd/system/mysql.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2022-04-11 16:04:39 UTC; 2h 36min ago
    Process: 2593 ExecStartPre=/usr/share/mysql/mysql-systemd-start pre (code=exited, status=0/SUCCESS)
   Main PID: 2601 (mysqld)
     Status: "Server is operational"
      Tasks: 38 (limit: 1119)
     Memory: 354.3M
        CPU: 19.944s
     CGroup: /system.slice/mysql.service
             └─2601 /usr/sbin/mysqld
```

Setup mysql and keep the data directory in /data/mysql

First stop MySQL using this command:

> $ sudo /etc/init.d/mysql stop

Copy the existing data directory (default located in /var/lib/mysql) using this command:

> $ sudo cp -R -p /var/lib/mysql /data/mysql

Edit the MySQL configuration file with this command:

> $ sudo vim /etc/mysql/my.cnf 

To paste it

```text
[mysqld]
datadir = /data/mysql
skip-log-bin
```

save and close the file.

perhaps to start mysql to show any error can change try to change files also but its not necessary:

> $ sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf

Look for the entry for datadir, and change the path (which should be /var/lib/mysql) to the /data/mysql directory.

In the terminal, enter the command:

> $ sudo vim /etc/apparmor.d/usr.sbin.mysqld

Look for allow data dir access with /var/lib/mysql. To added the lines with the /data/mysql.

```text
#/var/lib/mysql/ r,
#/var/lib/mysql/** rwk,
/data/mysql/ r,
/data/mysql/** rwk,
```

Save and close the file.

Reload the AppArmor profiles with the command:

> $ sudo /etc/init.d/apparmor reload

Restart MySQL with the command

$ sudo /etc/init.d/mysql start

Now login to MySQL.

$ sudo mysql

## **Step 3 - Install PHP**

Now, install PHP with it’s common extensions. So open your ssh terminal and type the following command:

>$ sudo apt update

> $ sudo apt-get install php libapache2-mod-php php-mysql php-curl php-gd php-json php-zip php-mbstring

## **Step 4 – Install Apache 2 on ubuntu 20.04**

$ sudo apt update_

### _Install Apache2_

> $ sudo apt install apache2

### _To Start apache2 service_

> $ sudo systemctl start apache2.service

### _To check the status of apache2 service_

> $ sudo systemctl status apache2.service

### _Edit dir.conf File_

After successfully installed PHP on ubuntu machine. Now, you need to configure dir.conf file by using the following sudo vim command:

> $ sudo vim /etc/apache2/mods-enabled/dir.conf

It will look like this:

```text
<IfModule mod_dir.c>
    DirectoryIndex index.html index.cgi index.pl index.php index.xhtml index.htm
</IfModule>
```

Move the PHP index file to the first position after the DirectoryIndex specification, like this:

```text
<IfModule mod_dir.c>
    DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
</IfModule>
```

### _Restart Apache Web Server_

After successfully installed PHP MySQL and configure these on ubuntu amazon ec2 instance.

Finally, You need to restart Apache 2 server by using the following command:

> $ sudo systemctl restart apache2.service

## **Step 5 - Setup Apache keep the folder /data/apache2**

### _Setup Apache to /data/apache2_

> $ sudo vim /etc/apache2/sites-available/000-default.conf

and change the following line to what you want:

DocumentRoot /data/apache2/

Also do a

sudo vim /etc/apache2/apache2.conf

and find this:

<Directory /var/www/>
Options Indexes FollowSymLinks
AllowOverride None
Require all granted
</Directory>

To added this content below:

<Directory /data/apache2/>
Options Indexes FollowSymLinks
AllowOverride None
Require all granted
</Directory>

After you saved your changes, just restart the Apache 2 web server and you'll be done

> $ sudo systemctl restart apache2

## Step 6 - **Setup wordpress keep the folder /data/apache2/html/**

### _Install WordPress And Configure_

Use the below command to download the latest version of [https://wordpress.org/download/](www.wordpress.com) on the EC2 instance:

> $ wget https://wordpress.org/latest.tar.gz

### _Extract wordpress setup tar file_

Type the below command on your ssh terminal to extract wordpress setup tar file:

> $ tar -xvf latest.tar.gz

### _Move the extracted file contents to /var/www/html Directory_

Use the below command to move all extracted file contents of wordpress to /var/www/html directory:

> $ sudo mv -f wordpress/* /data/apache2/html/

### _Enable Permission to Apache 2 User_

Type the following command on ssh terminal to enable permissions on the WordPress folder to the apache2 user:

> $ sudo chown -R www-data:www-data /data/apache2/html/

### _Create a symbolic link from /var/www/html to /data/apache2/html/wordpress_

> $ sudo ln -s /data/apache2/html/wordpress /var/www/html

### _Type Your machine Ip Address On Browser_

Now, you need to type ubuntu machine ip address on browser and looks like the following screen:

![images](.images/wordpress.png)
















































