

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/demo-bitwarden.png" width="500"/>
</p>

* Quick Reference - [http://bitwarden.PTS](http://bitwarden.PTS)
* PTS Application  - Part of the Core Suite


_**Table of Contents**_

1. [Intro](#1-intro)
1. [Access Information](#2-access-information)
1. [PTS YouTube](#3-PTS-youtube)
1. [Configuration](#4-configuration)
   1. [Account](#i-account)
   1. [General Layout](#ii-general-layout)
   1. [Tools and Reports](#iii-tools-and-reports)
   1. [Two Step Authentication](#iv-two-step-authentication)
   1. [Chrome Extension](#v-chrome-extension)
   1. [Miscellaneous settings](#misc-settings-smtp--disable-signup-etc)
   1. [Connecting browser extension, iOS/Android app](#connecting-browser-extension-iosandroid-app)
1. [Summary](#5-summary)

----
# 1. Intro

The easiest and safest way for individuals, teams, and business organizations to store, share, and sync sensitive data. In short, Bitwarden enables users to store and sync their passwords; providing personal control and is free!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-logo.png" width="200"/>
</p>

Bitwarden is 100% open source software. The source code for Bitwarden is hosted on GitHub and everyone is free to review, audit, and contribute to the Bitwarden codebase.

# 2. Access Information

To access the program after deployment, you can reach it via the following methods. Subdomain access is only accessible by setting up [[Traefik]].

_Bitwarden does not work through the use of a port; requires a subdomain._

* https://bitwarden.domain.com
* https://bit.domain.com

# 3. PTS YouTube

<p align="center">
<a href="https://youtu.be/DC2gsUeqjB4" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-youtube.png" width="600"/>
</p>

# 4. Configuration

## i. Account

When utilizing Bitwarden, ensure that [[Traefik]] is established and that the Bitwarden subdomain is working. Bitwarden requires that a user creates an account, which is a simple process. The reason that Bitwarden does not work through the use of a port is (1) bad security and (2) creates a special key that cannot be utilized through unencrypted means.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-step1.png" width="400"/>
</p>

## ii. General Layout

Bitwarden not only provides the ability to save passwords, but noted information including the use of personal credit cards. If adding any financial information; ensure to secure Bitwarden through the use of two step authentication (info listed below)

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-layout.png" width="600"/>
</p>

**Tools:** Provides the user the ability to generate passwords on the spot with certain criteria
**Reports:** A hidden gym that providers the user information if certain utilized passwords are reported to be leaked on the Internet

## iii. Tools and Reports

Bitwarden has some useful tools and reports. Within Bitwarden, select tools and the following menu is shown as demonstrated below.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-tools.png" width="600"/>
</p>

## iv. Two Step Authentication

Bitwarden not only protects a user's passwords, but enables additional security through the use of two form authentication. If enabled, ensure that being able to use the two step authentication is useable and accessible depending on where you live/work.

Simply go to settings > two step login > and select from one of the several options that are provided!

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://PGBlitz.com//wikipics/bitwarden-twostep.png" width="600"/>
</p>

## v. Chrome Extension

Sync data across easily with your chrome browser: [Chrome Extension - Click Here](https://chrome.google.com/webstore/detail/bitwarden-free-password-m/nngceckbapebfimnlniiiahkandclblb?hl=en)

## Misc. settings (SMTP / disable signup etc.)

Log in to [Portainer](https://github.com/mrfret/PTS-Team/wiki/Portainer) and find the container (default name is _bitwarden_), click on the Bitwarden container and **edit/duplicate** the container so you can start editing it. Find **Env **in the tabs. Then make sure to add / edit the following settings:

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/mNMGiMC.png" width="600"/>
</p>

* DOMAIN (default: https://bitwarden.DOMAIN.com)
* SMTP_HOST (default: in-v3.mailjet.com)
* SMTP_FROM (default: no-reply@DOMAIN.com)
* SMTP_PORT (default: 587)
* SMTP_SSL (default: true)
* SMTP_USERNAME (default: GET FROM MAILJET)
* SMTP_PASSWORD (default: GET FROM MAILJET)
* SMTP_FROM_NAME (default: Bitwarden)
* SIGNUPS_ALLOWED = false (this disables further signups - does not affect invited users later in organizations)

Obviously you should change the settings above f.ex. **DOMAIN **to your own domain and check the SMTP server settings. Finally redeploy the image to finalize the settings.

## Connecting browser extension, iOS/Android app

A word of note - if you have problems connecting the extensions this may be due to the PTS' [PTS-Shield](https://github.com/mrfret/PTS-Team/wiki/PTS-Shield) if this is deployed. What happens is the extensions are looking for a valid API response from the server and not Google's Authentication form. Therefore you have to disable the oauth label in the container. Here's how you do it:

Log in to [Portainer](https://github.com/mrfret/PTS-Team/wiki/Portainer) and find the container (default name is _bitwarden_), click on the Bitwarden container and **edit/duplicate** the container so you can start editing it. Find **Labels** in the tabs. Find the one marked in yellow in the picture below and DELETE it. Redeploy the container and all should work.

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/mzzBNmA.png" width="600"/>
</p>

Then proceed like this:
Click the browser extension button top right in Chrome and choose Settings on the main screen (1), fill out your own server address (2) then click save, you may now login using your details (3).
<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/d7Fpqw4.jpg" width="1024"/>


# 5. Summary

Bitwarden is a great program to utilize to store and maintain your information for free. If you have any questions, please visit our forums at https://PTS
