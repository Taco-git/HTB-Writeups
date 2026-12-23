# HTB Nineveh

IP: 10.129.157.197

nmap:

```
PORT    STATE SERVICE  REASON         VERSION
80/tcp  open  http     syn-ack ttl 63 Apache httpd 2.4.18 ((Ubuntu))
|_http-server-header: Apache/2.4.18 (Ubuntu)
|_http-title: Site doesn't have a title (text/html).
443/tcp open  ssl/http syn-ack ttl 63 Apache httpd 2.4.18 ((Ubuntu))
|_ssl-date: TLS randomness does not represent time
| tls-alpn: 
|_  http/1.1
| ssl-cert: Subject: commonName=nineveh.htb/organizationName=HackTheBox Ltd/stateOrProvinceName=Athens/countryName=GR
| Not valid before: 2017-07-01T15:03:30
|_Not valid after:  2018-07-01T15:03:30
|_http-title: Site doesn't have a title (text/html).
|_http-server-header: Apache/2.4.18 (Ubuntu)
```


# Website

port 80 has nothing for us just a default landing page

![](<images/Pasted image 20261223155658.png>)

port 443 also only has one single image might have something hidden in it... 

![](<images/Pasted image 20261223155749.png>)


doing a lot of fuzzing and enumeration we can find a lot of hidden stuff behind these two websites


# Port 80

doing initial fuzzing we can find a /department  directory

![](<images/Pasted image 20261223160409.png>)

all it does, it redirects us to a login.php
![](<images/Pasted image 20261223160441.png>)

not much we can do without a version number or credentials

inspecting the source we can find the following comment

```html
<!-- @admin! MySQL is been installed.. please fix the login page! ~amrois -->
```

telling us that the database its using is MySQL, we can keep doing fuzzing on the /department directory to see if we can find anything else

![](<images/Pasted image 20261223160645.png>)

files looks interesting but all it does it redirect us back to the login page so we need to find credentials to access it


# Port 443

doing some fuzzing on the HTTPS side of the website we can find the access to the database

![](<images/Pasted image 20261223160819.png>)

![](<images/Pasted image 20261223160853.png>)

we can see that the db login give us its version and what its running, phpliteadmin version 1.9 we can research this version and see if we can find any vulnerabilities for this web.

# Research

![](<images/Pasted image 20261223161008.png>)

we can run down the list see which cve works, looking a the data the box relieased we can rule out the first 2 vulnerabilities since those werent disclosed to NVD by the time the machine was created but none of those help us right now, after doing a lot of digging the indented path for this section is to use hydra to guess the admin password for the port 80 and the password for the db in port 443, now-a-days this is unrealistic and would most likely trigger a account lockout or generate an extreme amount of noise.

hydra quickly finds the admin credentials for HTTP website

![](<images/Pasted image 20261223163725.png>)

and we can use them to log in
![](<images/Pasted image 20261223163739.png>)

looking at the notes we can find a interesting note

![](<images/Pasted image 20261223163958.png>)

something very interesting as well is the URL

```url
http://nineveh.htb/department/manage.php?notes=files/ninevehNotes.txt
```

we can try to see if theres LFI in this page and we can read files like /etc/password

we can also force a error message by mistyping the name of the note file![](<images/Pasted image 20261223164325.png>)

this tell us something very important on how the website is reading files, looking at the second warning, its telling use that its using the function include(), this is important for use because using that function we can leverage it by using php wrappers,I'm not entirely sure why this works, I just know from doing this for a while that when I see include() in PHP, I should try PHP wrappers. After looking into it, the reason is that include() accepts stream URLs like php://filter as well as normal file paths, and here we seem to control the whole path.

we can try it and it actually doesnt work.

![](<images/Pasted image 20261223165817.png>)

so we gotta keep looking on how we can read files here, after doing some testing and reading the error messages, we can come to the conclusion that this is not the path and LFI at least for now its blocked off. 

going back to hydra we can see that it found the password for the db directory on the https side of the website

![](<images/Pasted image 20261223170559.png>)

![](<images/Pasted image 20261223170715.png>)

this is interesting because the exploit meant here is actually none of the ones we found on google, I found this exploit on searchsploit

![](<images/Pasted image 20261223170928.png>)

judging from it we might be able to create a db with a .php extension, insert our own php code and we might be able to execute it with the LFI on the other website

# Exploit

from the testing I was doing earlier on the LFI we can find that the php code is looking for a any file name ninevehNotes. with that in mind this is how we can craft our payload so the LFI will execute it.

step 1: first want to create a table on the already existing database in the db web

![](<images/Pasted image 20261223173530.png>)

im not sure if the table name has to be ninevehNotes for this to work but just to be safe we will name it ninevehnotes

we can add our payload either on the field or default value I think either or works, I will do it in the field

![](<images/Pasted image 20261223173703.png>)

now we have to rename the database and again is has to be ninevehNotes for the LFI to read it

![](<images/Pasted image 20261223173818.png>)

 then we just execute it with the LFI and we get command execution

![](<images/Pasted image 20261223174033.png>)

and we can pass a reverse shell where I had id in the url to get a shell as www-data

![](<images/Pasted image 20261223175136.png>)


# Privesc

after enumerating for hours and crying a little bit, the later movement to the user is quite complicated for me, and uses a tool I've never used before so this is information I've gathered it from other writeups I've read to be able to access a ssh connection as the user.

doing enumeration on the box we can find a png file in /var/www/ssl/secure_notes

![](<images/Pasted image 20261223180220.png>)

and this is actually very clever and didnt even cross my mind when doing enumeration. running strings on the image we can actually extract a private and a public ssh key

![](<images/Pasted image 20261223180357.png>)

now how does that help us ssh is not even open on the box. and this is where my knowledge is cut off so Im going based on what im reading. going back to the box after copying and giving the right permissions to the ssh key we can find  a mail directory /var and inside it is a email to our user

![](<images/Pasted image 20261223180735.png>)

so at the time of writing this I have done much research on knock but we can find a config file for this tool in the box that shows us how we can access ssh 

![](<images/Pasted image 20261223180848.png>)

from reading the config and the email alone, Im guessing this is like some sort of passcode to access port 22 without using knock and the sequence written in the config we would not be able to even see the port opened in our nmap, so all we have to do is knock literally

```bash
knock 10.129.157.209 571 290 911 && ssh -i amrois amrois@10.129.157.209
```

![](<images/Pasted image 20261223181118.png>)

and we get access to amrois and can go for root. At this point from all the enumeration I did trying to find the path to amrois, I found the path to root but didnt want to take because im stubborn and like pain apparently...


for root its fairly simple, there is a cronjob running every 10 minutes using our user

![](<images/Pasted image 20261223181443.png>)

reading it shows use the /report directory which we can find in the / directory its not hard to find


![](<images/Pasted image 20261223181632.png>)

looking at the reports directory 

![](<images/Pasted image 20261223182252.png>)

now from the time stamps we can see that something is creating a report every minute, but its creating it as us, but we can use a tool like pspy64 to snipe this process and see who is actually running it

![](<images/Pasted image 20261223182623.png>)

and we catch it almost imidiatly, root runs chkrootkit then (im guessing) chkrootkit then creates a report as the user. now that we know that we can look for any privesc paths using chkrootkit

![](<images/Pasted image 20261223183007.png>)

we can grab the second entry and read how we can leverage chkrootkit to get root

and if Im reading it correctly the path is super simple, just create a update file in temp and have chkrootkit execute it for us. and we can get a shell as root.

![](<images/Pasted image 20261223183915.png>)

