# Home Lab – Infraestructura Personal

Repositorio público con la infraestructura de mi servidor personal (Home Lab).
El objetivo es documentar un entorno reproducible y mantenible sin exponer
credenciales, datos persistentes ni backups.

## Stack
- Linux (host)
- Docker + Docker Compose
- Netdata (19999)
- Portainer (9443)
- Backrest + Restic (9898)
- Pi-hole (DNS)
- Filebrowser (8080)
- CrowdSec (host)

## Seguridad
- No se versionan volúmenes, bases de datos, logs ni credenciales
- Configuraciones sensibles excluidas mediante `.gitignore`
- Repo público orientado a documentación e infraestructura como código

## Uso
```bash
cd stack
docker compose up -d
