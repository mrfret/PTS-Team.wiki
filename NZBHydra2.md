

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-organizr.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Summary](#3-summary)

----
# 1. Intro

Hydra2 is a meta-search service for NZB indexers, the "spiritual successor" to NZBmegasearcH, and an evolution of the original application NZBHydra. You can search all your indexers from one place and use it as an indexer source for tools like Sonarr, Radarr or CouchPotato.

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | nzbhydra2:5076 | Only for [[Internal App-to-App Communication]]
https | nzbhydra2.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:5076 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:5076 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

* note when connect nzbget you must use http://nzbget:6789 the http is required

Access NZBHydra2's [Readme](https://github.com/theotherp/nzbhydra2)


# 3. Summary
For the homescreen widgets and for the for the "connection check url" on the tabs, use traefik urls:
sonarr:8989
radarr:7878
plex:32400



for the tab url, use your web domain url (FQDN)
https://appname.domain.com
