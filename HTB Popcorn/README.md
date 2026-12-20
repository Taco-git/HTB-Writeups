# HTB Popcorn

IP: 10.129.154.137

```
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 5.1p1 Debian 6ubuntu2 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   1024 3e:c8:1b:15:21:15:50:ec:6e:63:bc:c5:6b:80:7b:38 (DSA)
|_  2048 aa:1f:79:21:b8:42:f4:8a:38:bd:b8:05:ef:1a:07:4d (RSA)
80/tcp open  http    syn-ack ttl 63 Apache httpd 2.2.12
|_http-title: Did not follow redirect to http://popcorn.htb/
|_http-server-header: Apache/2.2.12 (Ubuntu)
Service Info: Host: 127.0.0.1; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

## Website

![](<images/Pasted image 20261220155342.png>)

we can do some fuzzing to find some endpoints


![](<images/Pasted image 20261220155430.png>)

something very interesting is this upload torrent webpage, normally this would be gated by a login page but we can create an account to easily access it.


![](<images/Pasted image 20261220155523.png>)

looking at the url we can see that the page takes php

![](<images/Pasted image 20261220155701.png>)

we can try to upload a php cmd file and see if we can 

![](<images/Pasted image 20261220155859.png>)

it blocks us at first but we can capture the upload on burp and see what its doing


![](<images/Pasted image 20261220160128.png>)

its a fairly simple upload request, we can try and change the content-type see if thats santized that doesnt work but I think I know why

![](<images/Pasted image 20261220160608.png>)


we can try to rename our payload from cmd.php to cmd.png.php and then modify the content type and see if that works but it doesnt, after doing some testing the attack chain has a bit more steps than that, first we have to upload a .torrent file that we own, doesnt have to contain anything

![](<images/Pasted image 20261220161822.png>)


once thats uploaded we can to the steps we were trying to in the dialog box to edit the torrent

![](<images/Pasted image 20261220161923.png>)


same chain, upload a cmd.png.php, capture the request on burp and change the content type to image/png, refresh and you can get the link to the picture on to get command execution

![](<images/Pasted image 20261220162046.png>)


I personally changed the script from a cmd one to an actual shell because getting a bash script to work in the url line is a pain in the ass and we can land a shell as www-data


![](<images/Pasted image 20261220162422.png>)


## Privesc

our target:

![](<images/Pasted image 20261220162506.png>)


doing some poking around we can find credentials to the database

![](<images/Pasted image 20261220162941.png>)


```
torrent:SuperSecret!!
```

the database only has our credentials and the Admins which 

![](<images/Pasted image 20261220163539.png>)

which cant be cracked with hashcat or crackstation

doing some more digging we can actually read the user flag as www-data which is unusual 

![](<images/Pasted image 20261220164506.png>)


after doing some digging and testing I found that i was shooting myself in the foot for this privesc, the intended path for the privesc in this box is to exploit a outdated Linux PAM by tampering with the MOTD, a simple script we can use we can find it in exploit db, thats the one I ran
after doing some digging and testing I found that i was shooting myself in the foot for this privesc, the intended path for the privesc in this box is to exploit a outdated Linux PAM by tampering with the MOTD, a simple script we can use we can find it in exploit db, thats the one I ran

![](<images/Pasted image 20261220173243.png>)


as far as I understand it the problem I faced was that my interactive shell needs to have a umask of 0022, this is because the script creates a .ssh directory in the $HOME directory of www-data, then it takes over /etc/passwd and /etc/shadow and creates a toor user which has roots uid of 0, once the toor user is created it will prompt you to input the password of toor and boom you're root, box is done.

the problem is when the script creates the .ssh folder is creates it with 777 permissions, then because of the umask its sets the .ssh permissions to 755, (777-022= 755), normally the 0022 is given to a child process by default, (im not sure if this is only applicable for Apache spawned shells) but the script I used sets the umask to 0 so when I ran the script it created the .ssh folder as 777 instead of 755 and the script doesnt like that it will prompt you for www-data's password when it shouldn't and you might as well restart the whole box.

:)