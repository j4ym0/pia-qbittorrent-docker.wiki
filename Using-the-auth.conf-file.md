# Why use auth.conf file

If your password uses special characters like $"<=>?; then use the `auth.conf` to store your credentials as using them in shell may cause issues connecting and loading the container.

Entering usernames or passwords directly into the terminal can expose them in your shell history, system logs, and Docker. Since these logs may be accessible to others, this practice can poses a security risk.

A more secure alternative is storing credentials in an `auth.conf` file. This method provides better control over access through file permissions, ownership, and groups. Also updating your credentials becomes simpler, instead of stopping and recreating a container with new environment variables, you can just modify the `auth.conf` file and restart the container. This approach reduces the risk of accidental exposure and streamlines credential management.

# Creating the file

Create a simple text file with 2 lines. The first line just your PIA username and the second line your password.

```bash
PXXXXXXXX
Pa$$W<>rd
```

Always remember to secure the file with owner and permissions. Choose your permissions carefully but as an example. <br>
`sudo chmod 400 /My/auth.conf` # only the owner can reed the file<br>
`sudo chown 700:700 /My/auth.conf` # set the owner and group to the same as the pia-qbittorrent container user<br>

# Attaching the file to the container

To attach the file to the container use `-v /My/auth.conf:/auth.conf`. The `-e USER` and `-e PASSWORD` environment variables will be ignored when the /auth.conf file is present so these should be removed.

```bash
docker run -d --init --name=pia --restart unless-stopped --cap-add=NET_ADMIN
-v /My/Downloads/Folder/:/downloads -v /qBittorrent/config/:/config \
-v /My/auth.conf:/auth.conf -p 8888:8888 -e REGION="Netherlands" \
j4ym0/pia-qbittorrent
```
