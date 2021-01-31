
----

_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#3-PTS-youtube)
1. [Library Location](#4-library-location)
1. [General Configuration](#5-general-configuration)
   1. [Media Management](#i-media-management)
   1. [Folder Management / Importing](#ii-folder-management--importing)
   1. [File Management](#iii-file-management)
   1. [Bulk import movies into Radarr for the lazy-man](#iv-bulk-import-movies-into-radarr-for-the-lazy-man)
1. [Configuration /w NewsGroups](#6-configuration---newsgroups)
   1. [General Information](#i-general-information)
   1. [Adding Indexers - No NZBHydra](#ii-adding-indexers---no-nzbhydra-usage)
   1. [Adding Indexers - /w NZBHydra](#iii-adding-indexers---w-nzbhydra)
   1. [Setting up the Downloader](#iv-setting-up-a-downloader)
   1. [Downloader Settings](#v-downloader-settings)
       1. [Path Mappings](#c-remote-path-mappings)
1. [Configuration /w Torrents](#7-configuration---torrents)
   1. [Setting up Jackett | Indexers](#i-setting-up-jackett--indexers)
   1. [Setting Up a Downloader](#ii-setting-up-a-downloader)
1. [Plex/Emby/Jellyfin autoscan](#8-media-autoscan)
1. [Summary](#9-summary)

----
# 1. Intro

Radarr is one of the most recognized programs utilized in order to obtain, maintain, and uPTSrade a user's movie quality content. Radarr operates in a hasty and efficient manner and provides a high degree of confidence in organizing and renaming files to be recongized both by [[Plex]] & [[Emby]]. For [[USENet|Usenet or BitTorrent]], Radarr works both with [[NZBGET]] & [[SABNZBD]].

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/logo-radarr.png" width="150"/>
</p>

Radarr is a PVR for [[USENet|Usenet or BitTorrent]] and [[BitTorrent|Usenet or BitTorrent]] users. It can monitor multiple RSS feeds for new movies and will grab, sort and rename them. It can also be configured to automatically uPTSrade the quality of files already downloaded when a better quality format becomes available.

# 2. Access Information

## i. General Access

Protocol | Address | Notes
--- | --- | ---
traefik** | radarr4k:7878 | Only for [[Internal App-to-App Communication]]
https | radarr.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:7874 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:7874 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 3. PTS YouTube

<p align="center">
<a href="https://youtu.be/7RXMKQeQbqM" target="_blank"><img src="https://PGBlitz.com/wikipics/youtube-radarr.png" width="600"/>
</p>

# 4. Library Location
This is where the renamed/organized files are for playing on plex and where radarr will look your library.
`/mnt/unionfs/4kmovies`

# 5. General Configuration

**Important!** Ensure you setup the required Downloader Path mappings for hardlinking, super fast importing to work! [See here](#c-remote-path-mappings)

Start off by ensuring that the advanced view is turned on and is on when making any changes! Certain things will be hidden if you fail to do so!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr-advanced.png" width="300"/>
</p>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr27.png" width="600"/>
</p>

Next, select media management. From here, scroll down until you see Episode Naming. Make sure to turn that on. If not, file names will be stored as is and may complicate the setup with [[Plex]] and/or [[Emby]]

## i. Media Management

1. Rename Movies: Yes
2. Colon Replacement Format: Yes
3. Standard Move Format: Optional - Copy & Paste Below

```{Movie Title} ({Release Year}) [{MediaInfo VideoCodec}-{Quality Full} {MediaInfo Audio-}{MediaInfo AudioChannels}]```

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr1.png" width="600"/>
</p>

## ii. Folder Management / Importing

**Disable**: Create Empty Folders
**Enable**: Skip Free Space Check
**Enable**: Use hardlinks instead of Copy

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr2.png" width="400"/>
</p>

## iii. File Management

Next, scroll down to file management and [TURN OFF] analyse video files. If left on, it will ring up the API usage for G-Suite and result in slower scans being conducted by Radarr.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr3.png" width="400"/>
</p>

After making the following changes, it's recommend to save the changes before moving on to anything else.

## iv. Bulk import movies into Radarr for the lazy-man

I wrote this quickly in response to issue: [Radarr/#2273](https://github.com/Radarr/Radarr/issues/2273)

If you're like me and trying to import thousands of pre-downloaded movies (around 4,000+ movies) into Radarr, you're not going to want to click through the web-ui manually and add them all...

Here's a quick javascript hack you can run in your browser's developer tools (i.e. Chrome DevTools Console), then go grab a beer:

**NB ONLY TESTED ON:** *Radarr Ver. 0.2.0.1120*

```javascript

function addMovies() {
    var rowCount = $('#x-movies-bulk >table >tbody >tr').length;
    if(rowCount => 10) {
        $('#x-movies-bulk > table > thead > tr > th.select-all-header-cell.renderable > input[type="checkbox"]').trigger('click');
        $('#x-toolbar > div > div.page-toolbar.pull-left.pull-none-xs.x-toolbar-left > div > div > div').trigger('click');

        setTimeout(function(){
            // Go to the next page...
            $('#x-movies-bulk-pager > div > ul > li:nth-child(4) > i').trigger('click');
        }, 1000 * 15);

    }
}

addMovies();
setInterval(addMovies, 1000 * 30)
```

> Be sure to leave the default "list size" to 15 (the smallest) -- The script will just select all the select boxes, click add selected, wait a few moments, and repeat until you're done...

-----------------------------------------------------------------------

Screenshot:

![Alt text](https://raw.githubusercontent.com/ultimate-pms/ultimate-media-server-core/master/scripts/screenshots/radarr_bulk-import-movies-hack.gif?raw=true)

credits goes to [ultimate-pms/ultimate-media-server-core](https://github.com/ultimate-pms/ultimate-media-server-core/blob/master/scripts/radarr/radarr_bulk-import-movies-hack.md#bulk-import-movies-into-radarr-for-the-lazy-man)

# 6. Configuration - NewsGroups

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/eidanyosoy/PTS-Team/wiki/Radarr#4-general-configuration)

## i. General Information

Note that you setup your indexers in two ways. A user can post their indexers here directly, or setup [[NZBHydra]] which will sort and attempt to utlize the best nzb to download user connect. [[NZBHydra]] is completely optional.

News Group indexer information is generally easy to setup. The great thing about Radarr is that there is prebuilt list of indexers to select from (meaning you do not have to discover them on your own). Select the [+] symbol in order to add an indexer.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr4.png" width="600"/>
</p>

## ii. Adding Indexers - No NZBHydra Usage

Next, you will see custom and presets. Custom should only be selected if the indexer that's being utilized is not on the preset list. If on the preset list, select it.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr6.png" width="300"/>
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

It is recommended to have [[NZBGET]] or [[SABNZBD]] deployed before moving on to ensure that connection is working when testing. First, start by selecting download clients and then selecting the [+] symbol. For Google GCE, it is recommended to use [[NZBGET]] due to it's ability to keep up with mass downloads!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr12.png" width="500"/>
</p>

You only have two choices primarily to choose from. Select either [[NZBGET]] or [[SABNZBD]] and then follow the instructions below based on your choice.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr13.png" width="250"/>
</p>

### b. Setting up NZBGET

Prior to setting up, ensure to have [[NZBGET]] deployed first!

1. Type in the Name ```nzbget```
2. For the host, type in ```nzbget``` (not localhost or the IP address)
3. Ensure that port is ```6789```
4. Put the username and password of NZBGET (if one was set)
5. Must be ```movies``` (all lowercase)
6. Test the connection
7. Select [Save]

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com/wikipics/radarr15.png" width="600"/>
</p>

Once complete, exit!

### c. Setting up SABNZBD

Prior to setting up, ensure to have [[SABNZBD]] deployed first!

1. Type in the Name ```sabnzbd```
2. For the host, type in ```sabnzbd``` (not localhost or the IP address)
3. Ensure that port is ```8080```
4. Paste your API key from SABNZBD
5. Put the username and password of NZBGET (if one was set)
6. Must be ```movies``` (all lowercase)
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

# 7. Configuration - Torrents

NOTE: Ensure that you followed the steps in [Step 4 - General Configuration First](https://github.com/eidanyosoy/PTS-Team/wiki/Radarr#4-general-configuration)

You can set up Radarr to use all of the indexers set up in Jackett or just a specific one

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
<a href="https://PGBlitz.com//wikipics/sonarr-jack.png" target="_blank"><img src="https://PGBlitz.com/wikipics/sonarr-jack.png"/>
</p>

## ii. Setting Up a Downloader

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
7. Category: movies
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
6. Category: movies
7. Recent Priority: High | Older Priority: Normal

#### (3). Setting up deluge

Next, enter the following information!

1. Name: deluge
2. Enable: Yes
3. Host: deluge
4. Port: 8112
5. Username & Password: Add if one applies
6. Category: movies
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
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/radarr17.png" width="400"/>
</p>

#### (3). Remote Path Mappings

This step is required. [Click Here](https://github.com/mrfret/PTS-Team/wiki/Remote-Path-Mappings#3-setting-up-via-radarr) for instructions! Failing to do so will result in things not uploading.

# 8. media autoscan

**we prefer PlexAutoScan, this part, unfortunately, uses too many API requests, and is no longer needed after the implementation of Plex_autoscan.**

[Plex Auto Scan](https://github.com/mrfret/PTS-Team/wiki/Plex-Auto-Scan)

______
Radarr has improved its plex autoscan capabilities. It no longer scans the entire movie directory. This has eliminated the need for third party scripts. For this functionality to work, you need to connect sonarr to plex/emby/jellyfin. You also need to disable library autoscanning inside plex/emby/jellyfin server settings. For plex, you want to keep partial scans enabled. See their wikis for more info. **Note**: If you are using the legacy path `/unionfs` instead of `/mnt/unionfs` for your media, you will have scanning issues until you update your library paths to `/mnt/unionfs`

Settings page: `Radarr >> Settings >> Connect >> +`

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

# 9. Summary

Radarr is a very easy program to utilize.  As long as you follow the basic information, any user should be good to go.
