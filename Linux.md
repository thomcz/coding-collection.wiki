# Linux
## How to Tell What Distro and Version of Linux You Are Running

- see the Linux distribution name and the version number
```
cat /etc/issue
```
- See the Kernel Version
```
uname -r
```
## Access usb drive from terminal

1. Find what the drive is called
```
lsblk
//or
blkid
//or
fdisk -l
```

2. Create a mount point
```
mkdir /media/usb
```

3. Mount/Unmount
```
//sdb1 is the name found in step 1
mount /dev/sdb1 /media/usb
umount /media/usb
```

## [Resize Partition](https://raspberrypi.stackexchange.com/questions/499/how-can-i-resize-my-root-partition)