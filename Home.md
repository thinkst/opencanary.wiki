# Welcome to the OpenCanary wiki!
Thanks for taking an interest in OpenCanary. We are excited to share this work with everyone and hope that you will be encouraged to contribute. 

## FAQ

### I'm receiving iptables errors on Debian 11+ 
We have seen that Debian 11+ has nftables by default and not iptables. Our OpenCanary implementation uses iptables for the `portscan` service. In order to fix this, we would recommend removing nftables and installing iptables.