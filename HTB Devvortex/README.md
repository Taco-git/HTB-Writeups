# HTB Devvortex


![](<images/Screenshot 2026-12-17 194115.png>)

IP: 10.129.152.110

nmap:

```
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 8.2p1 Ubuntu 4ubuntu0.9 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   3072 48:ad:d5:b8:3a:9f:bc:be:f7:e8:20:1e:f6:bf:de:ae (RSA)
|   256 b7:89:6c:0b:20:ed:49:b2:c1:86:7c:29:92:74:1c:1f (ECDSA)
|_  256 18:cd:9d:08:a6:21:a8:b8:b6:f7:9f:8d:40:51:54:fb (ED25519)
80/tcp open  http    syn-ack ttl 63 nginx 1.18.0 (Ubuntu)
|_http-server-header: nginx/1.18.0 (Ubuntu)
|_http-title: Did not follow redirect to http://devvortex.htb/
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

# Web

![](<images/Pasted image 20261217180520.png>)


first web looks pretty harmless, basic fuzzing directory comes back normal we might have to tweak it and also fuzz for subdomains

![](<images/Pasted image 20261217180806.png>)

![](<images/Pasted image 20261217181027.png>)

we can see that we do have another subdomain so we can add it to /etc/hosts and look at it

![](<images/Pasted image 20261217181154.png>)

doing some fuzzing on this subdomain we can find a Joomla admin login 
![](<images/Pasted image 20261217181720.png>)

we can use a pretty cool tool created by OWASP that I stumbled upon to scan joomla instances called joomscan, its doesnt give us much useful information but we able to get the joomla version and we can go from there 

```
   ____  _____  _____  __  __  ___   ___    __    _  _ 
   (_  _)(  _  )(  _  )(  \/  )/ __) / __)  /__\  ( \( )
  .-_)(   )(_)(  )(_)(  )    ( \__ \( (__  /(__)\  )  ( 
  \____) (_____)(_____)(_/\/\_)(___/ \___)(__)(__)(_)\_)
                        (1337.today)
   
    --=[OWASP JoomScan
    +---++---==[Version : 0.0.7
    +---++---==[Update Date : [2018/09/23]
    +---++---==[Authors : Mohammad Reza Espargham , Ali Razmjoo
    --=[Code name : Self Challenge
    @OWASP_JoomScan , @rezesp , @Ali_Razmjo0 , @OWASP

Processing http://dev.devvortex.htb/ ...



[+] FireWall Detector
[++] Firewall not detected

[+] Detecting Joomla Version
[++] Joomla 4.2.6

[+] Core Joomla Vulnerability
[++] Target Joomla core is not vulnerable

[+] Checking apache info/status files
[++] Readable info/status files are not found

[+] admin finder
[++] Admin page : http://dev.devvortex.htb/administrator/

[+] Checking robots.txt existing
[++] robots.txt is found
path : http://dev.devvortex.htb/robots.txt 

Interesting path found from robots.txt
http://dev.devvortex.htb/joomla/administrator/
http://dev.devvortex.htb/administrator/
http://dev.devvortex.htb/api/
http://dev.devvortex.htb/bin/
http://dev.devvortex.htb/cache/
http://dev.devvortex.htb/cli/
http://dev.devvortex.htb/components/
http://dev.devvortex.htb/includes/
http://dev.devvortex.htb/installation/
http://dev.devvortex.htb/language/
http://dev.devvortex.htb/layouts/
http://dev.devvortex.htb/libraries/ 
http://dev.devvortex.htb/logs/         
http://dev.devvortex.htb/modules/
http://dev.devvortex.htb/plugins/
http://dev.devvortex.htb/tmp/                                                 
[+] Finding common backup files name                                                                                                                                                                              
[++] Backup files are not found                                                                                                                                               
[+] Finding common log files name                                                                                                                                                                                 
[++] error log is not found                                                                                                                                                          
[+] Checking sensitive config.php.x file                                                   
[++] Readable config files are not found                                                                       
Your Report : reports/dev.devvortex.htb/      
```


and we can see that we have a interesting CVE that we can take a look at: CVE-2023-23752

we can see that exploit-db has a script that we can read, from reading the exploit we can see that its just a series of webrequests to a api endpoint so we can do that manually instead of using the script to see what we can find

the api endpoint is the following:

```
/api/index.php/v1/config/application?public=true
```

and it looks like we get a lot of information

![](<images/Pasted image 20261217185416.png>)

we can hit the pretty print on chromium and while combing through the response we can actually find credentials

![](<images/Pasted image 20261217185508.png>)

```
lewis:P4ntherg0t1n5r3c0n##
```



we test them on the admin login panel and we log in

![](<images/Pasted image 20261217185603.png>)


from here the foothold is pretty interesting poking around the admin panel looking for ways in we can see that there is a template section that allows us to create different templates for the website, thats where we get command execution we can create our own template thats a php file and inside just put a php revshell, to show the command execution I initally did a php request cmd script and then moved to a reverse shell

![](<images/Pasted image 20261217191116.png>)

we can see in the system tabs the templates Im not sure if we can achieve command execution on any of them I did on the administrator template

![](<images/Pasted image 20261217191228.png>)

i created a folder and inside of it put the shell but we should be able to just create a file and go from there 
![](<images/Pasted image 20261217191313.png>)

it says you can upload a file but I wasnt able to, either way once the file is created we can edited in the previous screen and input what ever php scripts we want

![](<images/Pasted image 20261217191419.png>)

thats is the cmd request I created initially once the script is done we can go to the path it gives at the top of the editor and it will trigger the script

![](<images/Pasted image 20261217191522.png>)

getting a shell from here can be complicated because we have to url encoded our bash script and it can get messy so we can try to get a shell from the php script to get a shell

![](<images/Pasted image 20261217191746.png>)


# Privesc

we can ls home so we can see our next target and in this case we have logan


![](<images/Pasted image 20261217191907.png>)

doing some testing we can see that lewis actually has access to the mysql database 

![](<images/Pasted image 20261217193251.png>)


doing some basic enumeration on the database we can find logans hash that can go ahead and crack

![](<images/Pasted image 20261217193422.png>)

![](<images/Pasted image 20261217193702.png>)

and we get his password

logan:tequieromucho

![](<images/Pasted image 20261217193758.png>)

and we can log in as him

we can run sudo -l and see if we get a quick win for root

![](<images/Pasted image 20261217193859.png>)

we can read GTFObins and see what we can do with this binary to get root

![](<images/Screenshot 2026-12-17 194115.png>)

all we gotta do the following steps

step 1:

```bash
sudo /usr/bin/apport-cli -f
```


-f will prompt us a couple of questions we have to follow the options GTFOBins gives use

step 2:


![](<images/Pasted image 20261217194818.png>)

step 3:

![](<images/Pasted image 20261217194845.png>)

after the second option apport-cli will load for a minute and then  we select option v

step 4:


![](<images/Pasted image 20261217194922.png>)


option V will open a report 

![](<images/Pasted image 20261217195041.png>)

at the bottom of the report where our cursor is all we have to do is run /bin/bash or /bin/sh with the ! at the beginning and then it will drop us on a shell as root

![](<images/Pasted image 20261217195143.png>)
