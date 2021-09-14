# Welcome to the OpenCanary wiki!
Thanks for taking an interest in OpenCanary. We are excited to share this work with everyone and hope that you will be encouraged to contribute. 

## Getting File Share (Samba) Working
Please note that there are many different versions of Samba and many different versions of OS on which Samba runs (differently). So we'll go through setting it up on Ubuntu 20.04, but will add debugging steps that could be applied generally.

Samba and Opencanary work together by:
1. adding audit events to Samba file share accesses (on file open only)
2. logging these audit events to rsyslog
3. writing Samba specific audit event logs to a file
4. Opencanary monitoring that file and parsing the information

The above points are each points that we need to ensure are working when setting up our `smb` for Opencanary (and debugging it).

Lets start with Samba. 
1. edit your default `smb.conf` file (found in `/etc/samba/smb.conf` on Ubuntu)
```
[global]
   workgroup = WORKGROUP
   server string = blah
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



## FAQ

### How do I start Opencanary on startup?
We have had discussions about this in the issue thread over [here](https://github.com/thinkst/opencanary/issues/73). It may be useful to read through it as there are a few interesting solutions that folks suggested. 

I have included a default `opencanary.service` file in the OpenCanary repo. If you would like to go this route simply follow these steps (please ensure you have run `opencanaryd --start` once to get the config setup to how you want it):
1. copy the service file into `/etc/systemd/system/opencanary.service`.
2. edit `/etc/systemd/system/opencanary.service` and add the full path of your virtual environment; replacing the `<VIRTUAL_ENV_PATH>` in the service file.
3. reboot your system and check that `opencanaryd` is starting on start-up. You can check using `systemctl status opencanary`.

### I'm receiving alerts on port `631` from `127.0.0.1`
Port `631` is the default port for the CUPS (standards-based, open source printing system). We found that installing the CUPS service stopped the port 631 scans coming from `127.0.0.1`. 

### I'm receiving iptables errors on Debian 11+ 
We have seen that Debian 11+ has nftables by default and not iptables. Our OpenCanary implementation uses iptables for the `portscan` service. In order to fix this, we would recommend removing nftables and installing iptables.