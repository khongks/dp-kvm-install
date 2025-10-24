## Manage virtual machine

1. List virtual machines
    ```
    virsh list --all
    ```
    Output:
    ```
    Id   Name     State
    ------------------------
    1    dpkvm1   running
    ```

1. Start virtual machine
    ```
    virsh start dpkvm1
    ```

1. Set autostart virtual machine
    ```
    virsh autostart dpkvm1
    ```

1. Shutdown virtual machine
    ```
    virsh shutdown dpkvm1
    ```

1. Destroy virtual machine
    ```
    virsh destroy dpkvm1
    ```

1. Define virtual machine
    ```
    virsh define <xmlfile>
    ```

1. Undefine virtual machine
    ```
    virsh undefine dpkvm1
    ```

1. Dump virtual machine XML file
    ```
    virsh dumpxml dpkvm1
    ```

1. Edit virtual machine configuration XML file
    ```
    virsh edit dpkvm1
    ```

1. Access virtual machine console
    ```
    virsh console dpkvm1
    ```