----
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-rutorrent.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [Configuration Information](#3-configuration-information)
1. [Download Connection](#4-download-connection)
1. [Autotools](#5-ruTorrent-autotools)
1. [Auto-unpack](#6-ruTorrent-auto-unpack)
1. [Summary](#7-summary)

----

## 1. Intro

ruTorrent is a web frontend for rtorrent designed to emulate the look and feel of µTorrent WebUIso its appearance is quite similar to the “parent”. The name “ruTorrent” is the combination of µTorrent and rtorrent.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-rutorrent.png" width="150"/>
</p>

## 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | rutorrent:8999 | Only for [[Internal App-to-App Communication]]
https | rutorrent.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8999 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8999 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

## 3. Configuration Information

**NOTE:** PTS fork will auto-configure paths, categories, and some essential settings by default. The default download folder for rutorrent is `/mnt/incomplete/torrent`. The completed download will then move to `/mnt/downloads/torrent`.

**Remember `/mnt/downloads/torrent` should be added to "Remote Path Mappings" under "Download Client" in radarr/sonarr in order for it to be processed**


### a. Instruction To Stop Seeding

Click the Gear Icon

Click Ratio Group on Menu and change Row #1 to ratio 0: Min 0; Max 0; UL, MIB 0, Time 0 with Action Stop.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com//news/wp-content/uploads/2018/08/68747470733a2f2f692e63797265782e696f2f65636f6f626d2e706e67-768x644.png"/>
</p>

This should stop the torrent right away. Please make sure it works before messing with the values.

Good read: https://www.invitehawk.com/topic/66445-the-rutorrent-ratio-groups-tutorial/

### b. Instruction remove torrent to 200%

Click Ratio Group on Menu and change Row #1 to ratio 0: Min 200; Max 200; UL, MIB 50, Time 0 with Action Remove

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/lw0V0zt.jpg" />
</p>

------


## 4. Download Connection
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/WZmhGvh.jpg" />
</p>

------
## 5. ruTorrent autotools

Disable AutoMove (disabled by default). If automove is enabled, radarr/lidarr/sonarr will not get the correct location and will fail to import your torrents.

Optional: enable torrent watch with the path `/mnt/torrent/watch`
------

# 6. ruTorrent auto unpack

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/news/wp-content/uploads/2019/01/rutorrent-unpack.jpg" />
</p>

------

# 7. Summary

rTorrent is a very stable and powerful torrent downloader.
In linux and torrent this is unbeaten and allowed on every tracker, whether it is open or closed.
