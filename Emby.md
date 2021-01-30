<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-emby2.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#-3-PTS-youtube)
1. [Configuration Information](#4-configuration-information)
1. [Summary](#5-summary)

----
# 1. Intro

Bringing all of your home videos, music, and photos together into one place has never been easier. Your personal Emby Server automatically converts and streams your media on-the-fly to play on any device

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-logo.png" width="500"/>
</p>

Overall, Emby serves as a great media alternative to [[Plex]], which now there is a forked alternative project of Emby known as [[JellyFin]]. Users of Emby enjoy and make the case arguement that Emby is not invasive as [[Plex]] when it comes to a user's privacy.

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | emby:8096 | Only for [[Internal App-to-App Communication]]
https | emby.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8096 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8096 | Ideal Only for Local Servers

NOTE: Important ~ [[https://PTS/threads/cant-access-emby-server-through-emby-connect-solved.4008/]]

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!
# 3. PTS YouTube

<p align="center">
<a href="https://youtu.be/Qu1D-UDj6io" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-emby.png" width="600"/>
</p>

# 4. Configuration

## i. Wizard Setup

The user will be presented with a language selection. Set a language and select [NEXT].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-config1.png" width="600"/>
</p>

The user must set a username. Type a username and link an Emby account (optional); then select [NEXT].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-config2.png" width="600"/>
</p>

## ii. Setting Your Media Libraries

In general, this part is simple to setup. General paths used are:

* ```/mnt/unionfs/tv```
* ```/mnt/unionfs/movies```

Just keep in mind that other paths can be used. To make it simple, you can type the path in directly!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-config3.png" width="600"/>
</p>

For the additional selections within, it's self explanatory. DO NOT turn on the chapter selections! This will tax your server and increase API calls if utilize GSuite!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-config5.png" width="600"/>
</p>

## iii. Additional User Generation

Emby enables the Administrator to invite users through invitation or through the creation of a manual account.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/emby-config6.png" width="600"/>
</p>

### Manual Process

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

Nothing yet, pending an additional setting add-on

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

Emby is a great alternative media streamer compared to [[Plex]]!
