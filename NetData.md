
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-netdata.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
1. [YouTube](#2-youtube)
1. [Application Access](#3-application-access)
1. [Summary](#4-summary)

----
# 1. Intro

Netdata is an extremely useful program in that it will provide the server owner an immense amount of information. Depending on amount of resources the server owner has, Netdata will assist by providing information on where the server container certain choke points. Most of the choke point can easily be identified by hard-drive usage, bandwidth limitations, ram utilization, and much more!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-netdata.png" width="150"/>
</p>

# 2. YouTube

<p align="center">
<a href="https://www.youtube.com/watch?v=Ty1yvYSCQdI"><img src="https://PGBlitz.com//wikipics/netdata.png" width="500"/></p>
<p align="center"><b>PTS Netdata Video</b></p>

# 3. Application Access

Protocol | Address | Notes
--- | --- | ---
traefik** | netdata:19999 | Only for [[Internal App-to-App Communication]]
https | netdata.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:19999 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:19999 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!

# 4. Summary

Netdata is a great asset to utilize. Be aware that Netdata has 0 built-in protections. Utilizing Netdata on a local network is fine, but if running Netdata on a remote server; the server owner needs to deploy [[PTS Shield]] to protect the program.
