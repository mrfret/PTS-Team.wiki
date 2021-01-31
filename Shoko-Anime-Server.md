<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/KmjNRQd.jpg" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Login Information](#3-login-information)
4. [Summary](#4-summary)

----
# 1. Intro

## Shoko Server

Shoko server is the core component of the Shoko suite and with it's client-server architecture which allows any program or plugin to access Shoko. You'll have access to your entire collection locally and over the internet with no additional work outside the initial configuration required.

## What Is Shoko?

Shoko is an anime cataloging program designed to automate the cataloging of your collection regardless of the size and amount of files you have. Unlike other anime cataloging programs which make you manually add your series or link the files to them, Shoko removes the tedious, time consuming and boring task of having to manually add every file and manually input the file information. You have better things to do with your time like actually watching the series in your collection so let Shoko handle all the heavy lifting.

## Plex

Plugins are available for Plex on the [Downloads page](https://shokoanime.com/downloads/).

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | shoko:8111| Only for [[Internal App-to-App Communication]]
https | shoko.domain.com | [[Traefik]] must be Deployed; Remote Servers
http† | domain.com:8111| Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8111| Ideal Only for Local Servers

Internal | External
--- | ---
8111 | 8111

_†If you are using the Shoko Anime Desktop Client, port 8111 must be open._

_** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!_

# 3. Login Information

The initial login information is set as follows:

Username | Password
--- | ---
Default | (blank)


# 4. Summary

## Learn More About Shoko

[http://shokoanime.com/](http://shokoanime.com/)

## Learn More About Shoko Server

[http://shokoanime.com/shoko-server/](http://shokoanime.com/shoko-server/)
