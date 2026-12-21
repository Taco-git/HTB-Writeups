# HTB Bashed

IP: 10.129.155.111

nmap:

```
PORT   STATE SERVICE REASON         VERSION
80/tcp open  http    syn-ack ttl 63 Apache httpd 2.4.18 ((Ubuntu))
|_http-server-header: Apache/2.4.18 (Ubuntu)
|_http-title: Arrexel's Development Site
```

# Website

![](<images/Pasted image 20261221121519.png>)

doing some fuzzing we can discover some interesting directories

![](<images/Pasted image 20261221122054.png>)


mainly /uploads and /dev, /uploads looks empty from our perspective but we can access /dev and we find 2 different files

![](<images/Pasted image 20261221122148.png>)

opening either of them gets an interactive shell on the box as www-data

![](<images/Pasted image 20261221122312.png>)


once we get a shell on the box we can do some privesc and check if www-data can run sudo

![](<images/Pasted image 20261221123248.png>)

we can see that he can run any command as the scriptmanager user and we can just simply run bash as scriptmanager and we can control him

![](<images/Pasted image 20261221123403.png>)

doing some more enumeration we can see that scriptmanager gives us access to the script directory, in it we can find a test.py script which all it simply does is create a test.txt file and add a string of characters inside

![](<images/Pasted image 20261221132115.png>)

the screenshot is post exploit thats why you see shell.py, now as we can see test.txt is owned by root which means either root is running test.py itself and creating the text file or root is running anything inside the scripts folder on a timer, now I was not able to find a the cronjob or system timer that does this job so I had to test it out, I copied test.py into test2.py, and emptied test.py, if the text file was still created it means root is just running any script inside the folder, which was the case. 

With that in mind we can create our own python script and upload it to the box

![](<images/Pasted image 20261221132551.png>)

weirdly enough, python one-liners do not work here, either the ';' completely breaks the job or there's some sort of blacklist for that specific character.

once we inject the script its just a waiting game for root to run it and we get root and the flag

![](<images/Pasted image 20261221132840.png>)