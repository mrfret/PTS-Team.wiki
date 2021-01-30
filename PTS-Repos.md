
_**Table of Contents**_

1. [Intro](#1-Intro)
2. [Use case](#3-Use-case)


## 1. Intro
If you are already running PTS, you are able to use the [GCE - Setup](https://github.com/mrfret/PTS-Team/wiki/GCE-automated-deployment) in order to quickly and automatically deploy a virtual machine on the google cloud platform. This reduces the amount of steps required and simplifies the setup for those who are not familiar with setting up enterprise grade virtual machines. Once the virtual machine is created you can install PTS on it, and it will take care of most of the setup, such as mounting and configuring an NVME drive. You can then use [PTS-Vault](https://github.com/mrfret/PTS-Team/wiki/PTS-Vault---Data-Storage) to restore your programs to run on the machine.


## 2. Use Case

Using the google cloud platform allows you to create a extremely powerful virtual machine for free using the $300 trial credits. Once the trial is done, Google automatically pauses all your virtual machines and will not charge you until you upgrade to a paid account. According to [This Article](https://cloud.google.com/blog/products/gcp/5-steps-to-better-gcp-network-performance?hl=ml) these virtual machines can reach network speeds of up to 16gbps.

You can also utilize up to 16 cores / 32 GB Ram  and 4 NVME drives while still using the free credits. These speeds are ideal for a large usenet que that is constantly downloading at the fastest speed your usenet provider supports while also getting the maximum possible upload speed on Move/Blitz. This is especially ideal for large sonarr/radarr ques and deploying  [traktarr](https://github.com/mrfret/PTS-Team/wiki/Traktarr).

The best part? When your trial credits end you can create a new account and users have had success using the same card on multiple accounts
