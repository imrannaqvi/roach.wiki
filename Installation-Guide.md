Setup VM:
---------
01 - Download VM build of turnkeylinux from http://www.turnkeylinux.org/lampstack (turnkey-lamp-x.x-amd64-vmdk.zip) and unzip to a local directory.
02 - Download VMWare player from https://my.vmware.com/web/vmware/downloads and install.
03 - Open VMWare player and select option to open a virtual machine.
04 - Browse and select unzipped vmdk file of tunkeylinux.
05 - Double-click the newly created virtual machine to fire it up.
06 - On first start up it will ask few important things like
  - password for root account.
  - password for mysql root user.
  - turnkey backup and dynamic dns.
  - security updates 
07 - after everything is setup properly, it will show you a configuration console with different information. We only need the ip address of machine for ssh access.
08 - Open a command line in windows and try to ping the vm ip address, it SHOULD BE accessible to proceed further.
09 - Now if you want, you can close the annoying vmware window by executing "taskkill /IM vmplayer.exe /F" in windows command line.
10 - Now get putty and login to vm ssh.

Upgrade:
--------
01 - apt-get update, apt-get upgrade, apt-get dist-upgrade
	- If you get these errors
		Err http://security.debian.org wheezy/updates Release.gpg
			Could not resolve 'security.debian.org'
		Err http://ftp.debian.org wheezy Release.gpg
			Could not resolve 'ftp.debian.org'
		Err http://ftp.debian.org wheezy-updates Release.gpg
			Could not resolve 'ftp.debian.org'
	- got to this guid and resolve this issue 
		http://nadiar.info/2014/07/solve-could-not-resolve-security-debian-org-dns-hostname-problem/

Install VMWare Tools:
---------------------		

Share Folder b/w Host (Windows) and Guest (Debian Linux)
-------------------------------------------------------:
01 - Open VM Machine setting from VMWare, go to 'Options' tab and select 'Shared Folders'.
02 - Select to 'Always enabled' option from folder sharing options from right-side panel.
03 - Click on 'Add' button from folder list and follow wizard to add you project directory.
04 - You SHOLD BE able to access this shared directory from 



http://www.turnkeylinux.org/forum/support/20110625/vmware-workstation-vmhgfs-mount-shared-folders-host
http://www.wingfoss.com/content/how-to-install-vmware-tools-on-debian-ubuntu-centos