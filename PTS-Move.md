



----
### **Reference Shortcut -** http://PTSmove.PTS | Discord ( !PTSmove )
----
<br>

<p align="center"><kbd><img src="https://PGBlitz.com//wikipics/PTSlady-night.gif" width="600""></kbd></p>

<br>

_**Table of Contents**_

1. [Intro](#1-intro)
1. [PTS Move Advantages & Disadvantages](#2-PTS-move-advantages---disadvantages)
1. [PTS Move - UnEncrypted](#3-PTS-move---unencrypted-setup)
1. [PTS Move - Encrypted Setup](#4-PTS-move---encrypted-setup)
1. [How it works](#5-How-it-works)

----
# 1. Intro

PTS move was established as the transport system that was originally built for PlexGuide. PTS Move provides you the ability to transfer your files in the most simplistic manner. PTS Move no longer requires you to edit your rclone config for its setup. For the encrypted edition, the user no longer has to configure gcrypt. All of this is automated through [[PTS Clone]].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/PTSmove-general.png" width="600"/>
</p>

# 2. PTS Move Advantages - Disadvantages

Advantages of PTS Move over [[PTS Blitz]]:
* Easy setup
* Can utilize BW to [[throttle|Throttle]] upload rate
* Only utilizes your primary Google Drive (gdrive)

Disadvantages of PTS Move over [[PTS Blitz]]:
* Max Upload of 750GB per day
* Normally requires 10MB [[throttle|Throttle]] to prevent upload ban

# 3. PTS Move - Unencrypted Setup

## i. PTS YouTube - PTS Move Unencrypted

<p align="center">
<a href="https://www.youtube.com/watch?v=J6lb_cLrWjc&t=" target="_blank"><img src="https://PGBlitz.com//wikipics/PTSclone-PTSmove-enc-no.png" width="600"/>
</p>

## ii. Information

The setup for this process is easy.

* Have the [[Google OAuth Keys]] generated and saved!
* Select PTS Move Unencrypted
* Goto PTS Clone - OAuth & Mounts
* Set the Client ID
* Set the Secret ID
* Select GDrive under the rclone configuration and validate the link
* Exit to the main menu
* Select a [[Throttle|Throttle]] Limit (10MB is generally safe to prevent an upload ban)
* Select Deploy

# 4. PTS Move - Encrypted Setup

## i. PTS YouTube - PTS Move Encrypted

<p align="center">
<a href="https://youtu.be/YYZ4YfFK_6Y" target="_blank"><img src="https://PGBlitz.com//wikipics/PTSclone-PTSmove-enc.png" width="600"/>
</p>

## ii. Information

The setup for this process is easy.

* Have the [[Google OAuth Keys]] generated and saved!
* Select PTS Move Encrypted
* Goto PTS Clone - OAuth & Mounts
* Set the Client ID
* Set the Secret ID
* Set a Primary Password & SALT Password
* Select GDrive under the rclone configuration and validate the link
* Exit to the main menu
* Select a [[Throttle|Throttle]] Limit (10MB is generally safe to prevent an upload ban)
* Select Deploy

# 5. How it works

1. When radarr/lidarr/sonarr imports your downloads from `/mnt/downloads/_downloader_/_category_/...`
it reads the download mappings and instead of looking for `/mnt/downloads/_downloader_/_category_/...` it looks for `/mnt/unionfs/_downloader_/_category_/...`. So at this point, it's accessing the files inside the merger.
2. Now Arr will do a hardlink/mv operation to rename and organize the media. Arr will think it's putting the files in `/mnt/unionfs/_category_/...`, but it's actually putting them into `/mnt/downloads/_category_/...`
3. At this point your files are imported and renamed, they are accessible at `/mnt/unionfs/_category_/...`
4. The move script runs and ignores any "known downloader" folders inside `/mnt/downloads`, and moves everything it doesn't ignore (like `/mnt/downloads/_category_`) to `/mnt/move` for uploading.
5. Now your files are inside `/mnt/move` for uploading, run `PTSmove` to see the status.

--
Arr has to organize the files, To hardlink inside mergerfs, it requires everything being inside the merger (aka /mnt/unionfs) for rapid importing to work. The downloader mappers tell arr to look in /mnt/unionfs/nzbget so then it does a mv. But underlying, mergerfs will do a rename in the real location, which is /mnt/downloads. There isn't a way to force that rename operation to occur in /mnt/move instead or we would just do that, this is a behavior we cannot change.

Files that exist in `/mnt/downloads/_category_` will be moved for uploading.

Move runs in a batch, it grabs everything ready at that time and uploads it. It **will not** move other files in the background while actively uploading!

Arr however will continue to import and organize the next set of files. So typically files sit in `/mnt/downloads/_category_` for 0-45m (depending on active upload).

During this entire process, once arr does the import, the file stays at `/mnt/unionfs/_category_/[...]`
this is so plex can scan it and have it available without first waiting for it to be uploaded.
