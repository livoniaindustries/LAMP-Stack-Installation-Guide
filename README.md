# LAMP Stack Installation Guide

LAMP is a set of server programs (Linux, Apache, MySQL, PHP) that are necessary for the operation of most web applications and dynamic sites.

Debian

Ubuntu

## Installing LAMP on Debian

### Initial System Update

```
apt-get update && apt-get upgrade -y
```

### Installing Apache

```
# Install Apache
apt install apache2

# Check status
systemctl status apache2
```

#### Apache Management Commands

```
# Launch Apache
systemctl start apache2.service

# Restart Apache
systemctl restart apache2.service

# Stop Apache
systemctl stop apache2.service
```

### Installing MySQL (MariaDB)

```
# Install MariaDB
apt-get install mariadb-server

# Check version
mysqladmin -u root -p version
```

#### MySQL User and Database Management

```
# Connect to MySQL
mysql

# Create a new user
CREATE USER 'username'@'localhost' IDENTIFIED BY 'password';

# Grant privileges to new user
GRANT ALL PRIVILEGES ON * . * TO 'username'@'localhost';

# Create a new database
CREATE DATABASE databasename;

# Apply changes
FLUSH PRIVILEGES;
```

### Installing PHP

```
# Install PHP and required modules
apt install php libapache2-mod-php php-mysql

# Restart Apache
systemctl restart apache2

# Check PHP version
php -i

# Check installed PHP modules
php -m
```

## Installing LAMP on Ubuntu

### Method 1: Using tasksel (Quick Installation)

```
# Install tasksel utility
sudo apt -y install tasksel

# Install LAMP stack
sudo tasksel install lamp-server
```

### Method 2: Manual Installation

#### Server Preparation

```
# Update package index
sudo apt update

# Install firewall utility
sudo apt install ufw

# Activate firewall
sudo ufw enable
```

#### Option A: Install Apache + PHP

```
# Install Apache and PHP
sudo apt install php libapache2-mod-php

# Check Apache status
sudo service apache2 status

# Start Apache if not running
sudo systemctl start apache2
```

#### Option B: Install NGINX + PHP

```
# Install NGINX and PHP-FPM
sudo apt install nginx php-fpm
```

Add the following configuration to enable PHP processing in NGINX:

```
server {
    # ... other code

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }
}
```

```
# Restart NGINX
sudo systemctl restart nginx
```

#### Installing MySQL

```
# Install MySQL server
sudo apt -y install mysql-server

# Check MySQL status
sudo systemctl status mysql

# Start MySQL if not running
sudo systemctl start mysql

# Run MySQL security setup
sudo mysql_secure_installation
```

## Additional Information

**Note:** The tasksel utility can also be used on Debian OS for quick LAMP installation.

**Firewall Warning:** When enabling UFW firewall, make sure to configure appropriate rules for web traffic:

```
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 22/tcp  # SSH
```

## Verification

### Test Apache/NGINX

Open your browser and navigate to `http://your-server-ip`. You should see the default welcome page.

### Test PHP

Create a test PHP file:

```
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php
```

Navigate to `http://your-server-ip/info.php` to see the PHP information page.

### Test MySQL

```
sudo mysql -e "SHOW DATABASES;"
```

## Troubleshooting

### Common Issues

*   **Port conflicts:** Apache and NGINX cannot both use port 80. Choose one or configure different ports.
*   **Permission denied:** Ensure web directories have correct permissions.
*   **PHP not processing:** Check that the PHP module is enabled in Apache or PHP-FPM is running for NGINX.
