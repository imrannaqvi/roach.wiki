## Setup VM:
1. Download Ubuntu Server from http://www.ubuntu.com/download/alternative-downloads.  
   - I am using ubuntu-12.04.5-server-amd64.iso for purpose of this guide.
2. Download VMWare player from https://my.vmware.com/web/vmware/downloads and install.
   - Use VMware Player v 7 to avoid any problems with WMware Tools.
3. Open VMWare player and select option to "Create a new Virtual Machine".
4. Browse and select ubuntu iso, click next to start the installation process.

## Update apt sources.list:
`cd /etc/apt  `  
`sudo cp sources.list sources.list.old  `  
`sudo cp sources.list sources.list.tmp  `  
`sed 's/ubuntuarchive.hnsdc.com/us.archive.ubuntu.com/' sources.list.tmp | sudo tee sources.list  `  
`sudo rm sources.list.tmp  `  
`sudo rm /var/lib/apt/lists/partial/*`  
`sudo rmdir /var/lib/apt/lists/partial/`  
`sudo rm /var/lib/apt/lists/*`  

#### sources:  
http://askubuntu.com/questions/208037/some-index-files-failed-to-download-while-updating  
http://askubuntu.com/questions/41605/trouble-downloading-packages-list-due-to-a-hash-sum-mismatch-error  

## Update and Upgrade apt:
`sudo apt-get -y update`  
`sudo apt-get -y upgrade`  

### Enable SSH:
Optional to access vm using putty.  
`sudo apt-get install -y openssh-server`

#### sources:
https://www.liberiangeek.net/2012/03/enable-ssh-secure-shell-in-ubuntu-12-04-precise-pangolin/


## Install VMWare Tools:  
Optional to share source code directories from windows.  
1. Click on VMware > Player > Manage > Reinstall VMware Tools and wait until you get success message on bottom of screen.  
2. Now Execute all the following commands one by one.  
`sudo apt-get -y install linux-headers-server build-essential`  
`sudo mkdir -p /media/cdrom`  
`sudo mount /dev/cdrom /media/cdrom`  
`cd /media/cdrom`  
`sudo cp VM*.tar.gz /tmp`  
`sudo umount /media/cdrom`  
`cd /tmp`  
`sudo tar xzvf VM*.tar.gz`  
`cd vmware-tools-distrib`  
`sudo mkdir -p /usr/lib64`  
`sudo ./vmware-install.pl -d`  
`sudo reboot`  
3. After reboot check if process was successful. If this command is not returning anything then previous steps were not successful.  
`sudo lsmod | grep vmhgfs`  

#### sources:  
http://community.spiceworks.com/how_to/show/39871-how-to-install-vmware-tools-v5-on-ubuntu-12-04-lts-server-and-12-10-server


### Install LAMP Stack:  
1. Install Apache  
`sudo apt-get -y install apache2`  
2. Install PHP  
`sudo apt-get -y install php5 libapache2-mod-php5`  
3. Install MySQL 5.6.x  
`sudo apt-get -y install software-properties-common`  
`sudo apt-get install python-software-properties`  
`sudo add-apt-repository -y ppa:ondrej/mysql-5.6`  
`sudo apt-get update`  
`sudo apt-get -y install mysql-server`  
`sudo apt-get install libapache2-mod-auth-mysql php5-mysql`  
4. If everything went well, this code should return mysql version, ensuring that php and mysql was installed fine.
`php -r 'echo "\n\n".mysql_get_server_info()."\n\n\n";'`  

#### Note:  
roach requires mysql-server >= 5.6.x 

#### sources:  
http://askubuntu.com/questions/34/whats-the-easiest-way-to-set-up-a-lamp-stack  
http://askubuntu.com/questions/422612/installing-mysql-5-6-using-ppa  
http://askubuntu.com/questions/38021/how-to-add-a-ppa-on-a-server  