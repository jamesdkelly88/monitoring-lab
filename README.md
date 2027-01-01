# monitoring-lab

Homelab monitoring configuration using `doco-cd` and `renovate`, with automated discovery

## Diagram

```mermaid
flowchart TD
    bws["Bitwarden Secrets Manager"]
    d["doco-cd"]
    r["Renovate"]
    a["Apps"]
    c["Caddy Reverse Proxy"]
    gh["Github"]
    u["User"]
    g["Gatus"]
    n["Apprise"]
    sl["Slack"]

    d -- Get Secrets --> bws
    d -- Poll For Changes --> gh
    u --> c --> a
    r -- Pull Request --> gh
    d -- Discover and deploy --> a
    d -- Trigger --> n -- Notify --> sl --> u
    g -- Monitor --> a
    d -- Discover and deploy --> g
    d -- Discover and deploy --> c
    g -- Alert --> sl



```

## Deployment

```sh
sudo mkdir -p /opt/doco-cd
cd /opt/doco-cd
sudo touch bws-access-token
sudo chmod 600 bws-access-token
< set the value of the token file>
sudo wget https://raw.githubusercontent.com/jamesdkelly88/monitoring-lab/refs/heads/main/doco-cd/docker-compose.yml -O docker-compose.yml
docker compose up -d
```

### Test secret

```sh
docker exec -it test sh
echo $TEST
```

### Adding a new app

- Create a new folder in `apps`
- Create a `docker-compose.yml` file in the folder
- Define services and secrets (using `${SECRET_NAME}` syntax)
- Create a `.env` file containing the necessary secrets
- Run `docker compose --env-file .env up -d` to test the definition
- Update the port mapping list below
- Commit changes to the repository for `doco-cd` to deploy automatically to hosts
- Run `docker compose down -v` to remove the app (including any volumes)

### Port mappings

| Host port | Stack | Usage | Protocol |
| --- | --- | --- | --- |
| 8080 | Dozzle | WebUI | HTTP |
| 8840 | WatchYourLAN | WebUI | HTTP |
| 8888 | Gatus | WebUI | HTTP |
| 20211 | NetAlertX | WebUI | HTTP |
<!-- | 5044 | Graylog | ? | ? |
| 5140 | Graylog | ? | TCP/UDP |
| 9000 | Graylog | Web UI | HTTP | 
| 9443 | Portainer | Web UI | HTTPS |
| 12201 | Graylog | ? | ? |
| 13301 | Graylog | ? | ? | 
| 13302 | Graylog | ? | ? | -->

### Minimal Host

I'm using Alpine Linux as the host for this deployment, because it is very small and lightweight (and my monitoring hardware is an old Dell ThinClient with a 32GB SSD module in).

### Install and enable Docker

```sh
apk add docker docker-compose
apk addgroup <user> docker
nano /etc/rc.conf # uncomment rc_cgroup_mode="unified"
rc-update add cgroups
rc-update add docker boot
reboot
```

### Mount USB for data storage

- Partition the USB as ext4 with label `data`
- `mkdir /data`
- `chown root:docker /data`
- `echo "LABEL=data /data ext4 rw,user,nofail 0 0" >> /etc/fstab`
- `mount -a`
- `sudo service docker stop`
- `sudo mkdir /etc/docker`
- `sudo nano /etc/docker/daemon.json`:
```json
{
  "data-root": "/data/docker"
}
```
- `sudo mv /var/lib/docker /data`
- `sudo service docker start`

## Slack

(Configuration done with personal email)

- Create Channel for application
- Visit [Slack API config](https://api.slack.com/apps)
  - Create App - MonitorBot
  - Set Features/Incoming Webhooks to `On`
  - Add new webhook for the channel
  - Copy the webhook url

## Tools

### Dozzle

Docker log monitoring

### Gatus

Status monitor (HTTP, DNS, Ping, certificates, TCP etc) with alerting to Slack

### Graylog

TBC

### NetAlertX

- Open web UI and update configuration
    - set password if required
    - set cidr range and interface for SCAN_SUBNETS
    - TODO: notifications via apprise-> slack
- Review devices
  - Uncheck `New Device`
  - Ensure `Alert Events` is checked
  - Check `Alert Down` if device should always be online

### WatchYourLan

Open Web UI and configure notification URL