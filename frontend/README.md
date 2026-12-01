<div align="center">

# Finanza — Frontend SPA

### Interfaz moderna en React 18 + Vite + Tailwind CSS 4 + `shadcn/ui`.

**Dashboard interactivo, movimientos, categorías, metas de ahorro, reportes y personalización de tema.**

[![React 18](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS 4](https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square)](https://ui.shadcn.com/)
[![Vitest](https://img.shields.io/badge/Vitest%20%2B%20Testing%20Library-6E9F18?style=flat-square&logo=vitest&logoColor=white)](https://vitest.dev/)

**[README Principal](../README.md) · [Backend](../backend/README.md)**

[Inicio rápido](#1-inicio-rápido) · [Rutas y vistas](#2-rutas-y-vistas) · [Estructura del proyecto](#3-estructura-del-proyecto) · [Conexión con la API](#4-conexión-con-la-api) · [Scripts y pruebas](#5-scripts-y-pruebas)

</div>

---

## 1. Inicio rápido

Asegúrate de tener el backend corriendo en local (`http://localhost:3000`, ver [backend/README.md](../backend/README.md)).

```bash
cd frontend
# Crea .env.local apuntando a tu backend local:
# VITE_API_URL=http://localhost:3000/api/v1
npm install
npm run dev
```

Abre `http://localhost:5173/`. Si el backend corre en modo demo (`STORAGE_MODE=memory`), puedes crear una cuenta nueva o ingresar con:
- **Correo:** `demo@finanza.local`
- **Contraseña:** `Demo1234!`

---

## 2. Rutas y vistas

Cuando no existe sesión activa, la aplicación muestra `AuthPage` (registro e inicio de sesión). Una vez autenticado, `AppShell` habilita las siguientes rutas:

| Ruta | Módulo | Funcionalidades principales |
|---|---|---|
| `/` | `DashboardPage` | KPIs animados, balance del período, gráficos de tendencia y distribución (Recharts), últimos movimientos y resumen de metas |
| `/movements` | `MovementsPage` | Listado paginado, filtros por fecha/tipo/categoría, búsqueda textual, creación/edición/eliminación y exportación CSV |
| `/categories` | `CategoriesPage` | Vista en tarjetas y tabla resumen por categoría, CRUD completo y selector de color |
| `/savings` | `SavingsPage` | Gestión de metas de ahorro, barra de progreso y registro de aportes/retiros con historial |
| `/reports` | `ReportsPage` | Análisis financiero detallado por rango de fechas y exportación de reportes |
| `/settings` | `SettingsPage` | Preferencias de interfaz (tema claro/oscuro/sistema) y moneda preferida |

---

## 3. Estructura del proyecto

```text
frontend/
├── components.json                  # Configuración de shadcn/ui
├── .env.example                     # Plantilla de variable VITE_API_URL
└── src/
    ├── app/
    │   └── App.tsx                  # Enrutamiento React Router, guard de sesión y modales globales
    ├── components/ui/               # Primitivas shadcn/ui sobre Radix UI (button, card, dialog, table, chart, etc.)
    ├── lib/utils.ts                 # Helper de clases Tailwind
    ├── modules/
    │   ├── auth/                    # AuthPage + pruebas
    │   ├── dashboard/               # DashboardPage, DashboardCharts, RecentAndGoalSection
    │   ├── movements/               # MovementsPage + MovementModal
    │   ├── categories/              # CategoriesPage, CategoryCardGrid, CategorySummaryTable, CategoryModal + pruebas
    │   ├── savings/                 # SavingsPage, SavingsGoalModal, SavingsMovementModal + pruebas
    │   ├── reports/                 # ReportsPage
    │   └── settings/                # SettingsPage + pruebas
    ├── services/
    │   └── api.ts                   # Cliente HTTP único con credentials: 'include' y manejo de ApiError
    ├── shared/
    │   ├── components/              # AppShell, DateRangeBar, KpiCard, ColorPickerField, FeedbackStates
    │   ├── context/                 # AuthContext y PreferencesContext
    │   └── utils/                   # format, date-presets, query-cache, useCachedQuery, useAnimatedNumber
    ├── types/finance.ts             # Tipos compartidos con el contrato de la API
    ├── test/setup.ts                # Configuración de Testing Library / jsdom
    ├── index.css                    # Estilos globales y tokens Tailwind CSS 4
    └── main.tsx                     # Punto de entrada React
```

---

## 4. Conexión con la API

El cliente en `src/services/api.ts` lee la URL base desde `VITE_API_URL` y envía cookies de sesión en cada petición (`credentials: 'include'`).

Crea un archivo `frontend/.env.local` (ignorado por Git) para desarrollo local:

```dotenv
VITE_API_URL=http://localhost:3000/api/v1
```

> [!IMPORTANT]
> El archivo [.env.example](.env.example) apunta al despliegue de referencia en Vercel. Para desarrollar y probar sin alterar datos remotos, utiliza siempre `frontend/.env.local` apuntando a tu backend local.

---

## 5. Scripts y pruebas

| Script | Descripción |
|---|---|
| `npm run dev` | Levanta el servidor de desarrollo Vite (`--host 0.0.0.0`) |
| `npm run build` | Verifica TypeScript (`tsc -b`) y genera el bundle de producción en `dist/` |
| `npm run preview` | Previsualiza el build de producción en local |
| `npm run typecheck` | Chequeo de tipos sin emitir archivos (`tsc --noEmit`) |
| `npm test` | Ejecuta todas las pruebas unitarias y de componentes (`vitest run`) |
| `npm run test:watch` | Ejecuta Vitest en modo observador |

```bash
npm test && npm run typecheck && npm run build
```
