# Known Issues & Fixes

This page contains issues, bugs, quirks, issues with dependencies, platform limitations, or third-party behaviour and the workarounds or fixes that work for the pia-qbittorrent container.

---

## **Web UI stops responding when going into the search tab** - v5.2.0 ARM64 only

This is because of an infinite loop causing the webserver to become unresponsive, it will use 100% of 1 CPU core. It will timeout and come back eventually, but you should switch the tab back to torrents, then restart the container.

**Fix**: Switch to latest-ubuntu image

---

## **[ERROR] Unable to start port forwarding - Login failed!**

If the container has been rapidly restarting (more than 20 times in 30 mins), you hit a rate limit with PIA for requesting forwarding ports.

You should fix the issue causing the container to restart, try looking at the docker log before trying the fix.

**Fix**: Stop the container and wait 1 hour for the rate limit to reset, then start the container again.

---

## **Using special character in password** - [Issue #39](https://github.com/j4ym0/pia-qbittorrent-docker/issues/39)

If your password contains special character you may need to use a double backslash `\\` to prevent the character from functioning as a special character in terminal.

This is down to the terminal, shell or OS you are using. Special character are usually $"<=>?; but this will depend on your terminal, shell or OS, so if you are stuck on waiting to connect. Please check you password does not contain any special character or use the auth.conf file.

The best way is to use the [auth.conf](https://github.com/j4ym0/pia-qbittorrent-docker/) file to store your username and password if it contains special characters.

**Fix**: if your password is Pa$$w<>rd? this would become Pa\\$\\$w\\<\\>rd\\? or better use the /auth.conf file.

---

## **Unauthorized when using proxy for WebUI** - [Issue #26](https://github.com/j4ym0/pia-qbittorrent-docker/issues/26)

This can happen when using a proxy to access the WebUI or accessing from a different port to the one configured. 

The issue is a security feature "CSRF Protection" and can be disabled.

**Fix**: Disable CSRF Protection by add `-e CSRFPROTECTION=false` to the launch.

---

## **nft: Protocol not supported** - [Issue #16](https://github.com/j4ym0/pia-qbittorrent-docker/issues/16)

This happens if the host device does not have the package nftables, this is usually is installed with the newer iptables package on newer distros. 

* This is a known issue with Synology NAS as it does not have the package.

**Fix**: Set LEGACY_IPTABLES to true by adding `-e LEGACY_IPTABLES=true` to the launch.

---

## **5.x not deleting files, moves deleted files to .trash-x folder**

qBittrorrent v5.0.0 introduced "Torrent content removing mode", The default option is to move files to the trash folder (if possible). 

Torrent data is moved and not deleted, this option an be change.

**Fix**: Go to Tools -> Options... -> Advanced (tab) and set Torrent content removing mode to delete files permanently. Click save and delete the /downloads/.trash-* folder

---

**Last updated:** May 2026