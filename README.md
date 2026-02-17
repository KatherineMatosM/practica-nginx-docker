# Práctica: Servidor Web con Nginx y Docker Compose

Página web estática servida con **Nginx** usando **Docker Compose**.  
---

## Estructura del proyecto

```
nginx-docker-practice/
├── src/
│   └── index.html        ← Página web (aquí va tu HTML)
├── docker-compose.yml    ← Configuración de Docker Compose
├── .gitignore
└── README.md
```

---

## Cómo ejecutar

### Requisitos previos
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado

### 1. Clonar el repositorio
```bash
git clone https://github.com/KatherineMatosM/practica-nginx-docker.git
cd practica-nginx-docker
```

### 2. Levantar el servidor
```bash
docker compose up -d
```
![Imagen 1](src/img/1.png)
El flag `-d` significa **detached** (en segundo plano).

### 3. Ver la página
Abre tu navegador en: **http://localhost:8080**

### 4. Detener el servidor
```bash
docker compose down
```
![Imagen 2](src/img/2.png)
