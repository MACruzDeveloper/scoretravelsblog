# ScoreTravelsBlog

Blog de viajes donde la gente comparte y puntúa sus experiencias. Los usuarios registrados escriben sobre una ciudad, una isla, una región o un país, las comentan y las valoran de 1 a 5 estrellas; un administrador modera cada experiencia nueva antes de publicarla. Incluye también una página About con la trayectoria profesional del autor, en español e inglés.

- **En producción:** https://scoretravelsblog.vercel.app
- **Stack:** React 19, TypeScript, Vite y Sass en el cliente; Node, Express 5 y Mongoose en el servidor; MongoDB Atlas y Vercel Blob en Vercel.
- **Datos de demostración:** el contenido publicado es de ejemplo, con textos escritos por IA (Gemini) y fotos de Wikimedia Commons, con el autor y la licencia en cada experiencia.
- **Para probarla:** cualquiera puede registrarse y enviar una experiencia, que queda pendiente hasta que un administrador la apruebe. Así se ve la zona de administración:

| Cola de moderación | Imágenes, por pestañas |
| --- | --- |
| ![Cola de moderación con experiencias pendientes y los botones de publicar y rechazar](docs/images/moderacion.png) | ![Biblioteca de imágenes con pestañas de carrusel, sin usar y en experiencias](docs/images/imagenes.png) |

## Arquitectura

```
┌──────────────────────┐  archivos estáticos  ┌───────────────────────┐
│ client/              │ ◀─────────────────── │ CDN de Vercel         │
│ React + Vite (SPA)   │                      └───────────────────────┘
│                      │  HTML y /api (JWT)   ┌───────────────────────┐        ┌───────────────┐
│                      │ ◀──────────────────▶ │ server/ (una función) │ ─────▶ │ MongoDB Atlas │
│                      │                      │ Express 5 (MVC)       │        └───────────────┘
│                      │                      └───────────┬───────────┘
│                      │                                  │ guarda las imágenes
│                      │  /static/images redirige         ▼
│                      │ ◀─────────────────── ┌───────────────────────┐
└──────────────────────┘                      │ Vercel Blob           │
                                              └───────────────────────┘
```

Todo funciona en un único origen: la CDN sirve el cliente, y Express, como una función de Vercel, atiende la API y el HTML, así que la CSP y las etiquetas SEO se aplican igual que en local.

## Funcionalidades

- **Experiencias** con autor, lugar (buscado con Photon / OpenStreetMap), fotos convertidas a AVIF, comentarios y puntuaciones, y un flujo de moderación (`pending`, `published`, `rejected`) con aviso por email al administrador.
- **Mapa de la portada** con Leaflet: las mejores experiencias de cada continente, sobre mapas base de CARTO con OpenStreetMap como reserva.
- **Buscador y filtros** por continente y país, calculados en el servidor.
- **Cuentas** con JWT, contraseñas con argon2, roles `user` y `admin`, cambio de contraseña y recuperación por email.
- **Zona de administración** para moderar y gestionar experiencias, categorías, usuarios, comentarios, puntuaciones e imágenes.
- **Seguridad y operación:** helmet (CSP), CORS, rate limiting, validación con zod en cliente y servidor, logs estructurados con pino y SEO por experiencia (vistas previas en redes, `sitemap.xml`).
- **About** con i18next (español e inglés), cargado solo en esa página.

## Puesta en marcha

Requisitos: Node.js 22.22 o superior (ver `.nvmrc`), npm 11 y Docker para la base de datos de desarrollo.

```bash
cd server && npm install && cp .env.template .env      # como mínimo ATLAS_URL y JWT_SECRET
cd ../client && npm install && cp .env.example .env.local
npm run rundev   # levanta MongoDB con docker compose, la API y el cliente
```

El cliente queda en `http://localhost:5173` y la API en `http://localhost:3040/api`. Con `npm run seed`, desde `server/`, se generan experiencias de ejemplo (necesita una clave de Gemini).

## Tests y CI

Vitest + Testing Library en el cliente, node:test + supertest contra MongoDB en memoria en el servidor y Playwright de extremo a extremo. GitHub Actions ejecuta lint, tipos, tests, build y `npm audit` en cada push y pull request, y Dependabot propone actualizaciones cada semana. Cada cambio en `main` se despliega en Vercel.

Las decisiones de seguridad e infraestructura están en el [CHANGELOG](CHANGELOG.md).
