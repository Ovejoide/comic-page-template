# Comic Reader — Template

Plataforma web de lectura de cómics. Frontend en HTML/CSS/JS vanilla, backend en Node.js + Express, base de datos PostgreSQL, imágenes en ImageKit.

## Stack
- **Frontend**: HTML · CSS · Vanilla JS (SPA sin frameworks)
- **Backend**: Node.js · Express 5
- **Base de datos**: PostgreSQL
- **CDN de imágenes**: ImageKit.io
- **Deploy**: Render.com

## Setup rápido

### 1. Clonar y instalar
```bash
npm install
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
```
Edita `.env` con tus credenciales:

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | URL de conexión a PostgreSQL |
| `CONTACT_EMAIL` | Correo donde llegan propuestas y soporte |
| `GMAIL_APP_PASSWORD` | Contraseña de aplicación de Gmail ([cómo obtenerla](https://myaccount.google.com/apppasswords)) |
| `PORT` | Puerto del servidor (Render lo asigna automáticamente) |

### 3. Crear las tablas en PostgreSQL
```sql
CREATE TABLE comics (
  id          SERIAL PRIMARY KEY,
  titulo      TEXT NOT NULL,
  portada_url TEXT,
  sinopsis    TEXT,
  escritor    TEXT,
  dibujante   TEXT,
  series      TEXT,
  anio        INTEGER,
  genero      TEXT,
  idioma      TEXT,
  autor_url   TEXT,
  traductor   TEXT,
  tags        TEXT
);

CREATE TABLE paginas (
  id            SERIAL PRIMARY KEY,
  comic_id      INTEGER REFERENCES comics(id) ON DELETE CASCADE,
  numero_pagina INTEGER NOT NULL,
  imagen_url    TEXT NOT NULL
);
```

### 4. Correr localmente
```bash
npm start
```

## Personalización

### Nombre y marca
Busca y reemplaza en `public/index.html`:
- `H4ALL` → nombre de tu proyecto
- `H4ALL Comics` → nombre completo
- `HENTAI FOR ALL` → tu tagline

### Colores
En `public/index.html` busca `:root` y edita las variables CSS:
```css
--accent: #c8392b;   /* color principal */
--gold:   #c9a84c;   /* color secundario */
```

### Idiomas
Edita los archivos en `public/i18n/` (es.json, en.json, pt.json).
Para agregar un idioma nuevo: crea `public/i18n/XX.json` y agrega una entrada en el array `LANGS` en `index.html`.

## Panel de administración (Auto_Catálogo)
Proyecto separado para gestionar el catálogo de forma visual.
Requiere sus propias variables de entorno (ver `.env.example` dentro de ese proyecto).

## Deploy en Render
1. Conecta tu repo de GitHub a Render
2. Configura las variables de entorno en el dashboard
3. Start command: `npm start`
