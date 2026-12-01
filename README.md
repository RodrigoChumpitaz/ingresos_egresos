<div align="center">

# Finanza — Ingresos y Egresos

### Control financiero personal full-stack con arquitectura hexagonal, multi-divisa y metas de ahorro.

**Registra tus movimientos, visualiza tu balance en tiempo real y haz seguimiento a tus metas sin configuraciones complejas.**

[![GitHub stars](https://img.shields.io/github/stars/RodrigoChumpitaz/ingresos_egresos?style=flat-square&logo=github)](https://github.com/RodrigoChumpitaz/ingresos_egresos/stargazers)
[![Node.js >=20](https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Express 5](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![React 18](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

**[Documentación Backend](backend/README.md) · [Documentación Frontend](frontend/README.md) · [Dominio](docs/agents/domain.md)**

[Inicio rápido](#inicio-rápido) · [Funcionalidades](#funcionalidades) · [Cómo funciona](#cómo-funciona) · [API y Endpoints](#api-y-endpoints) · [Verificación y pruebas](#verificación-y-pruebas) · [FAQ](#faq) · [Documentación](#documentación)

<code>cd backend && cp .env.example .env && npm install && npm run dev</code>

</div>

> [!TIP]
> **Modo demo sin base de datos externa:** por defecto (`STORAGE_MODE=memory`), el backend arranca en memoria con datos precargados. Puedes iniciar sesión al instante con `demo@finanza.local` / `Demo1234!` o crear tu propia cuenta.

---

**Finanza** es una aplicación web full-stack para gestionar ingresos, egresos, categorías, metas de ahorro y reportes financieros personales con soporte multi-divisa (`PEN` como moneda base, además de `USD`, `EUR` y `MXN`).

El backend está construido en **TypeScript + Express 5 + Mongoose** siguiendo **arquitectura hexagonal** (puertos y adaptadores), con autenticación basada en cookies `httpOnly` firmadas con HMAC, documentación OpenAPI/Swagger en `/api/v1/docs` y conmutación transparente entre almacenamiento en memoria (`memory`) y MongoDB (`mongo`). El frontend es una SPA en **React 18 + Vite + Tailwind CSS 4 + `shadcn/ui` + Recharts**.

---

## Inicio rápido

Con **Node.js >= 20** instalado, puedes levantar el proyecto completo en menos de 2 minutos.

### 1. Backend (modo demo en memoria)

```bash
cd backend
cp .env.example .env
npm install
npm run dev
```

La API escucha en `http://localhost:3000` y expone:
- **Estado de salud:** `http://localhost:3000/api/v1/health`
- **Documentación Swagger:** `http://localhost:3000/api/v1/docs`

### 2. Backend con MongoDB real (Docker Compose)

Si deseas persistencia en MongoDB local en lugar del modo en memoria:

```bash
cd backend
docker compose up -d
# En backend/.env cambia:
# STORAGE_MODE=mongo
# MONGODB_URI=mongodb://localhost:27017
npm run seed
npm run dev
```

### 3. Frontend

```bash
cd frontend
# Crea frontend/.env.local con:
# VITE_API_URL=http://localhost:3000/api/v1
npm install
npm run dev
```

Abre `http://localhost:5173/` en tu navegador. Puedes registrar una cuenta nueva o ingresar con el usuario demo precargado:

| Campo | Valor |
|---|---|
| **Correo** | `demo@finanza.local` |
| **Contraseña** | `Demo1234!` |

---

## Funcionalidades

<table>
<tbody>
<tr>
<td>
<h3>Dashboard y KPIs en tiempo real</h3>
<p>Resumen de ingresos, egresos y balance del período seleccionado con comparación contra el período anterior (<code>compare=prev</code>), gráficos de tendencia (Recharts) y vista rápida de movimientos recientes y metas activas.</p>
</td>
</tr>
<tr>
<td>
<h3>Movimientos con filtros, búsqueda y exportación CSV</h3>
<p>CRUD completo de transacciones con validación estricta de montos y herencia automática de tipo desde su categoría. Incluye filtros por rango de fechas, tipo, categoría, búsqueda textual (<code>q</code>), paginación y descarga CSV.</p>
</td>
</tr>
<tr>
<td>
<h3>Categorías personalizadas</h3>
<p>Gestión de categorías de ingreso (<code>INCOME</code>) y egreso (<code>EXPENSE</code>) con selector de color, validación de duplicados y protección contra eliminación si existen movimientos asociados.</p>
</td>
</tr>
<tr>
<td>
<h3>Metas de ahorro</h3>
<p>Creación y edición de objetivos financieros con monto objetivo, fecha límite opcional, registro de aportes y retiros, e historial detallado de entradas por meta.</p>
</td>
</tr>
<tr>
<td>
<h3>Multi-divisa y tipo de cambio en vivo</h3>
<p>Soporte para <code>PEN</code> (moneda base), <code>USD</code>, <code>EUR</code> y <code>MXN</code> con consulta de tasas en vivo con caché (<code>frankfurter.dev</code> / <code>open.er-api.com</code>) y registro del tipo de cambio aplicado en cada movimiento.</p>
</td>
</tr>
<tr>
<td>
<h3>Autenticación segura y personalización</h3>
<p>Registro, inicio y cierre de sesión con cookies <code>httpOnly</code> firmadas con HMAC, rate limiting en endpoints de autenticación, aislamiento de datos por usuario (<code>userId</code>) y preferencias de tema claro/oscuro.</p>
</td>
</tr>
</tbody>
</table>

---

## Cómo funciona

```mermaid
flowchart LR
    UI["Frontend SPA\nReact 18 · Vite · shadcn/ui"] <-->|HTTP + Cookie httpOnly| API["Backend Express 5\nControllers + Zod"]
    API --> UC["Casos de uso\nDominio y Reglas"]
    UC --> MEM["InMemory Repositories\n(STORAGE_MODE=memory)"]
    UC --> MONGO["MongoDB Repositories\n(STORAGE_MODE=mongo)"]
    UC --> FX["Exchange Rates API\nfrankfurter.dev / open.er-api.com"]
```

### Estructura del repositorio

```text
ingresos_egresos/
├── backend/                     # API REST en TypeScript + Express 5 + Mongoose (arquitectura hexagonal)
│   ├── src/
│   │   ├── config/              # Variables de entorno (env.ts)
│   │   ├── docs/                # OpenAPI 3 + Swagger UI (/api/v1/docs)
│   │   ├── modules/             # auth, categories, transactions, savings, exchange-rates
│   │   ├── shared/              # dominio común, moneda, seguridad, errores, seed demo
│   │   ├── scripts/             # Script npm run seed para MongoDB
│   │   ├── container.ts         # Composition Root (inyección de dependencias)
│   │   └── app.ts               # App Express y montaje de rutas
│   ├── tests/                   # Pruebas unitarias e integración (Vitest + Supertest)
│   └── docker-compose.yml       # MongoDB local para desarrollo
├── frontend/                    # SPA en React 18 + TypeScript + Vite + Tailwind CSS 4 + shadcn/ui
│   └── src/
│       ├── app/                 # Enrutamiento principal (App.tsx)
│       ├── components/ui/       # Componentes shadcn/ui (Radix UI)
│       ├── modules/             # auth, dashboard, movements, categories, savings, reports, settings
│       ├── services/            # Cliente HTTP unificado (api.ts)
│       └── shared/              # AppShell, contextos, caché de consultas, utilidades y tests
├── docs/agents/                 # Reglas de dominio y notas de flujo
├── AGENTS.md                    # Guía de ingeniería para colaboradores y agentes
└── README.md                    # Este archivo
```

---

## API y Endpoints

Todas las rutas viven bajo `/api/v1`. Las rutas protegidas requieren cookie de sesión válida (`requireAuth`).

| Módulo | Endpoints principales | Acceso |
|---|---|---|
| **Sistema** | `GET /health` · `GET /docs` | Público |
| **Autenticación** | `POST /auth/register` · `POST /auth/login` · `POST /auth/logout` · `GET /auth/me` | Público (`me` protegido) |
| **Tipo de cambio** | `GET /exchange-rates?base=PEN` | Público |
| **Categorías** | `GET /categories` · `POST /categories` · `PATCH /categories/:id` · `DELETE /categories/:id` | Protegido |
| **Transacciones** | `GET /transactions` · `GET /transactions/:id` · `POST /transactions` · `PATCH /transactions/:id` · `DELETE /transactions/:id` | Protegido |
| **Resumen y Tendencia** | `GET /summary?from=&to=&compare=prev` · `GET /summary/trend?from=&to=&granularity=auto` | Protegido |
| **Metas de ahorro** | `GET /savings-goals` · `POST /savings-goals` · `PATCH /savings-goals/:id` · `DELETE /savings-goals/:id` · `GET /savings-goals/:id/entries` · `POST /savings-goals/:id/movements` | Protegido |

Consulta el contrato completo en [backend/README.md](backend/README.md) o interactivamente en `http://localhost:3000/api/v1/docs`.

---

## Verificación y pruebas

```bash
# Backend (tests con Vitest + Supertest, chequeo de tipos y build)
cd backend && npm test && npm run typecheck && npm run build

# Frontend (tests con Vitest + Testing Library, chequeo de tipos y build)
cd frontend && npm test && npm run typecheck && npm run build
```

---

## FAQ

<details>
<summary><strong>¿Necesito instalar MongoDB para probar la aplicación?</strong></summary>

No. Con `STORAGE_MODE=memory` (valor por defecto en [backend/.env.example](backend/.env.example)), la API corre completamente en memoria y carga automáticamente datos de demostración para `demo@finanza.local` / `Demo1234!`.

</details>

<details>
<summary><strong>¿Cómo paso del modo en memoria a MongoDB real?</strong></summary>

En `backend/.env` define `STORAGE_MODE=mongo` y configura `MONGODB_URI` (puede ser MongoDB Atlas o el contenedor local incluido en [backend/docker-compose.yml](backend/docker-compose.yml) con `docker compose up -d`). Luego ejecuta `npm run seed` si deseas poblar los datos demo iniciales.

</details>

<details>
<summary><strong>¿Qué monedas soporta y cómo obtiene el tipo de cambio?</strong></summary>

Soporta `PEN` (moneda base), `USD`, `EUR` y `MXN`. El endpoint `GET /api/v1/exchange-rates` consulta tasas en vivo con caché en memoria desde `frankfurter.dev` / `open.er-api.com` y permite registrar transacciones en cualquiera de esas monedas convirtiéndolas a la moneda base.

</details>

<details>
<summary><strong>¿Por qué el frontend necesita <code>VITE_API_URL</code> apuntando a <code>localhost:3000</code> en desarrollo?</strong></summary>

La autenticación utiliza cookies `httpOnly` con `credentials: 'include'`. Configurar `VITE_API_URL=http://localhost:3000/api/v1` en `frontend/.env.local` conecta el frontend a tu backend local y evita escribir en el despliegue de producción.

</details>

<details>
<summary><strong>¿Dónde consulto el esquema completo de la API?</strong></summary>

Al levantar el backend (`npm run dev`), abre `http://localhost:3000/api/v1/docs` para explorar y probar todos los endpoints desde Swagger UI.

</details>

---

## Documentación

- [Guía del Backend](backend/README.md): arquitectura hexagonal, reglas de negocio, endpoints, variables de entorno, Docker y despliegue en Vercel.
- [Guía del Frontend](frontend/README.md): estructura modular, rutas, `shadcn/ui`, contextos, caché de consultas y scripts.
- [Modelo de dominio](docs/agents/domain.md): invariantes y terminología del sistema.
- [Guía de ingeniería (AGENTS.md)](AGENTS.md): convenciones de desarrollo y verificación.

---

## Contribuir

1. Actualiza tu rama `main` local (`git checkout main && git pull origin main`).
2. Crea una rama descriptiva (`git checkout -b feat/mi-cambio` o `docs/mi-cambio`).
3. Ejecuta las pruebas y builds de verificación en `backend/` y `frontend/`.
4. Sube tu rama (`git push -u origin <tu-rama>`) y abre un [Pull Request](https://github.com/RodrigoChumpitaz/ingresos_egresos/pulls) hacia `main`.
