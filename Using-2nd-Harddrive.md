
_**Table of Contents**_
1. [Intro](#1-intro)
1. [Creating a file partition](#2-creating-a-file-partoton)
1. [Create the secondary mount](#3-create-the-secondary-mount)
1. [edit fstab](#4-edit-fstab)
1. [Check your space](#5-check-your-space)
1. [tune2fs](#6-tune2fs)

-----------------------------------------------
# 1. Intro

Situation: 

Have a 250GB SSD and a second 2TB hard drive? 
The problem that you'll run into with PlexGuide is that all of your stuff downloading and uploading will target your PRIMARY DRIVE (in this example, the 250GB SSD).  


The following instructions will assist you in SETTING up your second hard drive.

**Don't do it after installing PTS it will break everything .**

To check, type **df -h** and if you notice your OTHER HD not there, you need to follow the steps below.


<p align="center">
<img src="https://i.imgur.com/b8yprLy.jpg"
></p>

-----------------------------------------------

# 2. Creating a file partition

```sh
fdisk -l
```

<p align="center">
<img src="https://i.imgur.com/GAES011.jpg"
></p>

Pay attention to the name of the new disk

type fdisk name-of-drive (mine was /dev/sdb)

``` m ``` - print menu

if there is a valid partition, you can delete it with ```d```

```n ``` - add new partition

```p ``` - to create a primary partition

```1 ``` - choose the number of partition (pick only 1)

Press enter twice

press ```w``` to write to disk and exit

create a file system

``` mkfs.ext4 /dev/sdb ``` -- keep pushing enter until done

<p align="center">
<img src="https://i.imgur.com/0X5Z6vk.jpg"
></p>


-----------------------------------------------


# 3. Create the secondary mount

Now we can create the folder for the secondary drive,
the best options are this one.

```
mkdir /mnt && chown -cR 1000:1000 /mnt
```

in some systems is /mnt already created
-----------------------------------------------


# 4. edit fstab 
What is fstab ??

short explain about fstab,

Fstab is your operating system’s file system table. In the old days, it was the primary way that the system mounted files automatically.  Nowadays, you can plug in a USB drive of any kind and it’ll just pop up in Nautilus as it does in Windows and Mac OS, but once upon a time, you had to manually mount those disks to a specific folder using the “mount” command.  This held true for DVDs, CDs, and even floppies (remember those?).

Back then, your only alternative was the tell the computer that anytime a specific device was plugged in, it should be automatically mounted in a specific place.  This is where fstab came in, and it was awesome.  Suppose you swapped hard disks on your IDE or SCSI controller.  The computer could load the file systems in a different order, potentially messing things up.  Fstab is configured to look for specific file systems and mount them automatically in the desired way each and every time, preventing a myriad of disasters from occurring.

<p align="center">
<img src="https://www.howtogeek.com/wp-content/uploads/2010/12/UUIDs.png"
></p>

-----------------------------------------------

type ``` blkid ``` 
- look for the name of the device you're looking for, mine was /dev/sdb


<p align="center">
<img src="https://i.imgur.com/gzVxXKb.jpg"
></p>

copy the uuid number
```
/dev/sdb: UUID=<<< TAKE YOUR NUMBER >>> TYPE="ext4"
```

type: ```nano /etc/fstab```

Enter at the bottom of the file:
```
UUID=<<< TAKE YOUR NUMBER >>> /mnt ext4 defaults 0 0
```

<p align="center">
<img src="https://i.imgur.com/4ZMdhPh.jpg"
></p>

(edit the UUID with the UUID of your hard drive you found earlier)

```ctrl + x``` to save

type: ```sudo reboot``` or ```mount -a```

-----------------------------------------------

# 5. Check your space

* df -h 

<p align="center">
<img src="https://i.imgur.com/4KoV6Kc.jpg"
></p>

* df -h /mnt

<p align="center">
<img src="https://i.imgur.com/VHMmMZ8.jpg"
></p>

And now you can install PTS and all works ;-)

**Don't do it after installing PTS it will break everything .**

-----------------------------------------------

# 6. tune2fs

short explain 

tune2fs command is one of the advanced Unix commands which allows you to adjust various tunable parameters of the ext2/ext3 filesystems. Naturally, it also helps you confirm the existing parameters configured for your filesystems.

Here's how we change the default reserve to be 6% of the overall filesystem size:

**6% reserved SPACE**
```
tune2fs -m 6 /dev/sdb
tune2fs 1.43.4 (31-Jan-2017)
Setting reserved blocks percentage to 6% 12226 blocks
```

And here we change it back. Note how the number of the block corresponding to 5% is exactly the figure we've seen earlier – 249036 blocks:

**5% reserved SPACE**
```
tune2fs -m 5 /dev/sdb
tune2fs 1.43.4 (31-Jan-2017)
Setting reserved blocks percentage to 5% 10188 blocks
```
---

for 100% using the drive USE this one 

**0% reserved SPACE**
```
tune2fs -m 0 /dev/sdb
tune2fs 1.43.4 (31-Jan-2017)
Setting reserved blocks percentage to 0% 0 blocks
```

<p align="center">
<img src="https://i.imgur.com/YwTg1Y9.jpg"
></p>
**Default block size for a filesystem**

---

If you ever want to confirm the block size of any filesystem, tune2fs will help you do just that:

```

tune2fs -l /dev/sda1 | grep Block
Block count:              203776
Block size:               1024
Blocks per group:         8192

```
From this example, you can see that the default block size for the filesystem on /dev/sda1 partition is 4096 bytes or 4k. That's the default block size for ext3 filesystem.

-----------------------------------------------

