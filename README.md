# 🚀 Multiflow Deploy - Scripts de Deployment

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

**Scripts y Dockerfiles para deployment automatizado de Multiflow**

[📖 Documentación](#-documentación) • [🛠️ Instalación](#️-instalación) • [⚙️ Configuración](#️-configuración) • [🏗️ Arquitectura](#️-arquitectura)

</div>

---

## 📋 Descripción

**Multiflow Deploy** contiene todos los recursos necesarios para desplegar el sistema Multiflow completo en un servidor de producción. Incluye scripts automatizados, Dockerfiles optimizados y configuraciones de Docker Compose.

### ✨ Características Principales

- 🐳 **Dockerfiles optimizados** - Imágenes de producción para cada servicio
- 📝 **Script de instalación** - Deployment automatizado con un comando
- 🔄 **Multi-instancia** - Soporte para múltiples deployments en un servidor
- 🔧 **Configuración interactiva** - Wizard de configuración
- 📊 **Stack completo** - PostgreSQL, Redis, PgBouncer incluidos
- 🔒 **Producción-ready** - Configuraciones de seguridad

---

## 🏗️ Arquitectura del Deployment

```
┌─────────────────────────────────────────────────────────────┐
│                        NGINX (Reverse Proxy)                 │
│                    (Puertos 80/443 externos)                 │
└─────────────────┬───────────────────────────────┬───────────┘
                  │                               │
         ┌────────▼────────┐             ┌────────▼────────┐
         │    FRONTEND     │             │    BACKEND      │
         │   (React SPA)   │             │   (Node.js)     │
         │   Puerto: 3333  │             │  Puerto: 8080   │
         └─────────────────┘             └────────┬────────┘
                                                  │
                  ┌───────────────────────────────┼──────────────┐
                  │                               │              │
         ┌────────▼────────┐             ┌───────▼───────┐      │
         │  API OFICIAL    │             │ TRANSCRIPCIÓN │      │
         │   (NestJS)      │             │   (Flask)     │      │
         │  Puerto: 3001   │             │  Puerto: 4002 │      │
         └─────────────────┘             └───────────────┘      │
                                                                │
         ┌─────────────────┐             ┌───────────────┐      │
         │   PostgreSQL    │◄────────────│   PgBouncer   │◄─────┘
         │   Puerto: 5432  │             │  Puerto: 6432 │
         └─────────────────┘             └───────────────┘
                  │
         ┌────────▼────────┐
         │     Redis       │
         │  Puerto: 6379   │
         └─────────────────┘
```

---

## 📁 Estructura de Archivos

```
multiflow_deploy/
├── deploy_fastalk.sh           # Script principal de deployment
├── Dockerfile_apioficial       # Dockerfile API WhatsApp Oficial
├── Dockerfile_apitranscricao   # Dockerfile API Transcripción
├── Dockerfile_backend          # Dockerfile Backend Node.js
└── Dockerfile_frontend         # Dockerfile Frontend React
```

---

## 🛠️ Instalación Rápida

### Requisitos del Servidor

- **OS**: Ubuntu 20.04+ / Debian 11+
- **RAM**: Mínimo 4GB (8GB recomendado)
- **CPU**: 2 cores mínimo
- **Disco**: 40GB+ SSD
- **Acceso**: Root o sudo

### Pasos de Instalación

```bash
# 1. Conectar al servidor
ssh root@tu-servidor

# 2. Clonar repositorio de deploy
git clone https://github.com/TU_USUARIO/multiflow-deploy.git
cd multiflow-deploy

# 3. Preparar código fuente
# El script espera el código en una carpeta específica
mkdir -p /novo_sistema/NOMBRE_INSTANCIA/multiflow_source
# Copiar o clonar los 4 componentes ahí:
# - backend/
# - frontend/
# - api_oficial/
# - api_transcricao/

# 4. Dar permisos de ejecución
chmod +x deploy_fastalk.sh

# 5. Ejecutar script de deployment
./deploy_fastalk.sh
```

---

## ⚙️ Configuración Interactiva

El script `deploy_fastalk.sh` solicita la siguiente información:

### Dominios
```
Domínio FRONTEND: https://app.tuempresa.com
Domínio BACKEND:  https://api.tuempresa.com
```

### Puertos
```
Porta externa PostgreSQL:   5432
Porta externa Redis:        6379
Porta externa PgBouncer:    6432
Porta externa Transcrição:  4002
Porta externa BACKEND:      8080
Porta externa FRONTEND:     3333
Porta externa API OFICIAL:  3001
```

### Credenciales
```
Usuário do Banco de Dados:     postgres
Senha do Banco de Dados:       [oculta]
Nome do Banco de Datos:        multiflow
JWT Secret:                    [oculta]
JWT Refresh Secret:            [oculta]
Token da API Oficial:          [oculta]
```

---

## 🐳 Dockerfiles

### Backend (Node.js)

```dockerfile
FROM node:18-alpine

RUN apk add --no-cache \
    ffmpeg \
    python3 \
    make \
    g++ \
    chromium

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser

EXPOSE 8080

CMD ["npm", "start"]
```

### Frontend (React)

```dockerfile
FROM node:18-alpine as build

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
ARG REACT_APP_BACKEND_URL
ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### API Transcripción (Python)

```dockerfile
FROM python:3.11-slim

RUN apt-get update && \
    apt-get install -y ffmpeg && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 4002

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:4002", "main:app"]
```

### API Oficial (NestJS)

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build
RUN npx prisma generate

EXPOSE 3000

CMD ["npm", "run", "start:prod"]
```

---

## 📝 Docker Compose Generado

El script genera automáticamente un `docker-compose.yml`:

```yaml
version: '3.9'
services:
  redis:
    image: redis:latest
    container_name: redis_container_${INSTANCIA}
    volumes:
      - ./volumes/redis:/data
    ports:
      - "${PORT_REDIS}:6379"
    networks:
      - net_${INSTANCIA}

  postgres:
    image: postgres:17
    container_name: postgres_container_${INSTANCIA}
    volumes:
      - ./volumes/banco:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASS}
      - POSTGRES_DB=${DB_NAME}
    command: >
      postgres -c shared_buffers=256MB
               -c effective_cache_size=768MB
    networks:
      - net_${INSTANCIA}

  pgbouncer:
    image: edoburu/pgbouncer:1.21.0-p2
    container_name: pgbouncer_container_${INSTANCIA}
    environment:
      DB_HOST: postgres_container_${INSTANCIA}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASS}
      AUTH_TYPE: scram-sha-256
    networks:
      - net_${INSTANCIA}

  backend:
    image: multiflow_backend:latest
    container_name: backend_node_${INSTANCIA}
    environment:
      - NODE_ENV=production
      - DB_HOST=pgbouncer_container_${INSTANCIA}
      - REDIS_URI=redis://redis_container_${INSTANCIA}:6379
    networks:
      - net_${INSTANCIA}

  frontend:
    image: multiflow_frontend:latest
    container_name: frontend_node_${INSTANCIA}
    environment:
      - REACT_APP_BACKEND_URL=${BACKEND_DOMAIN}
    networks:
      - net_${INSTANCIA}

  transcricao:
    image: multiflow_api_transcricao:latest
    container_name: trascricao_node_${INSTANCIA}
    networks:
      - net_${INSTANCIA}

  api_oficial:
    image: multiflow_api_oficial:latest
    container_name: oficial_node_${INSTANCIA}
    networks:
      - net_${INSTANCIA}

networks:
  net_${INSTANCIA}:
    driver: bridge
```

---

## 🔧 Comandos Post-Instalación

### Ver logs
```bash
docker-compose logs -f backend
docker-compose logs -f frontend
```

### Reiniciar servicios
```bash
docker-compose restart backend
docker-compose down && docker-compose up -d
```

### Ejecutar migraciones
```bash
docker exec -it backend_node_INSTANCIA npm run db:migrate
```

### Backup de base de datos
```bash
docker exec postgres_container_INSTANCIA pg_dump -U postgres multiflow > backup.sql
```

---

## 🔒 Configuración de Nginx (Reverse Proxy)

Después del deployment, configurar Nginx:

```nginx
# /etc/nginx/sites-available/multiflow

# Frontend
server {
    server_name app.tuempresa.com;
    
    location / {
        proxy_pass http://localhost:3333;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

# Backend
server {
    server_name api.tuempresa.com;
    
    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support
        proxy_read_timeout 86400;
    }
}
```

### Certificado SSL con Certbot
```bash
sudo certbot --nginx -d app.tuempresa.com -d api.tuempresa.com
```

---

## 📊 Monitoreo

### Ver estado de contenedores
```bash
docker ps
docker stats
```

### Espacio en disco
```bash
docker system df
docker system prune -a  # Limpiar imágenes no usadas
```

---

## 🆘 Troubleshooting

### Error de conexión a PostgreSQL
```bash
# Verificar que PostgreSQL esté corriendo
docker logs postgres_container_INSTANCIA

# Verificar conexión
docker exec -it postgres_container_INSTANCIA psql -U postgres
```

### Error de build de imágenes
```bash
# Limpiar cache de Docker
docker builder prune

# Rebuild sin cache
docker build --no-cache -t multiflow_backend -f Dockerfile_backend .
```

### Frontend no carga
```bash
# Verificar variable de entorno
docker exec frontend_node_INSTANCIA env | grep REACT_APP

# Rebuild con la URL correcta
docker build --build-arg REACT_APP_BACKEND_URL=https://api.tuempresa.com ...
```

---

## 🤝 Contribución

1. Fork el repositorio
2. Crea tu rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -am 'Agregar mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

---

## 📄 Licencia

Este proyecto es software privado.

---

<div align="center">

**Scripts de Deployment para Multiflow**

[⬆ Volver arriba](#-multiflow-deploy---scripts-de-deployment)

</div>
