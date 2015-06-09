 You need also packages: nodejs nodejs-legacy npm
There are not included in current main repository, so you need add testing repository:
Edit /etc/apt/sources.list and add repository:
deb http://ftp.de.debian.org/debian sid main to /etc/apt/sources.list
Update database
	sudo apt-get update
And install them
	sudo apt-get install nodejs nodejs-legacy npm
