# Getting started - Install DataPower on KVM

## KVM

### Check Hardware Virtualization Support. 

   *KVM requires a processor with hardware virtualization support (Intel VT or AMD-V), which must be enabled in the system's BIOS/UEFI.*

1. Run the command to check hardware virtualization support.
    ```
    egrep -c '(vmx|svm)' /proc/cpuinfo
    ```
   
   - If the output is 1 or greater, your CPU supports hardware virtualization, and you can proceed.
   - If the output is 0, your CPU either doesn't support it or the feature is disabled in the BIOS/UEFI. You must enable it there before proceeding.

### Install KVM and Management Tools

1. Upgrade system first.
    ```
    dnf update -y
    ```


1. Install KVM and Management tools (and Telnet)
    ```
    dnf install -y qemu-kvm libvirt virt-install virt-manager telnet
    ```

### Start and enable the Libvirt service

1. Enable and start the libvirt service immediately.
    ```
    systemctl enable --now libvirtd
    ```

1. Check the service status.
    ```
    systemctl status libvirtd
    ```
    Output:
    ```
    ● libvirtd.service - libvirt legacy monolithic daemon
        Loaded: loaded (/usr/lib/systemd/system/libvirtd.service; enabled; preset: disabled)
        Active: active (running) since Mon 2025-10-13 21:42:06 PDT; 17h ago
    TriggeredBy: ● libvirtd.socket
                ● libvirtd-ro.socket
                ● libvirtd-admin.socket
        Docs: man:libvirtd(8)
                https://libvirt.org/
    Main PID: 56824 (libvirtd)
        Tasks: 22 (limit: 32768)
        Memory: 24.2M
            CPU: 756ms
        CGroup: /system.slice/libvirtd.service
                ├─56824 /usr/sbin/libvirtd --timeout 120
                ├─56930 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leasesh>
                └─56931 /usr/sbin/dnsmasq --conf-file=/var/lib/libvirt/dnsmasq/default.conf --leasefile-ro --dhcp-script=/usr/libexec/libvirt_leasesh>

    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: started, version 2.85 cachesize 150
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: compile time options: IPv6 GNU-getopt DBus no-UBus no-i18n IDN2 DHCP DHCPv6 no-Lua TFTP no-c>
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq-dhcp[56930]: DHCP, IP range 192.168.122.2 -- 192.168.122.254, lease time 1h
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq-dhcp[56930]: DHCP, sockets bound exclusively to interface virbr0
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: reading /etc/resolv.conf
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: using nameserver 9.20.136.11#53
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: using nameserver 9.20.136.25#53
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: read /etc/hosts - 3 addresses
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq[56930]: read /var/lib/libvirt/dnsmasq/default.addnhosts - 0 addresses
    Oct 13 21:42:07 another1.fyre.ibm.com dnsmasq-dhcp[56930]: read /var/lib/libvirt/dnsmasq/default.hostsfile
    ```

### Check virtual bridge

1. Check virtual bridge
    ```
    ip a show virbr0
    ```
    State must be `UP`
    ```
    5: virbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
        link/ether 52:54:00:12:f7:2b brd ff:ff:ff:ff:ff:ff
        inet 192.168.122.1/24 brd 192.168.122.255 scope global virbr0
        valid_lft forever preferred_lft forever
    ```

### Prepare RAID

1. Create directory for `dpkvm1` and `dpkvm2` virtual machines
    ```
    mkdir -p /datapower/images/dpkvm1
    mkdir -p /datapower/images/dpkvm1
    ```

1. Create raid volume for `dpkvm1` and `dpkvm2`
    ```
    qemu-img create -f raw /datapower/images/dpkvm2/dpkvm2_raid_volume 16
    qemu-img create -f raw /datapower/images/dpkvm2/dpkvm2_raid_volume 16
    ```

## Install DataPower

1. Download installation package, e.g. `idg10650.cd.nonprod.img.gz.img.gz`.

1. Unzip, and move image to `/datapower/images/<kvm>`
    ```
    gunzip idg10650.cd.nonprod.img.gz 
    ```

1. Install onto KVM
    Use Bridge network
    ```
    virt-install \
        --name dpkvm1 \
        --os-variant rhel9.5 \
        --memory 8192 \
        --vcpus 4 \
        --network=bridge:kvmbr0 \
        --disk /mnt/datapower/images/dpkvm1/idg10650.cd.nonprod.img \
        --disk /mnt/datapower/images/dpkvm1/dpkvm1_raid_volume,size=16,format=raw,bus=scsi \
        --import \
        --check all=off \
        --serial tcp,host=0.0.0.0:4555,mode=bind,protocol=telnet \
        --noautoconsole
    ```
    Use NAT default network
    ```
    virt-install \
        --name dpkvm1 \
        --os-variant rhel9.5 \
        --memory 8192 \
        --vcpus 4 \
        --network network=default \
        --disk /datapower/images/dpkvm2/idg10650.cd.nonprod.img \
        --disk /datapower/images/dpkvm2/dpkvm1_raid_volume,size=16,format=raw,bus=scsi \
        --import \
        --check all=off \
        --serial tcp,host=0.0.0.0:4555,mode=bind,protocol=telnet \
        --noautoconsole
    ```

    Output when completed:
    ```
    Starting install...
    Creating domain...                                                                                                          |         00:00:00     
    Domain creation completed.
    ```

## Setup network

1. Check virtual bridge
    ```
    ip a show virbr0
    ```

1. Inspect default network needed to configure network
    ```
    virsh net-dumpxml
    ```
    Here is a sample xml, the default gateway is 192.168.122.1.
    ```
    <network>
    <name>default</name>
    <uuid>5e791972-625f-4e46-a90d-52401fd5069d</uuid>
    <forward mode='nat'>
        <nat>
        <port start='1024' end='65535'/>
        </nat>
    </forward>
    <bridge name='virbr0' stp='on' delay='0'/>
    <mac address='52:54:00:b2:e4:6a'/>
    <ip address='192.168.122.1' netmask='255.255.255.0'>
        <dhcp>
        <range start='192.168.122.2' end='192.168.122.254'/>
        </dhcp>
    </ip>
    </network>
    ```

1. Initial device (admin | admin)

    ```
    telnet 127.0.0.1 4555

    login: admin
    password: *****

    Enable secure backup mode? y
    Confirm secure backup mode? Yes/No [y/n]:y
    Enable Common Criteria compatibility mode? n
     Please enter new password: *********
    Please re-enter new password to confirm: *********
    Do you want to run the installation wizard? y
    Step 1 - Do you want to configure network interfaces? y
    Do you have this information? [y]: y
    Do you want to configure the eth0 interface? [y]:
    Do you want to enable DHCP? [y]: n
    Enter the IPv4 address for the interface in CIDR notation: 192.168.122.250/24
    Enter the IPv4 address for the default gateway [ : 192.168.122.1
    Step 2 -  Do you want to configure network services? [y]: n
    Step 3 -  Do you want to define a unique system identifier for the appliance? [y]: y
    Enter a unique system identifier: dpkvm2
    Step 4 - Do you want to configure remote management access? [y]: y
    Do you have this information? [y]: y
    Do you want to enable SSH? [y]: y
    Enter the local IP address [0 for all]: <enter>
    Enter the port number [22]: <enter>
    Do you want to enable WebGUI access [y]:y
    Enter the local IP address [0 for all]: <enter>
    Enter the port number [9090]: <enter>
    Step 5 - Do you want to configure a user account that can reset passwords? [y]: n
    Step 6 - Do you want to configure the RAID array? [y]: n
    Step 7 - Do you want to review the current configuration? [y]: n
    Do you want to save the current configuration? [y]: y
    Do you want to overwrite the previously saved configuration? Yes/No [y/n]: y
    Configuration saved successfully.
    You have completed the Installation Wizard.
    You must read and agree to the terms of the license agreement by using the GUI. 
    If you did not configure the web management interface, do it now with the following command. 
    configure terminal;web-mgmt;admin-state enabled;local-address 0 9090;exit
    ```

### Add route
1. Add route to network
    ```
    sudo route add -net 192.168.122.0 netmask 255.255.255.0 dev virbr0
    ```

1. Add DNAT Rule (PREROUTING Chain): This rule translates traffic arriving at the Host's external IP on port 9090 to the VM's internal IP.
    ```
    sudo iptables -t nat -I PREROUTING 1 -p tcp --dport 9090 -j DNAT --to-destination 192.168.122.250:9090
    ```

1. Add DNAT Rule (OUTPUT Chain): This is required if you want to connect to the VM using the Host's external IP from the Host itself 
    ```
    sudo iptables -t nat -I OUTPUT 1 -p tcp --dport 9090 -j DNAT --to-destination 192.168.122.250:9090
    ```

1. Add FORWARD Rule: This rule allows the translated packet to traverse the host's firewall into the virtual network.
    ```
    iptables -I FORWARD 1 -p tcp -d 192.168.122.250 --dport 9090 -j ACCEPT
    ```





