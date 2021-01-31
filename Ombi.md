
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-ombi.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Summary](#3-summary)

----
# 1. Intro

Ombi is a self-hosted web application that automatically gives your shared Plex or Emby users the ability to request content by themselves! Ombi can be linked to multiple TV Show and Movie DVR tools to create a seamless end-to-end experience for your users.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-ombi.png" width="150"/>
</p>

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | ombi:3579 | Only for [[Internal App-to-App Communication]]
https | ombi.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:3579 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:3579 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 3. Summary

Connect apps:
```
sonarr:8989
radarr:7878
plex:32400
```
