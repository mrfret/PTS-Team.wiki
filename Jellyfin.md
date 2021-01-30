<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/demo-jellyfin.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#3-PTS-youtube)
1. [Configuration](#4-configuration)
1. [Summary](#5-summary)

----
# 1. Intro

Jellyfin is an open-source fork of Emby that emerged as the Emby userbase became frustrated with many features being put behind the subscription model (Emby Premiere).

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-logo.png" width="200"/>
</p>

Info | Notes
--- | ---
Quick Reference |  [http://jellyfin.PTS](http://jellyfin.PTS)
PTS Application | Part of the Core Suite

JellyFin is a fork of [[Emby]] and serves as a great media alternative to Emby, [[Plex]], and Kodi to provide media from a dedicated server to end-user devices via multiple apps.

Jellyfin is descended from the last open source release of Emby and ported to the .NET Core framework to enable full cross-platform support. There are no strings attached, no premium licenses or features, and no hidden agendas.

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | jellyfin:9096 | Only for [[Internal App-to-App Communication]]
https | jellyfin.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:9096 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:9096 | Ideal Only for Local Servers

NOTE: Important ~ [[https://PTS/threads/cant-access-emby-server-through-emby-connect-solved.4008/]]

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 3. PTS YouTube

<p align="center">
<a href="https://youtu.be/7RXMKQeQbqM" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-jellyfin.png" width="600"/>
</p>

# 4. Configuration

## i. Wizard Setup

The user will be present with a language selection. Set a language and select [NEXT].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-step1.png" width="600"/>
</p>

The user must set a username. Type a username and select [NEXT].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-step2.png" width="600"/>
</p>

## ii. Setting Your Media Libraries

In general, this part is simple to setup. General paths used are:

* ```/mnt/unionfs/tv```
* ```/mnt/unionfs/movies```

Just keep in mind that other paths can be used. To make it simple, you can type the path in directly!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-setup10.png" width="600"/>
</p>

For the additional selections within, it's self explanatory. DO NOT turn on the chapter selections! This will tax your server and increase API calls if utilize GSuite!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-noturn.png" width="600"/>
</p>

## iii. Additional User Generation

Start by manually creating the user account.

Start the process by selecting ```Users``` under Server as shown within the picture below. Select whether or not to enable access to all libraries prior to creating the user!

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-user1.png" width="600"/>
</p>

Afterwards, click the [Password] tab and set the password.

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-user2.png" width="600"/>
</p>

### Additional User Settings

1. First, set all the settings under the [Profile] tab of the user. Pay attention to the following areas:

* Allow remote connections to this Jellyfin Server
* Allow this user to manage the server
* Internet streaming bitrate limit
* Allow Deletion From
* Remote Control
* Hide this user from login screens (good to turn on for security)

When complete, select [Save]!

## iv. Transcoding

Nothing yet, pending coding changes for choice selection

## v. API Key Generation

Follow the steps to create an API Key for any apps if required!

1. Click the Settings Icon
2. On the left, scroll all the way down to Expert & Select [Advanced]

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-api1.png" width="200"/>
</p>

3. In the top middle, select the [Security] Tab.

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-api2.png" width="400"/>
</p>

4. Select the [+] symbol and type an application name and then press [OK].

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-api3.png" width="500"/>
</p>

5. Now your API Key is created and is ready for use!

<p align="left">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/jellyfin-api4.png" width="500"/>
</p>

# 5. Summary

Jellyfin is a great open source alternative program compared to [[Emby]]! Check them both out and
