 # HTB Mentor
 IP:10.129.228.102

nmap:

```
PORT   STATE SERVICE REASON         VERSION
22/tcp open  ssh     syn-ack ttl 63 OpenSSH 8.9p1 Ubuntu 3 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey: 
|   256 c7:3b:fc:3c:f9:ce:ee:8b:48:18:d5:d1:af:8e:c2:bb (ECDSA)
|_  256 44:40:08:4c:0e:cb:d4:f1:8e:7e:ed:a8:5c:68:a4:f7 (ED25519)
80/tcp open  http    syn-ack ttl 63 Apache httpd 2.4.52
|_http-server-header: Apache/2.4.52 (Ubuntu)
|_http-title: Did not follow redirect to http://mentorquotes.htb/
Service Info: Host: mentorquotes.htb; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```



# Recon


looks like a fairly simple website not buttons that I can find initially

![](<images/Pasted image 20261217120834.png>)

comparing 404 page to 0xdf's [website](https://0xdf.gitlab.io/cheatsheets/404#)

![](<images/Pasted image 20261217120944.png>)


we can see that its running Flask as its web framework

![](<images/Pasted image 20261217121038.png>)


initial fuzzing comes back empty we can fuzz for subdomains

that comes back empty as well, we have to be missing something, we can go back to our nmap scan and re run it for UDP ports, maybe there might be something there for us.

and we got 1 more interesting port

```
PORT    STATE         SERVICE VERSION
68/udp  open|filtered dhcpc
161/udp open          snmp    SNMPv1 server; net-snmp SNMPv3 server (public)
| snmp-info: 
|   enterprise: net-snmp
|   engineIDFormat: unknown
|   engineIDData: a124f60a99b99c6200000000
|   snmpEngineBoots: 67
|_  snmpEngineTime: 43m49s
| snmp-sysdescr: Linux mentor 5.15.0-56-generic #62-Ubuntu SMP Tue Nov 22 19:54:14 UTC 2022 x86_64
|_  System uptime: 43m49.15s (262915 timeticks)
Service Info: Host: mentor
```

Reading this [article](https://hacktricks.wiki/en/network-services-pentesting/pentesting-snmp/index.html) from HackTricks we can try to understand better how we can take advantage of SNMP

from the reading we see that since its SNMPv1 we need to find the community string first before we can enumerate SNMP we can accomplish that using hydra

```bash
hydra -P ~/Desktop/seclists/Discovery/SNMP/common-snmp-community-strings.txt 10.129.228.102 snmp
```

the community string will be shown as the password on the output but Im not sure if its actually a password, in the blog it is refered to as the community string and it can be either public or private

![](<images/Pasted image 20261217130045.png>)

with the community string we can run snmpwalk now specifying the string, snmp version and ip and a dot a at the end

```bash
snmpwalk -c public -v1 10.129.228.102 .
```


we get a lot of information that I dont really quite understand yet so we keep reading

```
SNMPv2-MIB::sysDescr.0 = STRING: Linux mentor 5.15.0-56-generic #62-Ubuntu SMP Tue Nov 22 19:54:14 UTC 2022 x86_64
SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10
DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (406002) 1:07:40.02
SNMPv2-MIB::sysContact.0 = STRING: Me <admin@mentorquotes.htb>
SNMPv2-MIB::sysName.0 = STRING: mentor
SNMPv2-MIB::sysLocation.0 = STRING: Sitting on the Dock of the Bay
SNMPv2-MIB::sysServices.0 = INTEGER: 72
SNMPv2-MIB::sysORLastChange.0 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORID.1 = OID: SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance
SNMPv2-MIB::sysORID.2 = OID: SNMP-MPD-MIB::snmpMPDCompliance
SNMPv2-MIB::sysORID.3 = OID: SNMP-USER-BASED-SM-MIB::usmMIBCompliance
SNMPv2-MIB::sysORID.4 = OID: SNMPv2-MIB::snmpMIB
SNMPv2-MIB::sysORID.5 = OID: SNMP-VIEW-BASED-ACM-MIB::vacmBasicGroup
SNMPv2-MIB::sysORID.6 = OID: TCP-MIB::tcpMIB
SNMPv2-MIB::sysORID.7 = OID: UDP-MIB::udpMIB
SNMPv2-MIB::sysORID.8 = OID: IP-MIB::ip
SNMPv2-MIB::sysORID.9 = OID: SNMP-NOTIFICATION-MIB::snmpNotifyFullCompliance
SNMPv2-MIB::sysORID.10 = OID: NOTIFICATION-LOG-MIB::notificationLogMIB
SNMPv2-MIB::sysORDescr.1 = STRING: The SNMP Management Architecture MIB.
SNMPv2-MIB::sysORDescr.2 = STRING: The MIB for Message Processing and Dispatching.
SNMPv2-MIB::sysORDescr.3 = STRING: The management information definitions for the SNMP User-based Security Model.
SNMPv2-MIB::sysORDescr.4 = STRING: The MIB module for SNMPv2 entities
SNMPv2-MIB::sysORDescr.5 = STRING: View-based Access Control Model for SNMP.
SNMPv2-MIB::sysORDescr.6 = STRING: The MIB module for managing TCP implementations
SNMPv2-MIB::sysORDescr.7 = STRING: The MIB module for managing UDP implementations
SNMPv2-MIB::sysORDescr.8 = STRING: The MIB module for managing IP and ICMP implementations
SNMPv2-MIB::sysORDescr.9 = STRING: The MIB modules for managing SNMP Notification, plus filtering.
SNMPv2-MIB::sysORDescr.10 = STRING: The MIB module for logging SNMP Notifications.
SNMPv2-MIB::sysORUpTime.1 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.2 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.3 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.4 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.5 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.6 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.7 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.8 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.9 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.10 = Timeticks: (3) 0:00:00.03
HOST-RESOURCES-MIB::hrSystemUptime.0 = Timeticks: (407148) 1:07:51.48
HOST-RESOURCES-MIB::hrSystemDate.0 = STRING: 2026-12-17,18:6:12.0,+0:0
HOST-RESOURCES-MIB::hrSystemInitialLoadDevice.0 = INTEGER: 393216
HOST-RESOURCES-MIB::hrSystemInitialLoadParameters.0 = STRING: "BOOT_IMAGE=/vmlinuz-5.15.0-56-generic root=/dev/mapper/ubuntu--vg-ubuntu--lv ro net.ifnames=0 biosdevname=0
"
HOST-RESOURCES-MIB::hrSystemNumUsers.0 = Gauge32: 0
HOST-RESOURCES-MIB::hrSystemProcesses.0 = Gauge32: 230
HOST-RESOURCES-MIB::hrSystemMaxProcesses.0 = INTEGER: 0
End of MIB
```

looking back at my fuzzing and after doing some research I noticed that I can make my commands better and we actually find a subdomain, initially I missed it because it wasnt looking for that specific error code, 

```bash
ffuf -w /home/kali/Desktop/seclists/Discovery/Web-Content/raft-medium-directories.txt -u http://mentorquotes.htb -H 'Host: FUZZ.mentorquotes.htb' -fw 18 -mc all -fc 400
```

![](<images/Pasted image 20261217134919.png>)

the reason why our initial fuzz didnt find it was because of the status code 404 we can filter for those using mc all or match code all, why is it 404, its because when we fuzz for subdomains and we use our internal DNS aka /etc/hosts, that subdomain will come back as 404 because it cant find it in our /etc/hosts or it can also be because of the structure of the page im not entirely sure but from now on I will be adding mc all to my subdomain fuzzing

![](<images/Pasted image 20261217135450.png>)


we can take a further look on burpsuite and we see that the server: header is uvicorn which I believe is FastAPI

![](<images/Pasted image 20261217135614.png>)

we can do some research on FastAPI and what to look for when we come across it and we see that we should have access to a /docs endpoint

![](<images/Pasted image 20261217140002.png>)


looking at the docs we see that all the endpoints require authorization except for the sign up endpoint

we can try and use it to sign up our own account:

![](<images/Pasted image 20261217140958.png>)


now that we have a user created we can log in and see what happens
![](<images/Pasted image 20261217141320.png>)


looks like we get  jwt token we can try and crack it see if it contains its secrets but that doesnt give is much information

we can check if we can now access /users

![](<images/Pasted image 20261217141646.png>)

we can look at it in burp and see that the page is just completely ignoring our token and not even adding it to the request body

![](<images/Pasted image 20261217141811.png>)


we can add the header manually and it looks like now we need to be admin

![](<images/Pasted image 20261217141905.png>)

so now we gotta find a way to get admin or access to james


going back to the SNMP enumeration and doing some more reading, I found out that SNMP servers can have more than one community string, I dont remember if hacktricks specifically mentioned that but using hydra we are not able to find the other community strings we only found one and it was the public, so doing some research we can clone a tool from github called SNMP brute that we can use to bruteforce the community string

tool: https://github.com/SECFORCE/SNMP-Brute

```bash
python3 snmpbrute.py --target 10.129.228.102 --port 161 -f ~/Desktop/seclists/Discovery/SNMP/common-snmp-community-strings.txt
```

and we can see that we get another community string that we can use to enumerate

![](<images/Pasted image 20261217145157.png>)

we can run snmpwalk with that community string and the output is extremely long so I wont add it here

but doing some reading and using AI because I genuanly have no idea what Im looking at we are able to find the following:

![](<images/Pasted image 20261217150957.png>)

that is a login.py script running and if we look at the parameter line that looks like it might be a password, we can test that and see if its james password on the api web


![](<images/Pasted image 20261217151146.png>)

and now we have control over james with his creds

james:kj23sadkj123as0-d213

what we can do with that is now we can use his token to access the rest of the api, while I was doing some research I ran more fuzzing on the api endpoint and I was able to find a admin endpoint

with james token we can see whats inside the admin endpoint

![](<images/Pasted image 20261217151403.png>)

we can also enumate the users

| id  | name        |
| --- | ----------- |
| 1   | james       |
| 2   | service_acc |
| 3   | empty       |
| 4   | us          |
interestingly ID 3 is empty, you'd think it assigns IDs incrementally so if 3 is empty then why did we get 4? who knows but we got another user 'service_acc'


now that we know all the users we can go back to the admin and keep pocking at it, /check did nothing from me now but it might do something later. /backup in the other hand looks interesting

it takes a post request and we can give it a empty json body to see what it wants

![](<images/Pasted image 20261217153751.png>)

we see that it wants a body and a path, this could be our way in

we can try to give it an empty body and for path we can do /etc/passwd see if it inputs it back to us

![](<images/Pasted image 20261217153856.png>)

but no, its making a back up so thats backing /etc/passwd somewhere

we can test some command injection in the path

![](<images/Pasted image 20261217154311.png>)

we get no output back but we can try and ping ourselves to see if it is running the commands but we just dont get output back on the body, we can run tcpdump on the HTB interface then run the following command on the body

![](<images/Pasted image 20261217154501.png>)

and we can see that we in fact have command execution

![](<images/Pasted image 20261217154531.png>)

but running a bash revshell doesnt work, we know we have RCE but bash must not be installed that most likely means we are in a docker

we know python is installed from the snmp enumeration so we can get a python revhsell from revshells.com and see if we get a shell

and we get a very weird and wonky shell

![](<images/Pasted image 20261217161715.png>)

for some reason its adding characters to my line after every command I have no idea how to fix that


weirdly enough user flag is in here
![](<images/Pasted image 20261217162216.png>)


doing some enumerations looking for leaked credentials we can see there is a db.py

```python
mport os

from sqlalchemy import (Column, DateTime, Integer, String, Table, create_engine, MetaData)
from sqlalchemy.sql import func
from databases import Database

# Database url if none is passed the default one is used
DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@172.22.0.1/mentorquotes_db")

# SQLAlchemy for quotes
engine = create_engine(DATABASE_URL)
metadata = MetaData()
quotes = Table(
    "quotes",
    metadata,
    Column("id", Integer, primary_key=True),
    Column("title", String(50)),
    Column("description", String(50)),
    Column("created_date", DateTime, default=func.now(), nullable=False)
)

# SQLAlchemy for users
engine = create_engine(DATABASE_URL)
metadata = MetaData()
users = Table(
    "users",
    metadata,
    Column("id", Integer, primary_key=True),
    Column("email", String(50)),
    Column("username", String(50)),
    Column("password", String(128) ,nullable=False)
)


# Databases query builder
database = Database(DATABASE_URL)

```

from it we can see a different ip is running a postgress database with defaul creds of postgress:postgress, the complicated this is that we dont have any tools too access this remote db, what we can do to get around this is use chisel

![](<images/Pasted image 20261217165200.png>)

and now we can access it and see whats going on in here doing some poking around we can see the database for  the mentorquotes and we can list the users and the service acc password

![](<images/Pasted image 20261217165844.png>)

we can take that hash and crack it, we can use hashcat or like crackstation I did in crackstation

![](<images/Pasted image 20261217165929.png>)


and we can take control of the svc account

![](<images/Pasted image 20261217170042.png>) 

and we move to root now


## Privesc

![](<images/Pasted image 20261217170201.png>)

no sudo unfortunetly

but we do see that james is a user here as well we can try to see if the password we found for him is reused here

and its not 

![](<images/Pasted image 20261217170502.png>)



we can take a look at ss, there are some ports that might interest us

![](<images/Pasted image 20261217170716.png>)

we can also run linpeas to try and give us some clue of what we are looking for and linpeas points out the way forward for us

![](<images/Pasted image 20261217173856.png>)

in the linpeas out we can see the createUser with the password for

SuperSecurePassword123__

and by process of elimination we have one more user to compromise before root so this has to be his password and fact it is.


![](<images/Pasted image 20261217172928.png>)

we can go for root now and its very simple because james can run sh with sudo privilages

![](<images/Pasted image 20261217173134.png>)

just run sudo sh and we control root

![](<images/Pasted image 20261217173302.png>)

