## Manage virtual network


1. Show network
```
ip link show
ip link show type bridge
```

1. Start network
```
virsh net-start default
```

1. Destroy network
```
virsh net-destroy default
```

1. Undefine network
```
virsh net-undefine default
```

1. Dump network configuration in XML
```
virsh net-dumpxml default
```
Output:
```
<network connections='1'>
  <name>default</name>
  <uuid>344be084-0e3d-4824-be15-9806a152f0c4</uuid>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:10:fd:00'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>
```

1. Define network from XML file
```
virsh net-define default-net-forward.xml
```




```
ip link show type bridge
ip link set dev kvmbr0 up
ip link show kvmbr0

virsh net-define mybridge.xml

<network>
  <name>kvmbr0</name>  
  <bridge name='virbr2'/>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <ip address='192.168.10.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.10.100' end='192.168.10.254'/>
    </dhcp>
  </ip>
</network>

virsh net-list --all
virsh net-define <xml>
virsh net-undefine kvmbr0

virsh net-start kvmbr0
virsh net-autostart kvmbr0
virsh net-destroy kvmbr0

<network>
  <name>nat-internal</name>
  <bridge name='virbr2' />
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <ip address='192.168.100.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.100.100' end='192.168.100.254' />
    </dhcp>
  </ip>
</network>

```


```
[root@dpkvm-svr1 ~]# cat default-net-forward.xml 
<network connections='1'>
  <name>default</name>
  <uuid>1b84bfd4-13dd-469a-af5f-95366017be0f</uuid>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
    <port start='9090' end='9090' protocol='tcp'>
      <address start='192.168.122.128' end='192.168.122.128'/>
    </port>
    </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:9a:f3:48'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>

virsh net-destroy default
virsh net-undefine default
virsh net-define default-net-forward.xml
virsh net-start default

```

```
nmcli connection show
nmcli connection delete kvmbr0
nmcli device status
nmcli device delete kvmbr0
```

```
nmcli connection add type bridge con-name kvmbr0 ifname kvmbr0
```


```
sudo iptables -t nat -A PREROUTING -p tcp --dport 9090 -j DNAT --to-destination 192.168.122.253:9090
sudo iptables -A FORWARD -p tcp -d 192.168.122.253 --dport 9090 -j ACCEPT

```

```
virsh net-edit default

  <forward mode='nat'>
    <port start='9090' end='9090' protocol='tcp' toport='9090' toaddr='192.168.122.232'/>
  </forward>

virsh net-destroy default
virsh net-start default


virsh net-list
virsh net-info default
virsh net-dumpxml default

```

```
nmcli connection show

## Add the new bridge connection: This command creates the kvmbr0 connection profile and the kvmbr0 device.
nmcli connection add type bridge con-name kvmbr0 ifname kvmbr0

## Add the slave connection: This creates a connection profile for the physical device (eth0) and links it to the kvmbr0 bridge. NetworkManager keeps your original eth0 connection active until the bridge connection is brought up, which prevents an immediate disconnection.
nmcli connection add type bridge-slave con-name kvmbr0-port-eth1 ifname eth1 master kvmbr0

## Bring up the new bridge: Activating the bridge will cause NetworkManager to automatically migrate the IP address and other settings from the old eth0 connection to the new kvmbr0 bridge. There will be a brief network interruption, but your SSH session is likely to survive.
nmcli connection up kvmbr0

## Delete the old connection: Now that the bridge is up and running, it's safe to delete the now-inactive eth0 connection profile.
nmcli connection delete eth1

nmcli connection show
ip a show kvmbr0
ip a show vnet0
```

```
iptables -t nat -A PREROUTING -i eth1 -p tcp --dport 9090 \
-j DNAT --to-destination 192.168.122.149:9090

iptables -A FORWARD -p tcp -d 192.168.122.149 --dport 9090 -j ACCEPT

systemctl start firewalld

firewall-cmd --zone=external --add-forward-port=port=9090:proto=tcp:toport=9090:toaddr=192.168.122.149 --permanent

sudo firewall-cmd --reload
```