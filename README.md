# MediaStack

<div align="center">

**Complete media automation stack with Docker Compose**

[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

**English** | [Español](README_ES.md)

Automated media management with Sonarr, Radarr, qBittorrent, and more

</div>

---

## 📋 Stack Overview

This is a complete media automation solution running on Docker. It handles everything from content discovery to downloading and organization.

### Included Services

| Service | Port | Purpose |
|---------|------|---------|
| **Sonarr** | 8989 | TV Show management and automation |
| **Radarr** | 7878 | Movie management and automation |
| **Bazarr** | 6767 | Subtitle management |
| **Prowlarr** | 9696 | Indexer manager (unified search) |
| **Jackett** | 9117 | Torrent indexer proxy |
| **qBittorrent** | 8080 | Torrent client with Web UI |
| **Jellyseerr** | 5055 | Request interface for users |
| **Tor** | 9050 | Anonymous proxy for indexers |
| **FlareSolverr** | 8191 | Cloudflare bypass proxy |

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose installed
- NFS or local storage mounted at `/mnt/media`
- At least 2GB RAM available

### Installation

1. **Clone this repository**
```bash
git clone https://github.com/AngelMartinezDevops/MediaStack.git
cd MediaStack
```

2. **Create required directories**
```bash
# Config directories
mkdir -p /mnt/data/MediaStack/{sonarr,radarr,bazarr,prowlarr,jackett,qbittorrent,jellyseerr}/config

# Media directories
mkdir -p /mnt/media/{Series,Cine,Downloads}
```

3. **Set permissions**
```bash
# Adjust UID/GID according to your setup
sudo chown -R 1001:1000 /mnt/data/MediaStack
sudo chown -R 1001:1000 /mnt/media
```

4. **Start the stack**
```bash
docker compose up -d
```

5. **Verify all services are running**
```bash
docker compose ps
```

---

## 🔧 Configuration

### 1. Prowlarr (Indexer Manager)
- Access: `http://localhost:9696`
- Add indexers (torrent/usenet sites)
- Configure apps (Sonarr/Radarr) to sync indexers automatically

### 2. Sonarr (TV Shows)
- Access: `http://localhost:8989`
- Add Prowlarr or Jackett as indexer
- Configure download client (qBittorrent)
- Set root folder: `/tv`

### 3. Radarr (Movies)
- Access: `http://localhost:7878`
- Add indexers
- Configure download client (qBittorrent)
- Set root folder: `/movies`

### 4. Bazarr (Subtitles)
- Access: `http://localhost:6767`
- Connect to Sonarr and Radarr
- Add subtitle providers (OpenSubtitles, etc.)

### 5. qBittorrent
- Access: `http://localhost:8080`
- Default credentials: `admin` / `adminadmin`
- **IMPORTANT**: Change password immediately!
- Set download path: `/downloads`

### 6. Jellyseerr (Request Interface)
- Access: `http://localhost:5055`
- Connect to Sonarr and Radarr
- Allow users to request content

---

## 📁 Directory Structure

```
/mnt/media/
├── Series/           # TV shows library
├── Cine/             # Movies library
└── Downloads/        # Download directory
    └── incomplete/   # qBittorrent temp

/mnt/data/MediaStack/
├── sonarr/config/
├── radarr/config/
├── bazarr/config/
├── prowlarr/config/
├── jackett/config/
├── qbittorrent/config/
└── jellyseerr/config/
```

---

## 🔒 Security Considerations

### Change Default Passwords
- **qBittorrent**: Default `admin/adminadmin` - Change immediately!

### Tor Proxy (Optional)
Prowlarr and Jackett are configured to use Tor proxy for anonymity when accessing indexers.

To disable Tor:
1. Remove `depends_on: tor` from services
2. Don't configure Tor proxy in Prowlarr/Jackett settings

### Firewall Rules
Consider restricting access to Web UIs:
```bash
# Example: Only allow local network
iptables -A INPUT -p tcp --dport 8989 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 8989 -j DROP
```

---

## 🐛 Troubleshooting

### Permission Issues
```bash
# Fix ownership
sudo chown -R 1001:1000 /mnt/media
sudo chown -R 1001:1000 /mnt/data/MediaStack

# Fix permissions
sudo chmod -R 755 /mnt/media
```

### Containers Not Starting
```bash
# Check logs
docker compose logs -f [service_name]

# Restart specific service
docker compose restart [service_name]

# Rebuild and restart
docker compose down
docker compose up -d --force-recreate
```

### Network Issues
```bash
# Verify network
docker network inspect mediastack_media_stack

# Recreate network
docker compose down
docker network prune
docker compose up -d
```

---

## 📊 Resource Usage

| Service | RAM (avg) | CPU (avg) |
|---------|-----------|-----------|
| Sonarr | ~150MB | Low |
| Radarr | ~150MB | Low |
| Bazarr | ~100MB | Low |
| Prowlarr | ~100MB | Low |
| Jackett | ~100MB | Low |
| qBittorrent | ~200MB | Medium |
| Jellyseerr | ~150MB | Low |

**Total**: ~1GB RAM minimum

---

## 🔄 Updates

### Update All Services
```bash
docker compose pull
docker compose up -d
```

### Update Specific Service
```bash
docker compose pull [service_name]
docker compose up -d [service_name]
```

### Automatic Updates (Watchtower)
Consider using [Watchtower](https://containrrr.dev/watchtower/) for automatic updates.

---

## 🛠️ Advanced Configuration

### Custom Network
Change the network name in `docker-compose.yml`:
```yaml
networks:
  media_stack:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### Resource Limits
Add limits to prevent resource exhaustion:
```yaml
services:
  qbittorrent:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 1G
```

### Reverse Proxy (Nginx/Traefik)
Add labels for Traefik integration:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.sonarr.rule=Host(`sonarr.yourdomain.com`)"
```

---

## 📖 Integration with Jellyfin

This stack works perfectly with [Jellyfin](https://jellyfin.org/) for media playback:

1. Install Jellyfin separately
2. Point Jellyfin libraries to:
   - TV Shows: `/mnt/media/Series`
   - Movies: `/mnt/media/Cine`
3. Configure Jellyseerr to connect to Jellyfin

---

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

---

## 📄 License

MIT License - Free to use and modify

---

## 🙏 Credits

- [LinuxServer.io](https://www.linuxserver.io/) - Docker images
- [Servarr](https://wiki.servarr.com/) - Sonarr/Radarr team
- Docker community

---

## 💬 Support

For issues or questions:
- Open an issue on GitHub
- Check [Servarr Wiki](https://wiki.servarr.com/)
- Join [LinuxServer Discord](https://discord.gg/YWrKVTn)

---

**Built with ❤️ for the selfhosted community**
