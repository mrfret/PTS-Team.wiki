

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-organizr.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Summary](#3-summary)

----
# 1. Intro

Organizr is a web application that builds out all of your services within a single location. Rather than typing each port or subdomain to access your programs, you will be able to utilize everything as a bookmark for all your applications. Organizr utilizes a streamlined interface that will enable you to view all of your programs such as NZBGET, Sonnar, and Radarr. The Organizr Team takes pride in their project and their goal is to makes it easy for yourself, shared friends and family members, and others to utilize your server for simple access control.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-org.png" width="200"/>
</p>

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | organizr:8040 | Only for [[Internal App-to-App Communication]]
https | organizr.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8040 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8040 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!


Access Organizr's [Wiki](https://github.com/causefx/Organizr/wiki)

# 3. Summary
For the homescreen widgets and for the for the "connection check url" on the tabs, use traefik urls:
sonarr:8989
radarr:7878
plex:32400
etc

for the tab url, use your web domain url (FQDN)
https://appname.domain.com
