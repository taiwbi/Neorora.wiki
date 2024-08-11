This guide covers not only working with my Neovim setup on a WordPress project but also installing WordPress and setting up a development environment on Fedora Linux.

## 1. Prerequisites

### Installing PHP

If you prefer a PHP version other than the one available in Fedora's official repositories or you want to use Xdebug, you can:

- **Fedora**: Install [REMI's repository](https://rpms.remirepo.net/).
  ```sh
  sudo dnf install https://rpms.remirepo.net/fedora/remi-release-40.rpm
  ```
- **Ubuntu**: Enable the `ondrej/php` PPA.
- **Arch Linux**: Install PHP from the AUR.

### Installing Required Packages

Install the PHP version of your choice. This command will install the latest PHP version available in REMI's repository
Install the necessary packages:

```bash
sudo dnf install php php-fpm php-mysqlnd php-pecl-xdebug3
```

> **Note**: `php-xdebug` is available only in the REMI repository.

## 2. Setting Up MariaDB

### Install MariaDB

First, install MariaDB if it's not already installed:

```bash
sudo dnf install mariadb-server
```

### Start and Enable MariaDB Service

Start the MariaDB service and enable it to start on boot:

```bash
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

### Secure the Installation

Run the security script to secure your MariaDB installation. This script will help you set the root password, remove anonymous users, disallow root login remotely, and remove test databases:

```bash
sudo mariadb-secure-installation
```

During this process, you will be prompted to:

1. **Set the root password**: Choose a strong password for the MariaDB root user.
2. **Remove anonymous users**: It's recommended to remove anonymous users.
3. **Disallow root login remotely**: For security, it's best to disallow remote root logins.
4. **Remove test databases**: You can safely remove the test databases.
5. **Reload privilege tables**: Confirm the changes by reloading the privilege tables.

### Create a New Database and User for WordPress

Log in to the MariaDB shell as the root user:

```bash
sudo mysql -u root -p
```

Create a new database for WordPress:

```sql
CREATE DATABASE wordpress;
```

Create a new user and grant it all privileges on the WordPress database:

```sql
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
```

Exit the MariaDB shell:

```sql
exit;
```

> **Note:** Replace `'password'` with a secure password of your choice.

> Ensure you don't enable Unix socket authentication for MariaDB, If you find that the MariaDB root user is configured to authenticate using the Unix socket instead of a password, you should disable this to allow password-based login.

## 3. Configuring Apache

### Create a Virtual Host

Create a new virtual host configuration in `/etc/httpd/conf.d`:

```xml
<VirtualHost *:80>
    ServerName mywebsite.lc
    DocumentRoot /var/www/mywebsite

    <Directory /var/www/mywebsite>
        AllowOverride All
        Require all granted
    </Directory>

    DirectoryIndex index.php

    <FilesMatch \.php$>
        SetHandler "proxy:unix:/run/php-fpm/www.sock|fcgi://localhost"
    </FilesMatch>
</VirtualHost>
```

> **Note**: Double check if php-fpm socket is actually in `/run/php-fpm/www.sock`

### Update the `/etc/hosts` File

Add the following line to your `/etc/hosts` file to point your fake domain to `127.0.0.1`:

```plaintext
127.0.0.1  mywebsite.lc
```

> **Note**: mywebsite.lc is the domain you chose for your website when creating the httpd virtual host

### Add User to `apache` Group

Add yourself to the `apache` group:

```bash
sudo usermod -aG apache <username>
```

> **Note**: You need to log out and log back in for this change to take effect. If you don't log out, you will face permission issues on next steps.

## 4. Configuring Directory Permissions

### Set Permissions for the Website Directory

For local development, set the following permissions:

```bash
sudo find /var/www/mywebsite -type d -exec chmod 775 {} \;
sudo find /var/www/mywebsite -type f -exec chmod 664 {} \;
```

> **Note**: `/var/www/mywebsite` is the root path you chose for your website when creating the httpd virtual host

### Ensure Future Files Inherit Permissions

Apply default permissions for new files and directories:

```bash
sudo setfacl -d -m u:apache:rwx,g:apache:rwx,o:r-x /var/www/mywebsite
sudo setfacl -m u:apache:rw-,g:apache:rw-,o:r-- /var/www/mywebsite
```

### Set SELinux Context for the Website Directory

Apply the SELinux context to allow Apache to serve the content:

```bash
sudo chcon -R -t httpd_sys_content_t /var/www/mywebsite
```

> This command sets the SELinux type for the WordPress directory to `httpd_sys_content_t`, allowing Apache to serve the content.

### Set SELinux Booleans

Adjust SELinux settings as needed:

```bash
sudo setsebool -P httpd_can_network_connect 1 # Necessary if you're using Xdebug
sudo setsebool -P httpd_can_network_connect_db 1 # Necessary for connecting to DB
```

## 5. Downloading and Installing WordPress

1. Download the latest version of WordPress from [wordpress.org](https://wordpress.org/download/).
2. Extract the WordPress files into `/var/www/mywebsite`.
3. Configure `wp-config.php` with your database details:

   ```php
   define( 'DB_NAME', 'wordpress' );
   define( 'DB_USER', 'wpuser' );
   define( 'DB_PASSWORD', 'password' );
   define( 'DB_HOST', 'localhost' );
   ```

## 6. Additional Knowledge

### SELinux Context: `httpd_sys_content_t`

- `httpd_sys_content_t` is an SELinux type label for files and directories that are meant to be served by the Apache HTTP Server (`httpd`). This label tells SELinux that the content is accessible to web clients.

### SELinux Boolean: `httpd_can_network_connect_db`

- This Boolean determines whether Apache can make network connections to databases. By default, SELinux prevents this for security reasons. Setting it to `1` allows Apache to connect to databases, which is essential for WordPress.

## 7. Tips and Tricks

- Ensure your proxy and VPN is disabled when trying to access your local website.

## 8. Troubleshooting

- Apache error logs are available at: `/var/log/httpd/error_log`.
- After adding yourself to the `apache` group, remember to log out and back in for the change to take effect.

---

If you’ve installed Neovim and my configuration correctly, you should have all the tools you need to develop your WordPress website effectively. Remember to open Neovim in the root directory of your WordPress installation, even if you’re working on a single plugin or theme. Failing to do so will prevent Neovim from recognizing WordPress-specific functions and objects, resulting in missing suggestions and inaccurate errors from PHPStan and Intelephense.

Enjoy coding! 😊