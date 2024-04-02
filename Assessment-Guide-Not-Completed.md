This file contains the all of the information needed to complete the SEC-350 assessment.

| Hostname (oldname)     | IPs                                                                                                             | Network Adapters                                                                                                |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| traveler-james (rw01) | 10.0.17.25/24                                                                                                   | WAN |
| edge01-james (fw1)    | ![image](https://user-images.githubusercontent.com/71083461/222025222-9aacebef-09ed-4b33-8793-8f5a9afb4a9f.png) | Network Adapter 1 WAN Network  Adapter 2 DMZ  Network Adapter 3 LAN |
| nginx-james (web01)   | 172.16.50.3/29                                                                                                  | DMZ |
| dhcp-james (new)      | 172.16.150.15                                                                                                   | On LAN                                                                                                          |

### *Firewall setup*

Initial setup

```
configure
set interfaces ethernet eth2 address '172.16.150.2/24'
set service ssh listen-address '172.16.150.10'
commit
```

Then ssh into it with `ssh vyos@172.16.150.2`, then run the commands within "fw01-edg01--config.txt (should be on mgmt01's desktop labeled "fw01-edg01--config.txt"). After checking that can ping google, run `save`.

## *nginx-james manual setup instructions*

assumption is interface is ens160-change if not the case

### Open DMZ firewall

In the firewall (edge01)

```
configure
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
commit
```

Close it (do later, here to help remember :) )

```
configure
delete firewall name DMZ-to-WAN rule 999
commit
```

### Set temp IPs

```bash
# For nginx
sudo ip a add 172.16.50.3/29 dev ens160 # Interface name may need to be changed!
sudo ip route add default via 172.16.50.2
sudo ip link set dev ens160 up
ip route show
# WONT BE ABLE TO PING GOOGLE, TRY PINGING GATEWAY AND SEE IF SSH WORKS
```

### Netplan setup

Inside `/etc/neplan/00-installer-config.yaml`

```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 172.16.50.3/29
      nameservers:
        addresses:
        - 172.16.50.2
      routes:
        - to: default
          via: 172.16.50.2
  version: 2
```

Then issue a `sudo reboot now`

### Set hostnames

```bash
# For DHCP
sudo hostnamectl set-hostname nginx-james
```

### Create user

```bash
sudo adduser james
sudo usermod -aG sudo james
sudo passwd james
```

### Install nginx and set a banner

```bash
sudo apt update
sudo apt install nginx

```

### Install and setup Wazuh



### CLOSE THE FIREWALL

```
configure
delete firewall name DMZ-to-WAN rule 999
commit
```

Double check that nginx can't ping google, also check webpage is working!


## *dhcp-james manual setup instructions*

assumption is interface is ens160-change if not the case

### Set temp IPs

```bash
# For DHCP (FIND THIS IP ADDRESS)
sudo ip a add 172.16.150.15/24 dev ens160 # Interface name may need to be changed!
sudo ip route add default via 172.16.150.2
sudo ip link set dev ens160 up
ip route show
```

### Netplan setup

Inside `/etc/neplan/00-installer-config.yaml`

```
# This is the network config written by 'subiquity'
network:
  ethernets:
    ens160:
      addresses:
        - 172.16.150.15/24
      nameservers:
        addresses:
        - 172.16.150.2
      routes:
        - to: default
          via: 172.16.150.2
  version: 2
```

Then issue a `sudo reboot now`

### Set hostnames

```bash
# For DHCP
sudo hostnamectl set-hostname dhcp-james
```

### Create user

```bash
sudo adduser jameszhang
sudo usermod -aG sudo jameszhang
sudo passwd jameszhang
```
### VYOS Config Edge01
```
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'Wazuh agent communications with Wazuh server'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'
set firewall name DMZ-to-LAN rule 10 protocol 'tcp'
set firewall name DMZ-to-WAN default-action 'drop'
set firewall name DMZ-to-WAN enable-default-log
set firewall name DMZ-to-WAN rule 1 action 'accept'
set firewall name DMZ-to-WAN rule 1 state established 'enable'
set firewall name LAN-to-DMZ default-action 'drop'
set firewall name LAN-to-DMZ enable-default-log
set firewall name LAN-to-DMZ rule 1 action 'accept'
set firewall name LAN-to-DMZ rule 1 state established 'enable'
set firewall name LAN-to-DMZ rule 10 action 'accept'
set firewall name LAN-to-DMZ rule 10 description 'Allow HTTP from LAN to web01'
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name LAN-to-DMZ rule 10 destination port '80'
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 action 'accept'
set firewall name LAN-to-DMZ rule 20 description 'Allow SSH from mgmt01 to DMZ'
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall name LAN-to-DMZ rule 20 destination port '22'
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'
set firewall name LAN-to-WAN default-action 'drop'
set firewall name LAN-to-WAN enable-default-log
set firewall name LAN-to-WAN rule 1 action 'accept'
set firewall name WAN-to-DMZ default-action 'drop'
set firewall name WAN-to-DMZ enable-default-log
set firewall name WAN-to-DMZ rule 1 action 'accept'
set firewall name WAN-to-DMZ rule 1 state established 'enable'
set firewall name WAN-to-DMZ rule 10 action 'accept'
set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall name WAN-to-DMZ rule 10 destination port '80'
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
set firewall name WAN-to-DMZ rule 20 action 'accept'
set firewall name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to DMZ'
set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall name WAN-to-DMZ rule 20 destination port '22'
set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
set firewall name WAN-to-LAN default-action 'drop'
set firewall name WAN-to-LAN enable-default-log
set firewall name WAN-to-LAN rule 1 action 'accept'
set firewall name WAN-to-LAN rule 1 state established 'enable'
set interfaces ethernet eth0 address '10.0.17.125/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'OLIVER-DMZ'
set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 description 'OLIVER-LAN'
set nat destination rule 10 description 'HTTP->WEB01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'
set nat destination rule 20 description 'WAN->JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'
set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface 'eth0'
set nat source rule 20 source address '172.16.150.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'
set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system
set service ssh listen-address '0.0.0.0'
set service ssh listen-address '172.16.150.2'
set system host-name 'edge01-oliver'
set system name-server '10.0.17.2'
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
set zone-policy zone DMZ interface 'eth1'
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
set zone-policy zone LAN interface 'eth2'
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
set zone-policy zone WAN interface 'eth0'
```