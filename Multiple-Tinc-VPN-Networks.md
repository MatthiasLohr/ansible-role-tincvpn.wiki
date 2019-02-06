# Multiple Tinc VPN Networks

It's possible to set up multiple tinc networks in parallel by using the role multiple times:
```yaml
- hosts: all
  roles:
    - role: matthiaslohr.tincvpn
      vars:
        tincvpn_network: "net1"
        tincvpn_subnet: "192.168.255.0/24"
        tincvpn_local_directory: "{{ inventory_dir }}/tincvpn-hosts/net1"
    - role: matthiaslohr.tincvpn
      vars:
        tincvpn_network: "net2"
        tincvpn_subnet: "192.168.42.0/24"
        tincvpn_local_directory: "{{ inventory_dir }}/tincvpn-hosts/net2"
```

You can specify node's VPN ip addresses in the inventory for each network:
```ini
[all]
node1 tincvpn_net1_ip=192.168.255.1 tincvpn_net2_ip=192.168.42.1
node2 tincvpn_net1_ip=192.168.255.2 tincvpn_net2_ip=192.168.42.2
node3 tincvpn_net1_ip=192.168.255.3 tincvpn_net2_ip=192.168.42.3
```