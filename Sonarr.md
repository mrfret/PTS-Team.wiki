
_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [Library Location](#3-library-location)
1. [General Configuration](#4-general-configuration)
   1. [Media Management](#i-media-management)
   1. [Folder Management / Importing](#ii-folder-management--importing)
   1. [File Management](#iii-file-management)
1. [Configuration /w NewsGroups](#5-configuration---newsgroups)
   1. [General Information](#i-general-information)
   1. [Adding Indexers - No NZBHydra](#ii-adding-indexers---no-nzbhydra-usage)
   1. [Adding Indexers - /w NZBHydra](#iii-adding-indexers---w-nzbhydra)
   1. [Setting up the Downloader](#iv-setting-up-a-downloader)
   1. [Downloader Settings](#v-downloader-settings)
       1. [Path Mappings](#c-remote-path-mappings)
1. [Configuration /w Torrents](#6-configuration---torrents)
   1. [Setting up Jackett | Indexers](#i-setting-up-jackett--indexers)
   1. [Setting Up a Downloader](#ii-setting-up-a-downloader)
1. [Plex/Emby/Jellyfin autoscan](#7-media-autoscan)
1. [Summary](#8-summary)

----
# 1. Intro

Sonarr is one of the most recognized programs utilized in order to obtain, maintain, and upgrade a user's TV show quality content. Sonarr operates in a hasty and efficient manner and provides a high degree of confidence in organizing and renaming files to be recognized both by [[Plex]] & [[Emby]]. For [[USENet|Usenet or BitTorrent]], Sonarr works both with [[NZBGet]] & [[SABnzbd]].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/wikipics/logo-sonarr.png" width="150"/>
</p>

Sonarr is a PVR for [[USENet|Usenet or BitTorrent]] and [[BitTorrent|Usenet or BitTorrent]] users. It can monitor multiple RSS feeds for new episodes of your favourite shows and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

# 2. Access Information

## a. General Access

Protocol | Address | Notes
--- | --- | ---
traefik** | sonarr:8989 | Only for [[Internal App-to-App Communication]]
https | sonarr.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8989 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8989 | Ideal Only for Local Servers

## b. 3rd Party Connection Tips

* Sonarr to NZBGet, type _nzbget_ in the address (not 127.0.0.1 or the IP)
* Sonarr to SABnzbd, type _sabnzbd_ in the address (not 127.0.0.1 or the IP)

# 3. Library Location
This is where the renamed/organized files are for playing on plex and where sonarr will look for your library.
`/mnt/unionfs/tv`

# 4. General Configuration

**Important!** Ensure you setup the required Downloader Path mappings for hardlinking, super-fast importing to work! [See here](#c-remote-path-mappings)

Start off by ensuring that the advanced view is turned on and is on when making any changes! Certain things will be hidden if you fail to do so!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/wikipics/sonarr-settings2.png" width="150"/>
</p>

Next, select media management. From here, scroll down until you see Episode Naming. Make sure to turn that on. If not, file names will be stored as-is and may complicate the setup with [[Plex]] and/or [[Emby]]

## i. Media Management

### Naming Scheme
```{Series Title} - S{season:00}E{episode:00} - {Episode Title} [{MediaInfo VideoCodec}-{Quality Full} {MediaInfo Audio-}{MediaInfo AudioChannels}]```

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/news/wp-content/uploads/2019/01/sonarr-rename.jpg"/>
</p>

### ii. Folder Management / Importing

**Disable**: Create Empty Folders
**Enable**: Skip Free Space Check
**Enable**: Use hardlinks instead of Copy

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/news/wp-content/uploads/2019/01/sonarr-general-settings.jpg"/>
</p>

## iii. File Management

Turn on advanced settings @ placement #1.  Next, scroll down to file management and [TURN OFF] analyse video files. If left on, it will ring up your API usage for G-Suite and result in slower scans being conducted by Sonarr.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://pgblitz.com/wikipics/sonarr-aoff.png"/>
</p>


# 5. Configuration - NewsGroups

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/eidanyosoy/PTS-Team/wiki/Sonarr#4-general-configuration)

## i. General Information

Note that you setup your indexers in two ways. A user can post their indexers here directly, or setup [[NZBHydra]] which will sort and attempt to utilize the best nzb to download user connect. [[NZBHydra]] is completely optional.

News Group indexer information is generally easy to setup. The great thing about Sonarr is that there is a prebuilt list of indexers to select from (meaning you do not have to discover them on your own). Select the [+] symbol in order to add an indexer.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://camo.githubusercontent.com/93aa68e3f4daacba11298e66de34509620bb6637/68747470733a2f2f7067626c69747a2e636f6d2f77696b69706963732f726164617272342e706e67" width="600"/>
</p>

## ii. Adding Indexers - No NZBHydra Usage

Next, you will see custom and presets. Custom should only be selected if the indexer that's being utilized is not on the preset list. If on the preset list, select it.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/wikipics/radarr6.png" width="300"/>
</p>

After selecting the indexer, the only thing that has to be done is to add the API Key. Indexers provide API keys outright or buried within the settings of their website. Ensure that the key is not known or shared with others. Some indexers may ban the use of your key if excessive IP address is detected.

Warning: NZBGeek even though advertising unlimited usage; they truly are not. If utilizing PlexGuide to search 100's of items daily, NZBGeek will accuse you of scrapping their website. You have been warned!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr7.png" width="300"/>
</p>

Once done, conduct a test to ensure that the Indexer is working. Click save and repeat again if required.

## iii. Adding Indexers - /w NZBHydra

Before proceeding onward, you must have [[NZBHydra]] deployed with at least one working indexer configured. Failing to had have an indexer setup will result in being unable to connect to NZBHydra.

To Setup, go to the Indexers Tab and click the [Custom] button!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr8.png" width="300"/>
</p>

Next, setup the following:

1. Name: Anything You Want (NZBHydra Recommended)
2. URL: ```http://nzbhydra:5076```
3. API: Obtained from [[NZBHydra]]

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr11.png" width="400"/>
</p>

When Finished, select [Save] in the upper right corner.

## iv. Setting Up a Downloader

### a. General Information

It is recommended to have [[NZBGet]] or [[SABnzbd]] deployed before moving on to ensure that connection is working when testing. First, start by selecting download clients and then selecting the [+] symbol. For Google GCE, it is recommended to use [[NZBGet]] due to its ability to keep up with mass downloads!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr12.png" width="500"/>
</p>

You only have two choices primarily to choose from. Select either [[NZBGet]] or [[SABnzbd]] and then follow the instructions below based on your choice.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr13.png" width="250"/>
</p>

### b. Setting up NZBGet

Prior to setting up, ensure to have [[NZBGet]] deployed first!

1. Type in the Name ```nzbget```
2. For the host, type in ```nzbget``` (not localhost or the ip address)
3. Ensure that port is ```6789```
4. Put the username and password of NZBGet (if one was set)
5. Must be ```tv``` (all lowercase)
6. Test the connection
7. Select [Save]

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr15.png" width="600"/>
</p>

Once complete, exit!

### c. Setting up SABnzbd

Prior to setting up, ensure you have [[SABnzbd]] deployed first!

1. Type in the Name ```sabnzbd```
2. For the host, type in ```sabnzbd``` (not localhost or the ip address)
3. Ensure that port is ```8080```
4. Paste your API key from SABnzbd
5. Put the username and password of SABnzbd (if one was set)
6. Must be ```tv``` (all lowercase)
7. Test the connection
8. Select [Save]

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr16.png" width="600"/>
</p>

Once complete, exit!

## v. Downloader settings

### a. Advanced Settings

Ensure that advanced settings are turned on.  You will fail to see the remote mappings if you fail to do so!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr-advanced.png" width="300"/>
</p>

### b. Completed & Failed Download Handling

By default, nothing has to change as shown in the picture below.  The remove options are optional; if you wish to change them.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr17.png" width="400"/>
</p>

### c. Remote Path Mappings

For each downloader you use, you need to setup a "mapping" per downloader. A mapping is required per downloader for hardlinking to work. This is required for the best performance. For more information, read [Sonarr, Radarr, Lidarr Remote Path Mappings](https://github.com/eidanyosoy/PTS-Team/wiki/Remote-Path-Mappings)

| Host        | Remote Path                 |                Local Path |
|-------------|-----------------------------|--------------------------:|
| sabnzbd     | /mnt/downloads/nzb/     |     /mnt/unionfs/nzb/ |
| nzbget      | /mnt/downloads/nzb/      |      /mnt/unionfs/nzb/ |
| qbittorrent | /mnt/downloads/qbittorrent/ | /mnt/unionfs/qbittorrent/ |
| rutorrent   | /mnt/downloads/torrent/   |   /mnt/unionfs/torrent/ |
| deluge      | /mnt/downloads/deluge/      |      /mnt/unionfs/deluge/ |
<p align="center">
<a href="https://i.imgur.com/uOqw9XA.jpg" target="_blank"><img src="https://i.imgur.com/uOqw9XA.jpg"/>
</p>

# 6. Configuration - Torrents

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/eidanyosoy/PTS-Team/wiki/Sonarr#4-general-configuration)

You can set up Sonarr to use all of the indexers set up in Jackett or just a specific one

## i. Setting up Jackett (using all indexers)
* Paste in the following URL: `http://jackett:9117/torznab/all/api`
* Paste in your Jackett API key
* Select Save

## ii. Setting up Jackett (for specific indexer)
* Visit the [[Jackett]] Wiki to obtain the URL & API for the indexer you wish to use within Jackett.
* Paste in the URL, but once you're done; change the address to match http://jackett:9117 as shown below.
* Paste in your API key
* Select Save

<p align="center">
<a href="https://PGBlitz.com/wikipics/sonarr-jack.png" target="_blank"><img src="https://PGBlitz.com//wikipics/sonarr-jack.png"/>
</p>

## iii. Setting Up a Downloader

### a. General Information

It is recommended to have your torrent client deployed prior to configuration!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr12.png" width="500"/>
</p>

Now select a torrent program as shown below.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr25.png" width="600"/>
</p>

#### (1). Setting up RuTorrent

Next, enter the following information!

1. Name: rutorrent
2. Enable: Yes
3. Host: rutorrent
4. Port: 80
5. Url Path: RPC2
6. Username & Password: Add if one applies
7. Category: tv
8. Recent Priority: High | Older Priority: Normal

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr22.png" width="600"/>
</p>

#### (2). Setting up qbittorrent

Next, enter the following information!

1. Name: qbittorrent
2. Enable: Yes
3. Host: qbittorrent
4. Port: 8080
5. Username & Password: Add if one applies
6. Category: tv
7. Recent Priority: High | Older Priority: Normal

#### (3). Setting up deluge

Next, enter the following information!

1. Name: deluge
2. Enable: Yes
3. Host: deluge
4. Port: 8112
5. Username & Password: Add if one applies
6. Category: tv
7. Recent Priority: High | Older Priority: Normal

Once complete, exit!

### b. Downloader Settings

#### (1). Advanced Settings

Ensure that advanced settings are turned on.  You will fail to see the remote mappings if you fail to do so!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr-advanced.png" width="300"/>
</p>

#### (2). Completed & Failed Download Handling

By default, nothing has to change as shown in the picture below.  The remove options are optional; if you wish to change them.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr17.png" width="400"/>
</p>

#### (3). Remote Path Mappings

This step is required. [Click Here](https://github.com/mrfret/PTS-Team/wiki/Remote-Path-Mappings#3-setting-up-via-sonarr) for instructions! Failing to do so will result in things not uploading.

# 7. media autoscan

**we prefer PlexAutoScan, this part, unfortunately, uses too many API requests, and is no longer needed after the implementation of Plex_autoscan.**

[Plex Auto Scan](https://github.com/mrfret/PTS-Team/wiki/Plex-Auto-Scan)

Sonarr V3 (preview) has improved its plex autoscan capabilities. It no longer scans the entire tv directory. This has eliminated the need for third party scripts. For this functionality to work, you need to connect sonarr to plex/emby/jellyfin. You also need to disable library autoscanning inside plex/emby/jellyfin server settings. For plex, you want to keep partial scans enabled. See their wikis for more info. **Note**: If you are using the legacy path `/unionfs` instead of `/mnt/unionfs` for your media, you will have scanning issues until you update your library paths to `/mnt/unionfs`

Settings page: `Sonarr >> Settings >> Connect >> +`

## Plex

```
On Import: Checked
On UPTSrade: Checked
On Rename: Checked
Host: `plex`
Port: `32400`
Use SSL: Unchecked
Update Library: Checked
```

## Emby/Jellyfin

```
On Import: Checked
On UPTSrade: Checked
On Rename: Checked
Host: `emby` or `jellyfin`
Port: `8096`
Use SSL: Unchecked
Send Notifications: Optional
Update Library: Checked
```

# 8. Summary

Sonarr is a very easy program to utilize.  As long as you follow the basic information, any user should be good to go.
