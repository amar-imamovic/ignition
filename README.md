# Hack The Box - Starting Point - Ignition


## Which service version is found to be running on port 80?

nginx 1.14.2

## What is the 3-digit HTTP status code returned when you visit http://{machine IP}/?

302

## What is the virtual host name the webpage expects to be accessed by?

ignition.htb

## What is the full path to the file on a Linux computer that holds a local list of domain name to IP address pairs?

/etc/hosts

## Use a tool to brute force directories on the webserver. What is the full URL to the Magento login page?

- Command: gobuster dir -url http://ignition.htb -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -o gobuster-dir-scan.txt 2>/dev/null

http://ignition.htb/admin

## Look up the password requirements for Magento and also try searching for the most common passwords of 2023. Which password provides access to the admin account?

qwerty123

## Root Flag

797d6c988d9dc5865e010b9410f247e0
