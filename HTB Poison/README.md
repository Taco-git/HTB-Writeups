IP: 10.129.149.22

nmap:

![](<images/Pasted image 20261213153821.png>)


website:

![](<images/Pasted image 20261213154230.png>)

uname:

FreeBSD Poison 11.1-RELEASE FreeBSD 11.1-RELEASE #0 r321309: Fri Jul 21 02:08:28 UTC 2017 root@releng2.nyi.freebsd.org:/usr/obj/usr/src/sys/GENERIC amd64


![](<images/Pasted image 20261213154326.png>)


I need to find a way to access that pwdbackup.txt


its in the same directory as Browse.php

![](<images/Pasted image 20261213155315.png>)

the password is encoded using base64, 13 times as the text said, I initially though it would be ROT13 hence the 13 times and then be base64 but no if you decode it 13 times using base64 we can what might be user:password or just password

![](<images/Pasted image 20261213155741.png>)


and yes its user password for user charix and we get the user flag

![](<images/Pasted image 20261213160004.png>)


inside the charix gome directory we can find a secret.zip

we can use scp to download it on my vm and extract it using the same charix password

that will give us a secret file.

![](<images/Pasted image 20261213171534.png>)


doing some enumeration we can run:

```csh
ps -aux
```

to examine all the process running on the machine and we see that root is running a vnc process.

![](<images/Pasted image 20261213171702.png>)

we can try and use ss to view the ports but its not installed in freebsd so we use the following command

```bash
sockstat -46 -l
```

![](<images/Pasted image 20261213171824.png>)

in it we can see the vnc service running on the port 5901 and 5801

with that information we can go ahead and port forward those two ports using ssh to be able to access them from my linux machine

```bash
ssh -L 5801:127.0.0.1:5801 charix@10.129.149.22
```

```bash
ssh -L 5901:127.0.0.1:5901 charix@10.129.149.22
```


we can now try to examine the ports on firefox:


![](<images/Screenshot 2026-12-13 172029.png>)


opening both in a browser we see t RFP 003.008 which means its a vnc server running and after some digging I found a linux tool called vncviewer that we can leverage to access this vnc process



```bash
vncviewer 127.0.0.1:5901
```


using it normally we can see that it asks us for a password:

![](<images/Pasted image 20261213172733.png>)

and this is when we can use the secret file that we obtained from the secret.zip

we can run the following command:

```bash
vncviewer -passwd secret 127.0.0.1:5901
```

and that opens a vnc window which looks like terminal in the box running as root, where we grab the root flag and finish Poison

![](<images/Screenshot 2026-12-13 172044 2.png>)