
IP: 10.129.229.41

nmap:

![](<images/Pasted image 20261214124657.png>)



website:

keeper.htb only has a  redirect link to a tickets subdomain



![](<images/Pasted image 20261214153318.png>)

tickets.keeper.htb hold a Best Practice RT web with a log in, after doing guessing and testing

default credentials for the root user were not changed; and we can login with root:password

![](<images/Pasted image 20261214153453.png>)


![](<images/Pasted image 20261214153521.png>)

doing some enumeration we can see that there are two users, root and lnorgaard


examining lnorgaard we can find credentials for the user in the website

![](<images/Pasted image 20261214153622.png>)



creds:
lnorgaard:Welcome2023!


we test the credentials on ssh and we are able to log in as them over ssh and we are able to grab the user flag and start privesc

![](<images/Pasted image 20261214153817.png>)



### privesc

scanning the home directory we can see a zip file that I can download to my vm and examin further

![](<images/Pasted image 20261214153932.png>)

inside the file we can find 2 interesting files a KeePassDumpFull.dmp and passcodes.kdbx

![](<images/Pasted image 20261214154209.png>)

for the keepass we can use a tool called minidump to attempt to read the file 

```bash
minidump -i -v KeePassDumpFull.dmp
```

![](<images/Pasted image 20261214154515.png>)

we can also attempt to use kpcli to read see what the passcode.kdbx has to offer and we see that we need a master password.

![](<images/Pasted image 20261214155122.png>)

that master password is most certaintly living inside the keepass dump we just gotta extract it somehow

we can use the the following tool alongside a dotnet tool to dump the master password 


```bash
TERM=dumb dotnet run ../KeePassDumpFull.dmp
```

dotnet doest work well with a proper terminal so we use TERM=dumb to dumb it down and be able to run

the output is really long but the end is what matters to us

![](<images/Pasted image 20261214160709.png>)

the output we are looking for here is dgrød med fløde but its incomplete if we input that as the master password it will be marked as wrong, I found the full word by doing some googling and finding the full phrase which is: 'rødgrød med fløde' which is a danish dessert

and we also have to use a different tool, kpcli doesnt handle the danish letter well so if we input the correct master password it will be marked as wrong so we switch to keepassxc-cli


```bash
keepassxc-cli ls passcodes.kdbx
```


![](<images/Pasted image 20261214161134.png>)

we can use the following command to list the entries inside the folders that we initially saw

```bash
keepassxc-cli ls -R passcodes.kdbx
```

whats insdie each folder and pick from there:

![](<images/Pasted image 20261214162807.png>)


the most important here is the keeper.htb (Ticketing system)

we can use the following command to show what inside:

```bash
keepassxc-cli show -s passcodes.kdbx 'keeper.htb (Ticketing Server)'
```


![](<images/Pasted image 20261214162909.png>)

we can see that we get roots password and private and public key,

we can try to ssh as root with the password but it wont work, at least for me it didnt, but since we have his private key we can creat a file with it inside and use it to authenticate as root in the box

Note: the key inside the kdbx file is not a proper ssh key inside the file it shows thats a putty key what I had to was add the following into a root.ppk file:


![](<images/Pasted image 20261214163510.png>)

then using puttygen we use the putty key and convert into a OpenSSH valid key:


```bash
puttygen root.ppk -O private-openssh -o id_rsa
```

then we just change the permission of id_rsa to 600 and we can authenticate as root and grab the flag

![](<images/Pasted image 20261214163645.png>)