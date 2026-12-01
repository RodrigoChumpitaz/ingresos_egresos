<div align="center">

# Finanza — Backend API

### API REST en TypeScript + Express 5 + Mongoose con arquitectura hexagonal.

**Autenticación por cookie `httpOnly`, multi-divisa (`PEN` base), metas de ahorro, modo demo `in-memory` y MongoDB.**

[![Node.js >=20](https://img.shields.io/badge/Node.js-%3E%3D20-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express 5](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![Mongoose 9](https://img.shields.io/badge/Mongoose-9-880000?style=flat-square&logo=mongoose&logoColor=white)](https://mongoosejs.com/)
[![Zod 4](https://img.shields.io/badge/Zod-4-3E67B1?style=flat-square)](https://zod.dev/)
[![Vitest](https://img.shields.io/badge/Vitest%20%2B%20Supertest-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

**[README Principal](../README.md) · [Frontend](../frontend/README.md) · [OpenAPI Spec](src/docs/openapi.ts)**

[Endpoints](#1-endpoints-y-reglas-de-negocio) · [Arquitectura](#2-arquitectura-hexagonal) · [Variables de entorno](#3-variables-de-entorno) · [Correr en local](#4-correr-en-local) · [Pruebas](#5-pruebas) · [Despliegue en Vercel](#6-despliegue-en-vercel)

</div>

> [!NOTE]
> La API puede ejecutarse en **modo `memory`** (sin base de datos externa, con datos demo precargados) o en **modo `mongo`** (MongoDB Atlas o Docker Compose local) sin modificar una sola línea de dominio ni de casos de uso.

---

## 1. Endpoints y reglas de negocio

Todas las rutas se sirven bajo `/api/v1`. Las rutas marcadas como **Protegido** requieren una cookie de sesión `httpOnly` firmada con HMAC (`requireAuth`) y aíslan los datos por `userId`.

| Módulo | Método y ruta | Descripción | Acceso |
|---|---|---|---|
| **Sistema** | `GET /api/v1/health` | Estado de la API, `storageMode` y timestamp | Público |
| **Swagger** | `GET /api/v1/docs` | Documentación interactiva OpenAPI | Público |
| **Auth** | `POST /api/v1/auth/register` | Registro de usuario + emite cookie de sesión (rate limit: 30 req / 15 min) | Público |
| **Auth** | `POST /api/v1/auth/login` | Inicio de sesión + emite cookie de sesión (rate limit: 30 req / 15 min) | Público |
| **Auth** | `POST /api/v1/auth/logout` | Limpia la cookie de sesión (`204`) | Público |
| **Auth** | `GET /api/v1/auth/me` | Devuelve el usuario autenticado actual | Protegido |
| **Tipo de cambio** | `GET /api/v1/exchange-rates?base=PEN` | Tasas de cambio en vivo con caché (`PEN`, `USD`, `EUR`, `MXN`) | Público |
| **Categorías** | `GET / POST /api/v1/categories` | Listar y crear categorías (`INCOME` o `EXPENSE`) | Protegido |
| **Categorías** | `PATCH / DELETE /api/v1/categories/:id` | Editar nombre/color o eliminar categoría | Protegido |
| **Transacciones** | `GET / POST /api/v1/transactions` | Listar (filtros `from`, `to`, `type`, `categoryId`, `q`, `page`, `limit`, `all`) y crear | Protegido |
| **Transacciones** | `GET / PATCH / DELETE /api/v1/transactions/:id` | Ver detalle, actualizar o eliminar transacción | Protegido |
| **Resumen** | `GET /api/v1/summary?from=&to=&compare=prev` | Totales de ingresos, egresos, balance y desglose por categoría | Protegido |
| **Tendencia** | `GET /api/v1/summary/trend?from=&to=&granularity=auto` | Serie temporal agrupada (`auto`, `day`, `week`, `month`) | Protegido |
| **Metas de ahorro** | `GET / POST /api/v1/savings-goals` | Listar y crear metas de ahorro | Protegido |
| **Metas de ahorro** | `PATCH / DELETE /api/v1/savings-goals/:id` | Actualizar o eliminar una meta de ahorro | Protegido |
| **Metas de ahorro** | `GET /api/v1/savings-goals/:id/entries` | Historial de aportes y retiros de una meta | Protegido |
| **Metas de ahorro** | `POST /api/v1/savings-goals/:id/movements` | Registrar un aporte o retiro en una meta | Protegido |

### Reglas de negocio principales (capa de dominio)

1. Cada categoría pertenece a un usuario (`userId`), es `INCOME` o `EXPENSE` y no repite nombre dentro del mismo tipo (sin distinguir mayúsculas).
2. El tipo de una categoría no se puede cambiar una vez creada.
3. No se puede eliminar una categoría con transacciones asociadas (`422`).
4. El monto de una transacción debe ser `> 0` (máximo 2 decimales) y la transacción hereda automáticamente el tipo de su categoría.
5. Las monedas soportadas son `PEN` (moneda base), `USD`, `EUR` y `MXN`.
6. Todas las operaciones sobre categorías, transacciones, resúmenes y metas de ahorro están estrictamente aisladas por `userId`.

---

## 2. Arquitectura hexagonal

```text
               ┌────────────── INFRAESTRUCTURA ───────────────┐
   HTTP  ───▶  │  Controllers Express + Validación Zod        │
               │        │                                     │
               │        ▼                                     │
               │  ┌──────── APLICACIÓN ────────┐              │
               │  │  Casos de uso              │              │
               │  │   ┌──── DOMINIO ────┐      │              │
               │  │   │ Entidades       │      │              │
               │  │   │ Reglas          │      │              │
               │  │   │ Puertos (interf)│◀─────┼── implementa ─  InMemory / Mongo Repositories
               │  │   └─────────────────┘      │              │
               │  └────────────────────────────┘              │
               └──────────────────────────────────────────────┘
```

**Regla de oro:** las dependencias apuntan hacia adentro. El dominio no importa nada de Express ni de Mongoose.

```text
backend/
├── src/
│   ├── config/env.ts                    # Único punto de lectura de process.env
│   ├── shared/
│   │   ├── domain/                      # currency.ts, errors.ts, money-type.ts
│   │   └── infrastructure/
│   │       ├── database/                # mongo-connection.ts, seed-demo-data.ts
│   │       └── http/                    # validate.ts, error-handler.ts, security.ts
│   ├── modules/
│   │   ├── auth/                        # domain, application, http (cookies HMAC), persistence (memory + mongo)
│   │   ├── categories/                  # domain, application, http, persistence (memory + mongo)
│   │   ├── transactions/                # domain, application (CRUD + summary + trend), http, persistence
│   │   ├── savings/                     # domain, application (goals + movements), http, persistence
│   │   └── exchange-rates/              # application (caché + proveedor externo), http
│   ├── docs/                            # openapi.ts + docs.router.ts (Swagger UI)
│   ├── scripts/seed.ts                  # Script de carga inicial en MongoDB
│   ├── container.ts                     # Composition Root: elige adaptadores memory o mongo
│   ├── app.ts                           # Crea la instancia Express y monta middlewares/rutas
│   └── server.ts                        # Arranque local
├── api/index.ts                         # Entrypoint serverless para Vercel
├── tests/                               # auth, domain, savings, use-cases y api.integration (Vitest + Supertest)
├── docker-compose.yml                   # MongoDB local para desarrollo
└── .env.example                         # Plantilla de variables de entorno
```

---

## 3. Variables de entorno

Copia [.env.example](.env.example) a `.env`:

| Variable | Por defecto | Descripción |
|---|---|---|
| `STORAGE_MODE` | `memory` *(o `mongo` si `MONGODB_URI` está definido)* | Motor de persistencia: `memory` (demo local) o `mongo` (MongoDB Atlas / Docker). |
| `MONGODB_URI` | `""` | Cadena de conexión MongoDB (requerida si `STORAGE_MODE=mongo`). |
| `MONGODB_DB_NAME` | `ingreso_egresos` | Nombre de la base de datos en MongoDB. |
| `PORT` | `3000` | Puerto HTTP en desarrollo local (Vercel lo ignora). |
| `AUTH_SECRET` | secreto local en dev / obligatorio en prod | Clave HMAC para firmar las cookies de sesión (mínimo 32 caracteres en producción). |
| `CORS_ORIGINS` | `http://localhost:5173,http://127.0.0.1:5173,http://localhost:3000` | Orígenes permitidos separados por coma (CORS con `credentials: true`). |

---

## 4. Correr en local

### Modo demo en memoria (sin MongoDB)

```bash
cp .env.example .env
npm install
npm run dev
```

Abre `http://localhost:3000/api/v1/docs`. El usuario demo precargado es `demo@finanza.local` / `Demo1234!`.

### Modo MongoDB local con Docker Compose

```bash
docker compose up -d
# Edita .env: STORAGE_MODE=mongo y MONGODB_URI=mongodb://localhost:27017
npm run seed
npm run dev
```

### Scripts disponibles

| Script | Descripción |
|---|---|
| `npm run dev` | Servidor con recarga automática (`tsx watch`) |
| `npm run build` | Compila TypeScript a `dist/` |
| `npm start` | Ejecuta el servidor compilado (`dist/src/server.js`) |
| `npm run typecheck` | Verifica tipos sin emitir archivos (`tsc --noEmit`) |
| `npm run seed` | Carga datos demo iniciales en MongoDB |
| `npm test` | Ejecuta toda la suite de pruebas (`vitest run`) |
| `npm run test:watch` | Ejecuta pruebas en modo observador |

---

## 5. Pruebas

La suite en `tests/` cubre dominio, casos de uso, autenticación, metas de ahorro e integración HTTP completa con **Vitest + Supertest**:

```bash
npm test
npm run typecheck
npm run build
```

---

## 6. Despliegue en Vercel

```bash
npm i -g vercel
vercel login
vercel link                                    # ejecutar dentro de backend/
vercel env add STORAGE_MODE production         # mongo
vercel env add MONGODB_URI production          # URI de MongoDB Atlas
vercel env add MONGODB_DB_NAME production      # ingreso_egresos
vercel env add AUTH_SECRET production          # secreto aleatorio >= 32 caracteres
vercel env add CORS_ORIGINS production         # URL de tu frontend en producción
vercel --prod
```

`vercel.json` enruta todas las peticiones a `api/index.ts`, que exporta la aplicación Express. Si despliegas desde GitHub, configura **Root Directory = `backend`** y en MongoDB Atlas habilita acceso de red (`0.0.0.0/0` para serverless).
