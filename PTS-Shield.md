_**Table of Contents**_

1. [PTS YouTube](#1-PTS-youtube)
1. [Intro](#2-intro)
1. [Initial Actions](#3-initial-actions)
1. [PTS Actions](#4-PTS-actions)
1. [Conclusion](#5-conclusion)

----

## 1. PTS YouTube

<p align="center"><kbd>
<a href="https://youtu.be/X6tIk0iR4Js"><img src="https://github.com/PGBlitz/Assets/blob/master/ycovers/pgshieldv2.png?raw=true" width="600"/></kbd></p>

**NOTE:** Watching the Video will provide the deepest insight in deploying PTSShield!

## 2. Intro

What does it provide you? Protection through Google Authentication by shielding your container/apps from unauthorized users! Unlike PTS's Legacy [[ApPTSuard]], you sign in once and your apps are protected without having to sign in each time... over and over!

PTS Shield utilizes Google's OAuth in conjunction with [[Traefik]] and [Thomseddon's Authentication Project](https://github.com/thomseddon/traefik-forward-auth) - **PLEASE STAR HIS PROJECT**.

**WARNING:* Will need to create another GSuite OAuth Key labeled ```web```

## 3. Initial Actions

### A. Prerequisites

* First, you must have a [Google GSuite Business Account](https://goo.gl/7NR3Da)
* Deployed Traefik and ensure that your Portainer is working @ https://portainer.yourdomain.com

**Note:** If you have sonarr/radarr/etc on a separate server than nzbget/sab/etc, you CANNOT use PTSShield for these apps, it won't work. PTSShield is basically a firewall and requires google authentication. Your apps don't know about and can't handle this "firewall". You have to disable PTSShield for these apps in this case. If your apps are on the same server, use the traefik internal access URL, not your domain!

### B. Next Steps

* Next, visit [Google's Credential Console](https://console.developers.google.com/apis/credentials/oauthclient) and select WEB Application!
   * This is not the same OAuth Key from PTS Blitz (which was --- other)
   * Selecting the wrong version will have you troubleshooting all day!
* Name: Call it whatever you like!
* Authorized Redirects:  Make sure it matches as such https://oauth.yourdomain.com/_oauth
   * If you see a red warning about needing to add the domain to the trusted list, click it and do so!
   * Make sure you hit Enter to actually add it before you save!
* Create: When finished, click the create button.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://plexguide.com/wikipics/pg-sh2.png" width="500"/>
</p>

## 4. PTS Actions

Just notes until snapshots are taken:

* Enter your CLIENT ID and SECRET from above
* Add whitelisted users to access your apps
* Exempt apps that you do not want to be touched by PTS Shield
* Deploy!

**Lesson Learned**
* If you fail to pay attention, you can end up copying the wrong key from another project and you'll wonder why it's not working. It happened to myself; so please pay attention!

## 5. Conclusion

PTS Shield is an awesome tool to provide you simple security powered by Google! Ensure to stop by [Thomseddon's Authentication Project](https://github.com/thomseddon/traefik-forward-auth) and give him a STAR if you like it!
