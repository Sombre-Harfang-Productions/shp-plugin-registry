# SHP libraries server (VPS)

Reference copy of what runs on the VPS for `https://shp-libraries.gabtech.ca`. The live files are on the server; keep this folder in sync when you change them.

| File here | Lives on the VPS at |
|---|---|
| `shp-publish-library` | `/usr/local/bin/shp-publish-library` (root, 755) |
| `nginx.conf` | `/opt/apps/shp-libraries/nginx.conf` |
| `docker-compose.snippet.yml` | appended to `/opt/apps/docker-compose.override.yml` (service `shp-libraries`, behind Traefik) |
| — (not in git) | `/opt/apps/shp-libraries/shp.htpasswd` — user `shp`, the band's password |

Data: `/srv/shp-libraries/upload/<slug>/` (publisher syncs here), `/srv/shp-libraries/public/<slug>/` (served; swapped in atomically by `shp-publish-library`), `/srv/shp-libraries/.cache/` (hash cache). All owned by the `shp-publish` Linux user (SSH key only, port 2222).

## Admin tasks (as `ubuntu` on the VPS)

Add a publisher's SSH public key:

```bash
echo 'ssh-ed25519 AAAA… name' | sudo tee -a /home/shp-publish/.ssh/authorized_keys
```

Change the band password (members then update it in the manager's Settings):

```bash
echo "shp:$(openssl passwd -apr1 'NEW-PASSWORD')" | sudo tee /opt/apps/shp-libraries/shp.htpasswd && sudo docker restart shp-libraries
```
