

<p align="center">
<a href="https://github.com/mrfret/PTS-Team/wiki/" target="_blank"><img src="https://i.imgur.com/d2bQayq.png" width="500"/>
</p>

_**Table of Contents**_

1. [Intro](#1-intro)
2. [Access Information](#2-access-information)
3. [Login Information](#3-login-information)
4. [Summary](#4-summary)

----
# 1. Intro

MariaDB is designed as a drop-in replacement of MySQL® with more features, new storage engines, fewer bugs, and better performance.

# 2. Access Information

Protocol | Address | Notes
--- | --- | ---
traefik** | mariadb:6603 | Only for [[Internal App-to-App Communication]]
https† | mariadb.domain.com | [[Traefik]] must be Deployed; Remote Servers
http | domain.com:6603 | Poor Security Practice - Stop with [[PTS Port Guard]]
http | ipv4:6603 | Ideal Only for Local Servers

Internal | External
--- | ---
3306 | 6603

_†Requires oauth to be disabled. Exposing the database directly to the internet is rarely required. It's better to use an SSH tunnel to the host and connect locally._

_** Ideal for Apps to communicate between with one another. [[Click Here|Internal App-to-App Communication]] for more info!_

# 3. Login Information

The initial login information is set as follows:

Username | Password
--- | ---
root | plexguide

This should be changed for security reasons. This can be done via the terminal command `docker exec -it [container] mysql [database] -uroot -p`

For example:

`docker exec -it mariadb mysql mysql -uroot -pplexguide`

`FLUSH PRIVILEGES;`

`SET PASSWORD FOR 'root'@'localhost' = PASSWORD('new_password');`

`quit`

# 4. Summary

The MariaDB container is solely a database on its own but can be used by other containers or applications which require a MySQL/MariaDB instance.
