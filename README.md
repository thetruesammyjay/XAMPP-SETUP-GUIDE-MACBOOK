# 🛠️ XAMPP Setup Guide — MacBook Pro 2012 (macOS Tahoe)

---

## ⚠️ Important Compatibility Notice

macOS Tahoe is a very recent release. XAMPP for macOS is built on **Apache, MariaDB, PHP, and Perl**, and the latest versions may have varying support depending on your chipset. The **MacBook Pro 2012** uses an **Intel x86_64** processor, so you must download the **Intel (x86_64)** version of XAMPP — **not the Apple Silicon (ARM)** version.

---

## 📋 Prerequisites

Before installing XAMPP, ensure the following:

- macOS Tahoe is fully updated (Apple menu → System Settings → General → Software Update)
- You have **admin privileges** on your Mac
- At least **2 GB of free disk space**
- **Rosetta 2** is NOT needed — your 2012 MacBook Pro is Intel-based
- Xcode Command Line Tools installed (optional but recommended):
  ```bash
  xcode-select --install
  ```

---

## 📥 Step 1 — Download XAMPP

1. Open your browser and go to the official Apache Friends website:
   ```
   https://www.apachefriends.org/download.html
   ```

2. Under **XAMPP for macOS**, download the latest version available.
   - Choose the **Intel (x86_64)** installer (`.dmg` file)
   - Avoid ARM/Apple Silicon builds — they will not work on your 2012 MacBook

3. Wait for the `.dmg` file to finish downloading (typically named something like `xampp-osx-x.x.x-x-installer.dmg`).

---

## 💾 Step 2 — Install XAMPP

1. Open the downloaded `.dmg` file from your **Downloads** folder.

2. A window will appear with the **XAMPP installer**. Double-click it to begin.

3. macOS may show a security warning:
   - Go to **System Settings → Privacy & Security**
   - Scroll down and click **"Open Anyway"** next to the XAMPP installer warning
   - Confirm by clicking **Open**

4. Follow the installation wizard:
   - Click **Next** on the welcome screen
   - Leave the default install location: `/Applications/XAMPP`
   - Select components (recommended: keep all checked — Apache, MySQL/MariaDB, PHP, phpMyAdmin)
   - Click **Next → Next → Finish**

5. XAMPP will be installed to:
   ```
   /Applications/XAMPP/
   ```

---

## 🚀 Step 3 — Launch XAMPP Control Panel

1. Open **Finder → Applications → XAMPP**
2. Double-click **manager-osx** (the XAMPP Manager app)
3. The **XAMPP Manager** window will open — this is your control panel

Alternatively, launch it from Terminal:
```bash
sudo /Applications/XAMPP/xamppfiles/xampp start
```

---

## ▶️ Step 4 — Start Apache and MySQL

In the XAMPP Manager window:

1. Click the **"Manage Servers"** tab
2. Select **Apache Web Server** → Click **Start**
3. Select **MySQL Database** → Click **Start**
4. Both services should show a **green** status indicator

### Verify Apache is Running

Open your browser and navigate to:
```
http://localhost
```
You should see the **XAMPP Welcome/Dashboard page**. If you do, Apache is working correctly. 🎉

### Verify MySQL is Running

Navigate to:
```
http://localhost/phpmyadmin
```
You should see the **phpMyAdmin** database management interface.

---

## 📁 Step 5 — Find Your Web Root (htdocs)

All your web project files must be placed in the **htdocs** folder:

```
/Applications/XAMPP/xamppfiles/htdocs/
```

### Create a Test PHP File

1. Open Terminal and run:
   ```bash
   sudo nano /Applications/XAMPP/xamppfiles/htdocs/test.php
   ```

2. Type the following:
   ```php
   <?php
   phpinfo();
   ?>
   ```

3. Press `CTRL + O` to save, then `CTRL + X` to exit.

4. Open your browser and go to:
   ```
   http://localhost/test.php
   ```
   You should see a full **PHP Info** page. ✅

---

## 🔐 Step 6 — Secure phpMyAdmin (Recommended)

By default, phpMyAdmin has no root password. Set one immediately:

1. Go to `http://localhost/phpmyadmin`
2. Click on **User Accounts** tab
3. Click **Edit Privileges** next to the `root` user
4. Click **Change Password**, enter a strong password, and click **Go**

Or via Terminal:
```bash
/Applications/XAMPP/xamppfiles/bin/mysqladmin -u root password "YourNewPassword"
```

---

## 🔧 Step 7 — Common Configuration Files

| File | Location |
|------|----------|
| Apache config (httpd.conf) | `/Applications/XAMPP/xamppfiles/etc/httpd.conf` |
| PHP config (php.ini) | `/Applications/XAMPP/xamppfiles/etc/php.ini` |
| MySQL config (my.cnf) | `/Applications/XAMPP/xamppfiles/etc/my.cnf` |
| phpMyAdmin config | `/Applications/XAMPP/xamppfiles/phpmyadmin/config.inc.php` |

### Edit php.ini Example (increase upload size):
```bash
sudo nano /Applications/XAMPP/xamppfiles/etc/php.ini
```
Find and change:
```ini
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
```
Save and **restart Apache** for changes to take effect.

---

## 🌐 Step 8 — Set Up a Virtual Host (Optional)

To use a custom local domain like `http://myproject.local`:

1. Edit the Apache virtual hosts file:
   ```bash
   sudo nano /Applications/XAMPP/xamppfiles/etc/extra/httpd-vhosts.conf
   ```

2. Add the following at the bottom:
   ```apache
   <VirtualHost *:80>
       ServerName myproject.local
       DocumentRoot "/Applications/XAMPP/xamppfiles/htdocs/myproject"
       <Directory "/Applications/XAMPP/xamppfiles/htdocs/myproject">
           Options Indexes FollowSymLinks
           AllowOverride All
           Require all granted
       </Directory>
   </VirtualHost>
   ```

3. Edit your Mac's hosts file:
   ```bash
   sudo nano /etc/hosts
   ```
   Add this line:
   ```
   127.0.0.1   myproject.local
   ```

4. Restart Apache from the XAMPP Manager.

5. Visit `http://myproject.local` in your browser. ✅

---

## 🛑 Step 9 — Stop XAMPP Services

### Via XAMPP Manager:
- Click **Stop** next to Apache and MySQL

### Via Terminal:
```bash
sudo /Applications/XAMPP/xamppfiles/xampp stop
```

### Stop all services:
```bash
sudo /Applications/XAMPP/xamppfiles/xampp stopall
```

---

## 🔄 Auto-Start XAMPP on Login (Optional)

To have XAMPP start automatically when you log in:

1. Open XAMPP Manager
2. Go to the **"Welcome"** tab
3. Check the option **"Start XAMPP at Login"** if available

Or add a Login Item manually:
- **System Settings → General → Login Items**
- Click **+** and add the XAMPP Manager app

---

## 🐛 Troubleshooting

### Port 80 Already in Use (Apache won't start)
macOS sometimes runs its own web server. Disable it or change Apache's port:
```bash
sudo apachectl stop
```
Or change Apache to run on port 8080:
- Edit `/Applications/XAMPP/xamppfiles/etc/httpd.conf`
- Change `Listen 80` to `Listen 8080`
- Access via `http://localhost:8080`

### Port 3306 Already in Use (MySQL won't start)
Check what's using the port:
```bash
sudo lsof -i :3306
```
Kill the conflicting process or change MySQL's port in `my.cnf`.

### Permission Denied Errors
Always use `sudo` when editing XAMPP config files:
```bash
sudo nano /Applications/XAMPP/xamppfiles/etc/httpd.conf
```

### macOS Security Blocking XAMPP
- **System Settings → Privacy & Security → Full Disk Access**
- Add the XAMPP Manager app to the list

### Apache Crashes After macOS Update
- Reinstall XAMPP using the latest `.dmg` from apachefriends.org
- macOS updates can sometimes break the Apache binaries

---

## 🗑️ Uninstalling XAMPP

To completely remove XAMPP:

1. Stop all services first:
   ```bash
   sudo /Applications/XAMPP/xamppfiles/xampp stop
   ```

2. Run the uninstaller:
   ```bash
   sudo /Applications/XAMPP/uninstall
   ```

3. Or manually delete:
   ```bash
   sudo rm -rf /Applications/XAMPP
   ```

---

## 📚 Useful Commands Reference

| Command | Description |
|---------|-------------|
| `sudo /Applications/XAMPP/xamppfiles/xampp start` | Start all XAMPP services |
| `sudo /Applications/XAMPP/xamppfiles/xampp stop` | Stop all XAMPP services |
| `sudo /Applications/XAMPP/xamppfiles/xampp restart` | Restart all services |
| `sudo /Applications/XAMPP/xamppfiles/xampp status` | Check service status |
| `sudo /Applications/XAMPP/xamppfiles/xampp startapache` | Start Apache only |
| `sudo /Applications/XAMPP/xamppfiles/xampp stopmysql` | Stop MySQL only |

---

## 🔗 Helpful Links

- Official XAMPP Download: https://www.apachefriends.org/download.html
- XAMPP FAQ: https://www.apachefriends.org/faq_osx.html
- PHP Documentation: https://www.php.net/docs.php
- MariaDB Documentation: https://mariadb.com/kb/en/documentation/
- phpMyAdmin Docs: https://docs.phpmyadmin.net/

---

*Last updated: February 2026 | Tested for MacBook Pro 2012 (Intel x86_64) running macOS Tahoe*
