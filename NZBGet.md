
_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube - NZBGet](#3-PTS-youtube)
1. [Configuration](#4-configuration)
1. [Default Paths](#5-default-paths)
1. [Summary](#5-summary)

----
# 1. Intro

A newsgroup / torrent managing program that downloads NZBGet files and works normally in conjunction with programs such as [[Sonarr]], [[Radarr]], and [[Lidarr]] to track, download, extract, and complete the assembly of a requested file. NZBGet is known for it's stability and is a top recommended for use of PlexGuide over [[SABNZBD]].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-nzbget.png" width="150"/>
</p>

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | nzbget:6789 | Only for [[Internal App-to-App Communication]]
https | nzbget.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:6789 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:6789 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

*** note when connecting to NZBHydra2 use http://nzbget:6789 the http is required.

# 3. PTS YouTube

<p align="center">
<a href="https://www.youtube.com/watch?v=kiwC0AcWIL0&t" target="_blank"><img src="https://PGBlitz.com//wikipics/nzbget-youtube.png" width="600"/>
</p>

# 4. Configuration

Goto Settings in the upper right corner and then select the following News-Server from the left.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/nzbget-information.png" width="600"/>
</p>

## A. News-Servers

### (1). Recommended News Servers

Here are top 5 tier news-server recommended by PlexGuide! Very well known for completion and speeds:
1. [NewsHosting](https://www.newshosting.com/partners/?a_aid=5a65169240efd&a_bid=5ecfe99b)
2. [UseNetServer](www.usenetserver.com/partners?a_aid=5a65169240efd&a_bid=5725b6ed)
3. [EasyNews](http://www.easynews.com/?a_aid=5a65169240efd&a_bid=ef2f9ea1)
4. [Pure USENet](http://www.pureusenet.nl/?a_aid=5a65169240efd&a_bid=319a7543)
5. [XLNED](http://www.xlned.com/?a_aid=5a65169240efd&a_bid=01dbc987)

### (2). NewsGroup Configuration

**NOTE:** Starting with v8.1, plexguide will autoconfigure the paths, categories, and some essential settings by default.

* News Server: Type the Name of Your News Server (i.e news.newshosting.com)
* Port: 563 or 443 for security
* Encryption: Turn to [ ON ]
* Enter all your other basic info, server link, username and password
* When finished, click test server
* Save all changes when finished

## B. Security

* Security > User
* Change Username & Password
* Save all changes when finished

# 5. Default Paths(configured automatically)
**NOTE:** Starting with v8.1, plexguide will autoconfigure the paths, categories, and some essential settings by default.
Incase you are uPTSrading or change the paths and it's causing problems, here are the default paths to assist you!

**Categories do not need to specify a path, by default it uses downloadPath/categoryName when not set!**

Path | Info
--- | ---
MainDir | /config
DestDir | /mnt/downloads/nzb
InterDir | /mnt/incomplete/nzb
NzbDir | /mnt/nzb
QueueDir | ${MainDir}/queue
TempDir | /tmp
WebDir | ${AppDir}/webui
ScriptDir | ${MainDir}/scripts
LockFile | ${MainDir}/nzbget.lock
LogFile | ${MainDir}/nzbget.log
ConfigTemplate | ${AppDir}/webui/nzbget.conf.template
RequiredDir |
CertStore | ${AppDir}/cacert.pem

# 6. Summary

That's it; PlexGuide takes care of the rest for you! View the video attached above for more detailed information!
