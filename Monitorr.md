

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-monitorr.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Summary](#2-summary)
3. [Set-up](#3-set-up)

----
# 1. Intro

## _Monitorr_ is a webfront to live display the status of any webapp or service

Access:  https://monitorr.domain.com – http://domain.com:8112 – http://ipv4:8099
Additional Traefik Subdomains:  None

# 2. Summary

Desktop web interface:
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/wzcmGFY.png" width="720"/>
</p>

Mobile web interface:
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/JLANkme.jpg" height="640"/>
</p>




# 3. Set-up

<p>a.  Browse to https://monitorr.domain.com/ You will see a warning stating "Data directory NOT detected. Proceed to Monitorr Settings and establish it."</p>
<img src="https://camo.githubusercontent.com/4c0efdb48e174b366d0ec03d43cd3a5dcfb125c0/68747470733a2f2f692e696d6775722e636f6d2f3237466c5633552e706e67" width="50%" data-canonical-src="https://i.imgur.com/27FlV3U.png">
<p>b.  Click on "Monitorr Settings" which will direct you to the NEW Monitorr settings page. This page can also be accessed via the root installation https://monitorr.domain.com/settings.php</p>
<img src="https://camo.githubusercontent.com/74ae70a67cba5edc55ba092960ae89ba9fc21f9a/68747470733a2f2f692e696d6775722e636f6d2f4b43504d7070552e706e67" width="50%" data-canonical-src="https://i.imgur.com/KCPMppU.png">
<p>c.  Click on "Monitorr Registration" which will direct you to the registration page. This page can also be accessed at https://monitorr.domain.com/assets/config/_installation/_register.php</p>
<img src="https://camo.githubusercontent.com/7e81a59a2190857157628348cbee57a0b8261309/68747470733a2f2f692e696d6775722e636f6d2f43764356354e6a2e706e67" width="50%" data-canonical-src="https://i.imgur.com/CvCV5Nj.png">
<p>d.  The registration process will perform the following actions:</p>
<ul>
<li>
<p><strong>Establish a data directory</strong> which will contain three json files with your custom settings, and a user database file  which provides authentication for changing settings via the UI.</p>
</li>
<li>
<p><strong>Create a data directory definition file</strong> in the Monitorr installation directory which defines where your data directory is established on the webserver (\assets\data\datadir.json).</p>
</li>
<li>
<p><strong>Copy the three default json settings files</strong> from the local Monitorr repository to the established data directory.</p>
</li>
<li>
<p><strong>Create a sqlite user database file</strong> in the established data directory.</p>
</li>
<li>
<p><strong>Create a user</strong>.</p>
</li>
</ul>
<p><em>NOTE: The above actions must complete successfully and in succession in order for Monitorr to function properly.</em></p>
<p>e.  Establish the data directory by inserting an ABSOLUTE path on the server and click "create".</p>
