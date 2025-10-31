# MediaStack

<div align="center">

**Stack completo de automatización de medios con Docker Compose**

[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

[English](README.md) | **Español**

Gestión automática de medios con Sonarr, Radarr, qBittorrent y más

</div>

---

## 📋 Resumen del Stack

Solución completa de automatización de medios ejecutándose en Docker. Maneja todo desde el descubrimiento de contenido hasta la descarga y organización.

### Servicios Incluidos

| Servicio | Puerto | Propósito |
|----------|--------|-----------|
| **Sonarr** | 8989 | Gestión y automatización de series |
| **Radarr** | 7878 | Gestión y automatización de películas |
| **Bazarr** | 6767 | Gestión de subtítulos |
| **Prowlarr** | 9696 | Gestor de indexadores (búsqueda unificada) |
| **Jackett** | 9117 | Proxy de indexadores torrent |
| **qBittorrent** | 8080 | Cliente torrent con Web UI |
| **Jellyseerr** | 5055 | Interfaz de peticiones para usuarios |
| **Tor** | 9050 | Proxy anónimo para indexadores |
| **FlareSolverr** | 8191 | Proxy para bypass de Cloudflare |

---

## 🚀 Inicio Rápido

### Requisitos Previos

- Docker y Docker Compose instalados
- Almacenamiento NFS o local montado en `/mnt/media`
- Al menos 2GB RAM disponible

### Instalación

1. **Clonar este repositorio**
```bash
git clone https://github.com/AngelMartinezDevops/MediaStack.git
cd MediaStack
```

2. **Crear directorios necesarios**
```bash
# Directorios de configuración
mkdir -p /mnt/data/MediaStack/{sonarr,radarr,bazarr,prowlarr,jackett,qbittorrent,jellyseerr}/config

# Directorios de medios
mkdir -p /mnt/media/{Series,Cine,Downloads}
```

3. **Establecer permisos**
```bash
# Ajusta UID/GID según tu configuración
sudo chown -R 1001:1000 /mnt/data/MediaStack
sudo chown -R 1001:1000 /mnt/media
```

4. **Iniciar el stack**
```bash
docker compose up -d
```

5. **Verificar que todos los servicios están corriendo**
```bash
docker compose ps
```

---

## 🔧 Configuración

### 1. Prowlarr (Gestor de Indexadores)
- Acceso: `http://localhost:9696`
- Añadir indexadores (sitios torrent/usenet)
- Configurar apps (Sonarr/Radarr) para sincronizar indexadores automáticamente

### 2. Sonarr (Series)
- Acceso: `http://localhost:8989`
- Añadir Prowlarr o Jackett como indexador
- Configurar cliente de descarga (qBittorrent)
- Establecer carpeta raíz: `/tv`

### 3. Radarr (Películas)
- Acceso: `http://localhost:7878`
- Añadir indexadores
- Configurar cliente de descarga (qBittorrent)
- Establecer carpeta raíz: `/movies`

### 4. Bazarr (Subtítulos)
- Acceso: `http://localhost:6767`
- Conectar con Sonarr y Radarr
- Añadir proveedores de subtítulos (OpenSubtitles, etc.)

### 5. qBittorrent
- Acceso: `http://localhost:8080`
- Credenciales por defecto: `admin` / `adminadmin`
- **IMPORTANTE**: ¡Cambiar contraseña inmediatamente!
- Establecer ruta de descarga: `/downloads`

### 6. Jellyseerr (Interfaz de Peticiones)
- Acceso: `http://localhost:5055`
- Conectar con Sonarr y Radarr
- Permitir a usuarios solicitar contenido

---

## 📁 Estructura de Directorios

```
/mnt/media/
├── Series/           # Biblioteca de series
├── Cine/             # Biblioteca de películas
└── Downloads/        # Directorio de descargas
    └── incomplete/   # Temp de qBittorrent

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

## 🔒 Consideraciones de Seguridad

### Cambiar Contraseñas por Defecto
- **qBittorrent**: Default `admin/adminadmin` - ¡Cambiar inmediatamente!

### Proxy Tor (Opcional)
Prowlarr y Jackett están configurados para usar proxy Tor para anonimato al acceder indexadores.

Para deshabilitar Tor:
1. Eliminar `depends_on: tor` de los servicios
2. No configurar proxy Tor en ajustes de Prowlarr/Jackett

### Reglas de Firewall
Considera restringir acceso a las Web UI:
```bash
# Ejemplo: Solo permitir red local
iptables -A INPUT -p tcp --dport 8989 -s 192.168.1.0/24 -j ACCEPT
iptables -A INPUT -p tcp --dport 8989 -j DROP
```

---

## 🐛 Resolución de Problemas

### Problemas de Permisos
```bash
# Arreglar propiedad
sudo chown -R 1001:1000 /mnt/media
sudo chown -R 1001:1000 /mnt/data/MediaStack

# Arreglar permisos
sudo chmod -R 755 /mnt/media
```

### Contenedores No Arrancan
```bash
# Ver logs
docker compose logs -f [nombre_servicio]

# Reiniciar servicio específico
docker compose restart [nombre_servicio]

# Reconstruir y reiniciar
docker compose down
docker compose up -d --force-recreate
```

### Problemas de Red
```bash
# Verificar red
docker network inspect mediastack_media_stack

# Recrear red
docker compose down
docker network prune
docker compose up -d
```

---

## 📊 Uso de Recursos

| Servicio | RAM (promedio) | CPU (promedio) |
|----------|----------------|----------------|
| Sonarr | ~150MB | Bajo |
| Radarr | ~150MB | Bajo |
| Bazarr | ~100MB | Bajo |
| Prowlarr | ~100MB | Bajo |
| Jackett | ~100MB | Bajo |
| qBittorrent | ~200MB | Medio |
| Jellyseerr | ~150MB | Bajo |

**Total**: ~1GB RAM mínimo

---

## 🔄 Actualizaciones

### Actualizar Todos los Servicios
```bash
docker compose pull
docker compose up -d
```

### Actualizar Servicio Específico
```bash
docker compose pull [nombre_servicio]
docker compose up -d [nombre_servicio]
```

### Actualizaciones Automáticas (Watchtower)
Considera usar [Watchtower](https://containrrr.dev/watchtower/) para actualizaciones automáticas.

---

## 🛠️ Configuración Avanzada

### Red Personalizada
Cambiar el nombre de red en `docker-compose.yml`:
```yaml
networks:
  media_stack:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### Límites de Recursos
Añadir límites para prevenir agotamiento de recursos:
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
Añadir labels para integración con Traefik:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.sonarr.rule=Host(`sonarr.tudominio.com`)"
```

---

## 📖 Integración con Jellyfin

Este stack funciona perfectamente con [Jellyfin](https://jellyfin.org/) para reproducción de medios:

1. Instalar Jellyfin por separado
2. Apuntar bibliotecas de Jellyfin a:
   - Series: `/mnt/media/Series`
   - Películas: `/mnt/media/Cine`
3. Configurar Jellyseerr para conectar con Jellyfin

---

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Por favor:
1. Hacer fork del repositorio
2. Crear una rama de feature
3. Enviar un pull request

---

## 📄 Licencia

MIT License - Libre uso y modificación

---

## 🙏 Créditos

- [LinuxServer.io](https://www.linuxserver.io/) - Imágenes Docker
- [Servarr](https://wiki.servarr.com/) - Equipo Sonarr/Radarr
- Comunidad Docker

---

## 💬 Soporte

Para problemas o preguntas:
- Abrir un issue en GitHub
- Consultar [Servarr Wiki](https://wiki.servarr.com/)
- Unirse a [LinuxServer Discord](https://discord.gg/YWrKVTn)

---

**Construido con ❤️ para la comunidad selfhosted**

