## Instructions to mount a volume from a disk

1. Find  the attached disk
    ```
    lslbk
    ```

1. Format disk
    ```
    fdisk /dev/vdb
    n
    p
    1
    (enter)
    (enter)
    p
    w
    ```

1. Make file system
    ```
    mkfs.ext4 /dev/vdb1
    ```

1. Verify
    ```
    df -h
    ```

1. Add entry to /etc/fstab
    ```
    /dev/vdb1  /mnt/datapower  ext4  defaults  0  2
    ```

    or 
    ```
    blkid /dev/vdb1
    /dev/vdb1: UUID="7d769b46-9c9d-457c-9ca8-43fbafbbc5fd" TYPE="ext4" PARTUUID="ff5b900c-01"
    ```

1. Check
    ```
    mount -a
    ```