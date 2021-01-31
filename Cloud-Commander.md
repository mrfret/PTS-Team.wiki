

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-cloudcmd.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [PTS YouTube](#3-PTS-youtube)
4. [Case Use](#4-case-use)
5. [Summary](#2-conclusion)

----
# 1. Intro

Cloud Commander is an a quick an efficient way to access your files through the use of a browser.  Not only does Cloud Commander assist you with file management, but a user is can upload, download, rename files, and even run terminal commands!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/cloudcmd-logo.png" width="400"/>
</p>

Case in point, Cloud Commander was originally utilized for PTS's Legacy Super Transfer2, but now serves as an additional application to assist you in the use of your server!

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | cloudcmd:7999 | Only for [[Internal App-to-App Communication]]
https | cloudcmd.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:7999 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:7999 | Ideal Only for Local Servers

** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!



# 3. PTS YouTube

<p align="center">
<a href="https://www.youtube.com/watch?v=VF-8J6m40ZY&t" target="_blank"><img src="https://PGBlitz.com//wikipics/youtube-cloud-commander.png" width="600"/>
</p>

# 4. Case Use

Cloud Commander has several useful features that are highlighted in the video above.

* User is able to execute shell commands as though on the server
* Password features
* Can download and upload files, including drag and drop in the browser
* Zip and Extract files from within
* Read text files directly
* Access your server from anywhere!

1. **The host server is mounted in the directory "SERVER"**
1. If you want to move/delete/work with files on the host (i.e. NOT just those inside the Docker container) then first enter the "SERVER" directory. There you can go to the /mnt directory on the server for most of you locally or remotely stored files.


<p align="center">
<a href="https://www.youtube.com/watch?v=VF-8J6m40ZY&t" target="_blank"><img src="https://PGBlitz.com//wikipics/cloudcmd-snapshot.png" width="400"/>
</p>

# 5. Summary

Cloud Commander is an exceeding well, put together, and useful program.  A great tool for deployment for any server operational needs.  To some extent, it could eliminate the use of [[NextCloud]] and similar programs due to it's accessibility!
