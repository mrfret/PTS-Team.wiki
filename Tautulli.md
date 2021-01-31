<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/preview-tautulli.png" width="500"/>
</p>
_**Table of Contents**_

1. [Intro](#1-intro)
1. [PTS YouTube](#2-PTS-youtube)
1. [Access Information](#3-access-information)
1. [Initial Configuration](#4-initial-configuration)
1. [Helpful scripts](#5-helpful-scripts)
   1. [Stop transcoding by rule](#prevent-transcoding-at-all-or-in-specific-cases)
1. [Tautulli Remote App](#6-tautulli-remote-app)
1. [Summary](#7-summary)

----
# 1. Intro

Tautulli is a great way to gather information on how your Plex Server is being utilized, what users are playing, and enabling certain notifications and access controls for your users. With [[Plex's|Plex]] new ability to graph user bandwidth and info, Tautulli may not require deployment unless specific capabilities enhance your server. Tautulli for legacy users was known as PlexPy in the past.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/logo-tautulli.png" width="150"/>
</p>

# 2. PTS YouTube

NOT RECORDED YET

# 3. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | tautulli:8181 | Only for [[Internal App-to-App Communication]]
https | tautulli.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:8181 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:8181 | Ideal Only for Local Servers

**Additional Subdomains:** plexpy.domain.com

# 4. Initial Configuration

Default User: plex
Default Pass: guide
Click <kbd class="platform-all">Sign In</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step0.png" width="400"/>
</p>

----

Next, the following image should load as seen below. Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step1.png" width="400"/>
</p>

----

1. Sign into Plex! Click <kbd class="platform-all">Sign in with Plex</kb>
1. When done, Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step2.png" width="400"/>
</p>

----

1. Select a Server
1. Select a Port (leave this alone; unless required to change)
1. Click <kbd class="platform-all">Verify</kbd> to ensure that Tautulli connects to the [[Plex]] Server
1. When done, Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step3.png" width="400"/>
</p>

----

1. Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step4.png" width="400"/>
</p>

----

1. Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step5.png" width="400"/>
</p>

----

1. Click <kbd class="platform-all">Next</kbd>

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/tautulli-step6.png" width="400"/>
</p>

That's it!

# 5. Helpful scripts

## Prevent Transcoding (at all, or in specific cases)

<p>You can use Tautulli to automatically prevent transcoding, either by resolution, by bit depth (i.e. stop HDR/10-bit files from being transcoded) or just at all. Why would you want this? If your server isn't powerful enough to do transcoding at all, but the users don't know enough to force direct play, then this will stop the stream and provide a pop-up message explaining the reason. Maybe your server can do transcoding, but not for 4K. Or maybe it can even do 4K, but Plex right now can't transcode HDR to HDR. So if you have a 4K or even 1080P video in HDR/10bit color and it has to transcode, it will only be in SDR. The tonemapping in Plex (and Emby/Jellyfin) - for now - is based on an FFMPTS version that doesn't support HDR->HDR transcode, so it looks all washed out.</p>

* Confirm in Portainer that the host directory "/opt/appdata/tautulli/scripts" is mounted to "/scripts" in the Docker container (that is the default setting, so it should be already.)
* From the host (SSH) enter the following code (slightly modified from [https://github.com/Cloudbox/Community/wiki/Tautulli-Custom-Scripts](https://github.com/Cloudbox/Community/wiki/Tautulli-Custom-Scripts)):
  * `cd /opt/appdata/tautulli/scripts`
  * `sudo curl -O https://raw.githubusercontent.com/blacktwin/JBOPS/master/killstream/kill_stream.py`
  * `sudo chown root:root kill_stream.py #not really necessary if running as root`
  * `sudo chmod a+x kill_stream.py`
    * _Note that the file size is actually ~20K, not 9K as listed on the github page._

<p>Follow the instructions below:</p>

* Configure Tautulli Notification Agent
  * Enter Tautulli settings and find the **Notification Agents** link on the left side menu.
  * Click **Add a new notification agent** and scroll down to **Script** in the selection dialog.
  * **Configuration panel**
    * Enter `/scripts` in the script folder and exit the text input field.
    * Select the script named `./kill_stream.py` in the Script File drop-down.
    * Enter `Terminate 4K transcodes` or something of your own choice in the description field.
  * **Triggers panel**
    * Put a checkmark in `Playback Start` and `Transcode Decision Change`
  * **Conditions panel**
    * Condition {1}: `Video Decision` - `is` - `transcode` (you'll have to manually type in the transcode variable)
    * Add a new Condition (use the + symbol)
    * Condition {2}: `Video Resolution` - `is` - `4K` (if you want it to prevent ANY transcoding of 4K video)
      * (Alternatively, if you only want to stop HDR/10 bit transcode, since even if your CPU/GPU can support 4K transcoding it will always be transcoded to SDR and look like garbage) : `Video Bit Depth` - `is` - `10`
  * **Arguments panel**
    * Under Playback Start enter the following: `--jbop stream --username {username} --sessionId {session_id} --killMessage 'Transcoding is not allowed from the 4K libraries.'`
      * Note the "killMessage" part can be whatever text you want to pop-up when the transcode is stopped. For example, I changed mine to `--jbop stream --username {username} --sessionId {session_id} --killMessage 'This is an HDR/10-bit color video. Transcoding will make the colors look washed out and bad. Please set your player to play at the original resolution.'`
    * Under Transcode Decision Change enter the following: `--jbop stream --username {username} --sessionId {session_id} --killMessage 'Transcoding is not allowed from the 4K libraries.'`
  * Click the Save button to save the new notification agent. You can test the agent by attempting to play a 4K movie through the Plex web app and downgrade the quality to 2Mbit (or whatever will break the rule you set). It will be transcoding for about 5-10 seconds, after which you should get the stream kill message.

This is an example of the pop-up your users will see if Tautulli stops the transcode:
<img src="https://imgur.com/q3i8BTx.png" width="500"/>

# 6. Tautulli Remote App
Important note: If you use **Google Authentication** for Tautulli access, the Tautulli Remote App will **NOT** work.

You must disable Google Authentication for Tautulli. Recommend setting a username and password in the Tautulli settings `Web Interface` tab under `Authentication` and also checking the `Allow Plex Admin` box. This will allow you login using your Plex authentication as the Tautulli administrator.

# 7. Summary

Tautulli is simple to use, but has many options. If you require more information, please visit the [Tautulli Wiki](https://github.com/Tautulli/Tautulli-Wiki/wiki/Installation)
