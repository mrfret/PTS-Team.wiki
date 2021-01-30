



----
### **Reference Shortcut -** http://lidarr.PTS.wiki | Discord ( !lidarr )
----

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#3-PTS-youtube)
1. [General Configuration](#4-configuration)
      * [Media Management](#general-settings---media-management)
      * [Naming Scheme](#naming-scheme)
      * [Folder-Management](#folder-management--importing)
      * [File Management](#file-management)
      * [Remote Path Mappings](#remote-path-mappings)
1. [Configuration /w NewsGroups](#5-configuration---newsgroups)
1. [Configuration /w Torrents](#6-configuration---torrents)
1. [Summary](#7-conclusion)

----
# 1. Intro

Lidarr is one of the most recognized programs utilized in order to obtain, maintain, and uPTSrade a user's music quality content. Lidarr operates in a hasty and efficient manner and provides a high degree of confidence in organizing and renaming files to be recognized both by [[Plex]] & [[Emby]]. For [[USENet|Usenet or BitTorrent]], Lidarr works both with [[NZBGET]] & [[SABNZBD]].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-lidarr.png" width="150"/>
</p>

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | lidarr:8686 | Only for [[Internal App-to-App Communication]]
https | lidarr.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8686 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8686 | Ideal Only for Local Servers

* Radarr to NZBGET, type _nzbget_ in the address (not 127.0.0.1 or the IP)
* Radarr to SABNZBD, type _sabnzbd_ in the address (not 127.0.0.1 or the IP)

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 3. NewsGroups Configuration

## A. PTS YouTube - NewsGroups

<p align="center">
<a href="https://www.youtube.com/watch?v=Kmh6gXU9_PI&t=558s" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-lidarr.png" width="500"/>
</p>

## B. Recommended NewsGroups

Here are top 5 tier news-server recommended by PlexGuide! Very well known for completion and speeds:
1. [NewsHosting](https://www.newshosting.com/partners/?a_aid=5a65169240efd&a_bid=5ecfe99b)
2. [UseNetServer](www.usenetserver.com/partners?a_aid=5a65169240efd&a_bid=5725b6ed)
3. [EasyNews](http://www.easynews.com/?a_aid=5a65169240efd&a_bid=ef2f9ea1)
4. [Pure USENet](http://www.pureusenet.nl/?a_aid=5a65169240efd&a_bid=319a7543)
5. [XLNED](http://www.xlned.com/?a_aid=5a65169240efd&a_bid=01dbc987)


# 4. General Configuration

Generally, the following actions must be taken for both USENET and Torrents. Select settings as highlighted below.

<p align="center">
<a href="https://imgur.com/GQbQevv"><img src="https://i.imgur.com/GQbQevv.png" title="source: imgur.com" /></a>
</p>

Next, select media management. From here, scroll down until you see Audio Naming. Make sure to turn that on. If not, file names will be stored as is and may complicate the setup with [[Plex]] and/or [[Emby]]

## General Settings
Advanced Settings: Turn on (little gear icon in top left.) It should change from a red X to a green checkmark:
<p align="center">
<a href="https://imgur.com/lXUQYUg"><img src="https://i.imgur.com/lXUQYUg.png" title="source: imgur.com" /></a>
</p>

## Media Management Tab
### Track Naming
* Rename Tracks: Yes/Enable
* Replace Illegal Characters: Yes/Enable
* Standard Track Format: Recommend `{Artist Name} - {Album Title} - {track:00} - {Track Title}`
* Artist Format: Recommend `{Artist Name}`
* Album Folder Format: Recommend `{Album Title} ({Release Year})`
### Folders
* Create empty artist folders: No/Disable
### Importing
* Skip Free Space Check: Yes/Enable
### File Management
* Use Hardlinks instead of Copy: Yes/Enable
* Analyze Audio Files: No/Disable _if you forget, you will hit the 24hr Google Ban all the time_

<p align="center">
<a href="https://imgur.com/v7oOSgO"><img src="https://i.imgur.com/v7oOSgO.png" title="source: imgur.com" /></a>
</p>

[Click] save changes at the top right

# 5. Configuration - NewsGroups

## a. Setting up Indexers

News Group indexer information is generally easy to setup. The great thing about Lidarr is that there is prebuilt list of indexers to select from (meaning you do not have to discover them on your own. Select the [+] symbol in order to add an indexer.

**Note:** If you use NZBHydra as in the below picture, you'll have to select the Newznab preset and modify it for NZBHydra

<p align="center">
<a href="https://imgur.com/T4MQ9c8"><img src="https://i.imgur.com/T4MQ9c8.png"/></a>
</p>

Next, you will see custom and presets. Custom should only be used if the indexer your utilizing is not on the preset list. If on the preset list, select it.

<p align="center">
<img src="https://PGBlitz.com//wikipics/sonarr-index2.png"/>
</p>

Finally from here, type/paste in the API key and then [Save].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-index1.png"/>
</p>

## b. Setting Up a Downloader

### i. General Information

This part is generally easy to accomplish. It is recommend to have [[NZBGET]] or [[SABNZBD]] deployed before moving on. First, start by selecting download clients and then selecting the [+] symbol.

<p align="center">
<a href="https://PGBlitz.com//wikipics/sonarr-download1.png" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-download1.png"/>
</p>

You only have two choices primarily to choose from. Select either [[NZBGET]] or [[SABNZBD]] and then follow the instructions below based on your choice.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-download2.png"/>
</p>

### ii. Setting up NZBGET

1. Type in the Name ```nzbget```
2. For host, type in ```nzbget``` (not localhost or the ip address)
3. Ensure that ```music``` is there in all lowercase letters

<p align="center">
<a href="https://PGBlitz.com//wikipics/sonarr-download3.png" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-download3.png"/>
</p>

Save and exit!

### iii. Setting up SABNZBD

1. Type in the Name ```sabnzbd```
2. For host, type in ```sabnzbd``` (not localhost or the ip address)
3. Enter your API key from Sabnzbd
4. Enter your username and password (if you use them in Sab)
5. Ensure```music``` is in the Category box in all lowercase letters
6. Recent Priority: High
7. Older Priority: Normal or Low (if you love music downloads more than movies or tv; make normal)
8. [Click] Test - if having problems, please ensure Port Security is enabled in Plexguide.
**Note:** if you have your downloader on a different server than Lidarr, then change the host to nzbget.mydomain.com and leave the rest the same.
9. [Click] Save - if all is well

<p align="center">
<a href="https://imgur.com/zR7XfeB"><img src="https://i.imgur.com/zR7XfeB.png"/></a>
</p>

### iv. Downloader settings

#### Completed download handling
**Enable**: Automatically import completed downloads from download client
**Enable**: (Optional) Remove imported downloads from download client history

#### Failed download handling
**Enable**: Automatically search for and attempt download a different release
**Enable**: (Recommended, but not required) Remove failed downloads from download client history

#### Remote Path Mappings
For each downloader you use, you need to setup a remote mapping per downloader. A mapping is required per downloader for hardlinking to work. For more information, read [Sonarr, Radarr, Lidarr Remote Path Mappings](https://github.com/eidanyosoy/PTS-Team/wiki/Remote-Path-Mappings)

Here is the mapping for nzbget:

```
host: nzbget
remote path: /mnt/downloads/nzbget
local path: /mnt/unionfs/nzbget
```

<p align="center">
<a href="https://PTS/news/wp-content/uploads/2019/01/sonarr-downloaders.jpg" target="_blank"><img src="https://PTS/news/wp-content/uploads/2019/01/sonarr-downloaders.jpg"/>
</p>

### v. Connect to plex
Lidarr will send your newest files to plex for it to scan. This will just scan the changed files.
<p align="center">
<a href="https://PTS/news/wp-content/uploads/2019/01/sonarr-plex.jpg" target="_blank"><img src="https://PTS/news/wp-content/uploads/2019/01/sonarr-plex.jpg"/>
</p>

Save and exit!

### vi. Recommended NewsGroups

Top 5 tier news-server recommended by PlexGuide for [[SABNZBD]] & [[NZBGET]]! Very well known for completion and speeds (and my actual personal use):

1. [NewsHosting](https://www.newshosting.com/partners/?a_aid=5a65169240efd&a_bid=5ecfe99b)
2. [UseNetServer](www.usenetserver.com/partners?a_aid=5a65169240efd&a_bid=5725b6ed)
3. [EasyNews](http://www.easynews.com/?a_aid=5a65169240efd&a_bid=ef2f9ea1)
4. [Pure USENet](http://www.pureusenet.nl/?a_aid=5a65169240efd&a_bid=319a7543)
5. [XLNED](http://www.xlned.com/?a_aid=5a65169240efd&a_bid=01dbc987)

### vii. Wrap Up Information

If completed utilizing the NewsGroup portion, feel free to check out and explore the other options!

# 6. Configuration - Torrents

**Jackett**

* Visit the [[Jackett]] Wiki to obtain the URL & API.
* Paste in the URL, but once your done; change the address to match http://jackett:9117 as shown below.
* Paste in your API key
* Select Save

<p align="center">
<a href="https://PGBlitz.com//wikipics/sonarr-jack.png" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-jack.png"/>
</p>

**Download Client**
* On the "Download Client" tab we will add rutorrent or deluge. RUTORRENT:
* Click the add symbol and add click rtorrent.
* Give it a name
* Host: rutorrent
* Port: 80
* Username: leave blank if default
* Password: leave blank if default
* URL Path leave it as is.
* Then click test. If successful congrats! If it is not, make sure you can connect to rutorrent and it connects to rtorrent.

<p align="center">
<a href="https://imgur.com/4twNSqZ"><img src="https://i.imgur.com/4twNSqZ.png"/></a>
</p>


# 7. Summary

Lidarr is a very easy program to utilize.  As long as you follow the basic information, any user just be good to go.  If you have any questions, please visit our forums at https://PTS
