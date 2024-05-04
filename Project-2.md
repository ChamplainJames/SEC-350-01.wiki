

* # Installation:
* # On Edge01:
* set interfaces wireguard wg0 address '10.0.99.1/24'
* set interfaces wireguard wg0 peer traveler-andy allowed-ips '10.0.99.100/32'
* set interfaces wireguard wg0 peer traveler-andy public-key (pub key)
* set interfaces wireguard wg0 port '51820'
* run generate pki wireguard key-pair install interface wg0
* Public Key:
* Write it down somewhere for later
* On Traveler:
* Untitled document

* Set up these following configurations to allow connection between your virtual machine and the VPN (Wireguard)
* Once it's complete, hit activate:
* image
* # On Edge01:
* set firewall name VPN-TO-LAN
* set firewall name VPN-TO-LAN default-action drop
* set firewall name VPN-TO-LAN enable-default-log
* set firewall name VPN-to-LAN rule 1 action accept
* set firewall name VPN-to-LAN rule 1 destination address 172.16.200.11
* set firewall name VPN-to-LAN rule 1 source address 10.0.99.100
* set firewall name LAN-TO-VPN
* set firewall name LAN-TO-VPN default-action drop
* set firewall name LAN-TO-VPN enable-default-log
* set firewall name LAN-TO-VPN rule 1 action accept
* set firewall name LAN-TO-VPN state established enable
* ## On FW-MGMT:
* set firewall name LAN-TO-MGMT rule 30
* set firewall name LAN-TO-MGMT rule 30 action accept
* set firewall name LAN-TO-MGMT rule 30 destination address 172.16.200.11
* set firewall name LAN-TO-MGMT rule 30 destination port 3389
* set firewall name LAN-TO-MGMT rule 30 protocol tcp
* set firewall name LAN-TO-MGMT rule 30 source address 10.0.99.100
*        