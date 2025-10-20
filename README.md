# WHY 

I recently switched to omarhcy, where network manager is not being used, so can't use the normal protonvpn client which forced me to use the openvpn files directly, but the problem is, there is no kill switch: 

to fix that i created this script, this scripts modifies ufw rules when vpn is active to create a deny traffic except through tun0 when vpn is active, 


**Your VPN IS STARTED DIRECTLY FROM HERE**

Write the name of the server to start the openvpn connection, for eg:-

```bash
vpn up <"the config name in /etc/openvpn/client/">

```
```bash 
# turns off all the vpn connections it finds active
vpn down 
```
```bash 
# Gives the status on current vpn status 
vpn status 

```



