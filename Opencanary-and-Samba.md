# Setting up Opencanary with Samba (File Share)
Please note that there are many different versions of Samba and many different versions of OS on which Samba runs (differently). So we'll go through setting it up on Ubuntu 20.04, but will add debugging steps that could be applied generally.

## Architecture Overview
Samba and Opencanary work together by:
1. adding audit events to Samba file share accesses (on file open only)
2. logging these audit events to rsyslog
3. writing Samba specific audit event logs to a file
4. Opencanary monitoring that file and parsing the information

The above points are each points that we need to ensure are working when setting up our `smb` for Opencanary (and debugging it).

## Get Samba ready
Lets get your Samba setup right first; check that it is working as expected, then move on.

For this example, ill use the following (please note you can change these as you feel fit):
- `/home/ubuntu/samba` -> folder that will be visible on the network.
- `NBDocs` -> Server string
- `SRV01` -> NetBios named used

Please customise these as you see fit. 
1. create directory: `mkdir /home/ubuntu/samba` and set correct permissions: `chown ubuntu:ubuntu /home/ubuntu/samba`.
2. create a file inside: `touch /home/ubuntu/samba/testing.txt` 
2. edit your default `smb.conf` file (found in `/etc/samba/smb.conf` on Ubuntu)
```
[global]
   workgroup = WORKGROUP
   server string = NBDocs
   netbios name = SRV01
   dns proxy = no
   log file = /var/log/samba/log.all
   log level = 0
   max log size = 100
   panic action = /usr/share/samba/panic-action %d
   #samba 4
   server role = standalone server
   #samba 3
   #security = user
   passdb backend = tdbsam
   obey pam restrictions = yes
   unix password sync = no
   map to guest = bad user
   usershare allow guests = yes
   load printers = no
   vfs object = full_audit
   full_audit:prefix = %U|%I|%i|%m|%S|%L|%R|%a|%T|%D
   full_audit:success = pread_recv pread_send
   full_audit:failure = none
   full_audit:facility = local7
   full_audit:priority = notice
[myshare]
   comment = All the stuff!
   path = /home/ubuntu/samba
   guest ok = yes
   read only = yes
   browseable = yes
```