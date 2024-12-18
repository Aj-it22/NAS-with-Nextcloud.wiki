🚀 Setting Up a NAS Server with Nextcloud on Raspberry Pi 3  
📋 Overview 
This guide will help you set up a Network-Attached Storage (NAS) server using a Raspberry Pi 3 and Nextcloud. Whether you want secure file storage, remote access, or a personal cloud solution, this step-by-step tutorial has got you covered.  
🧰 What You’ll Need  
1. Raspberry Pi 3 (or higher)  
2. A microSD card (16GB or more)  
3. External USB hard drive or SSD for storage  
4. Power supply for the Raspberry Pi 🔌  
5. Ethernet cable (recommended for better performance)  
6. Keyboard, monitor, and mouse for initial setup  
7. Stable internet connection 🌐  
🛠️ Step-by-Step Instructions  

Step 1: Prepare Your Raspberry Pi  
     1. Download Raspberry Pi OS Imager tool:  
            For Windows: [Raspberry_windows](https://downloads.raspberrypi.org/imager/imager_latest.exe)
            For Mac: https://downloads.raspberrypi.org/imager/imager_latest.dmg
            For Linux: https://downloads.raspberrypi.org/imager/imager_latest_amd64.deb

     2. Flash the OS to the microSD card:  
             a)	Flash Operating System using Raspberry Pi Imager onto the microSD card.
             b)	Customize settings for username and password
             c)	These credentials can be used for SSH.

     3. Insert the microSD card into the Pi and connect power, Ethernet, and peripherals.  

Step 2: Initial Configuration  
1. Log in to Raspberry Pi:  
   - Find the Pi’s IP address on your router’s admin page.  
   On your terminal connect to raspberry pi via SSH using credentials from imager
   ssh pi@<RaspberryPi-IP>
   
2. Update the OS:  
   sudo apt update && sudo apt upgrade -y 

3. Install Apache2 (Web Server)
Apache server needs to be installed for the Nextcloud files:
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl start apache2
Verify it works by opening your Raspberry Pi's IP address in a browser:
http://<Raspberry_Pi_IP>.
You should see the Apache default page.

4. Install PHP and Required Modules
Nextcloud requires PHP and several extensions:
sudo apt install php libapache2-mod-php php-gd php-json php-mysql php-curl php-mbstring php intl php-imagick php-xml php-zip php-bcmath php-gmp -y
Verify Installation
php -v

5.Install and Configure MariaDB (Database)
1.	Install MariaDB:
sudo apt install mariadb-server -y
sudo systemctl enable mariadb
sudo systemctl start mariadb


2.	Secure MariaDB installation:
sudo mysql_secure_installation

3.	Create Database and User:
sudo mysql -u root -p

4.	Inside MariaDB prompt run these commands: 
CREATE DATABASE nextcloud;
CREATE USER 'nextclouduser'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextclouduser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
5.	Download and Install Nextcloud:
cd /var/www
sudo wget https://download.nextcloud.com/server/releases/latest.zip
sudo apt install unzip -y
sudo unzip latest.zip
sudo rm latest.zip

6.	Set Permissions:
sudo chown -R www-data:www-data /var/www/nextcloud
sudo chmod -R 755 /var/www/nextcloud

7.	Configure Apache for Nextcloud:
sudo nano /etc/apache2/sites-available/nextcloud.conf

Add the following content:

Alias /nextcloud "/var/www/nextcloud/"

<Directory /var/www/nextcloud/>
  Require all granted
  AllowOverride All
  Options FollowSymLinks MultiViews

  <IfModule mod_dav.c>
    Dav off
  </IfModule>
</Directory>

8.	Enable the new site and Apache modules

sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
9.	Restart Apache

sudo systemctl restart apache2

10.	Nextcloud is Installed, you can access at http://your_ip/Nextcloud

Create an admin account.
Enter the database details:
Database user: nextclouduser
Password: The password you created earlier.
Database name: nextcloud	
Host: localhost

🎉 Final Thoughts  
With Nextcloud, you now have a fully functional NAS server that acts as your personal cloud. You can:  
- Sync and share files securely 🌐  
- Access your data remotely with HTTPS 🔒  
- Customize it with tons of apps 🎨  

If you face any issues, feel free to raise them in the Issues section or reach out to me!  

Happy Hosting! 🚀