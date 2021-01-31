

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-airsonic.png" width="500"/>
</p>

Quick Reference - [http://airsonic.PTS](http://airsonic.PTS)

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube - AirSonic](#3-PTS-youtube---airsonic)
1. [Configuration](#4-configuration)
   1. [Password Change](#i-password=change)
   1. [Configure Music Directory](#ii-music-directory)
1. [Summary](#5-conclusion)

----
# 1. Intro

Airsonic is a free, web-based media streamer, providing ubiquitious access to your music. Use it to share your music with friends, or to listen to your own music while at work. You can stream to multiple players simultaneously, for instance to one player in your kitchen and another in your living room.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-airsonic.png" width="600"/>
</p>

Airsonic is designed to handle very large music collections (hundreds of gigabytes). Although optimized for MP3 streaming, it works for any audio or video format that can stream over HTTP, for instance AAC and OGG. By using transcoder plug-ins, Airsonic supports on-the-fly conversion and streaming of virtually any audio format, including WMA, FLAC, APE, Musepack, WavPack and Shorten.

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | airsonic:4040 | Only for [[Internal App-to-App Communication]]
https | airsonic.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:4040 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:4040 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!


# 3. PTS YouTube - AirSonic

<p align="center">
<a href="https://youtu.be/oCYSj-0bJUM" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-airsonic.png" width="600"/>
</p>

# 4. Configuration

## i. Password Change

First, you must access the panel by typing the username & password in combo of admin/admin.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/airsonic-login.png" width="600"/>
</p>

Once you are logged, follow these steps to change the username and password

* Click Settings
* Click Users
* Change Passwords
* Set a new password
* Save

ii. Configure Music Directory

In the picture below, there is a picture of an example on what to put in. Ensure that your path start with /mnt/unionfs and point the rest of the path according to wherever your music directory is.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/3DgmbPt.png" width="1000"/>
</p>

Afterwards on the lefthand side, there should be an update and reflection on how large your library is. If you have a Sonos system, click the settings tab and select Sonos and turn on the option.

# 5. Summary

Airsonic is useful for those looking to create an internal music server and songs to play from.  If you have any questions, please visit our forums at https://PTS
