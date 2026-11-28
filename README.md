# ABC Inversiones App

Aplicación web y de escritorio/móvil (Tauri) de **ABC Inversiones** para la gestión integral de préstamos, portafolios de inversión, cuotas, pagos, comprobantes con OCR, notificaciones en tiempo real, auditoría y administración de usuarios.

---

## Stack Tecnológico

- **Framework y UI:** React 19, TypeScript, Vite 8 (`rolldown` / React Compiler), Tailwind CSS v4
- **Componentes y Gráficos:** `@base-ui/react`, `radix-ui`, `lucide-react`, `framer-motion`, `recharts`, `react-day-picker`, `react-advanced-cropper`, `react-photo-view`
- **Estado y Formularios:** TanStack React Query v5 (con persistencia en almacenamiento local), `react-hook-form`, `zod`
- **Enrutamiento:** `react-router-dom` v7 (`HashRouter`)
- **Tiempo real:** WebSocket (`/ws`) sincronizado con invalidación de caché en React Query (`RealtimeProvider`)
- **Empaquetado multiplataforma:** Tauri v2 (`src-tauri/`)

---

## Estructura del Proyecto

```text
src/
├── assets/          # Recursos estáticos (logos e iconografía)
├── components/      # Componentes compartidos, layout, drawers y UI base
├── contexts/        # AuthProvider y RealtimeProvider (WebSocket /ws)
├── features/        # Módulos de dominio (permisos, utilidades y paneles de préstamos)
├── hooks/           # Hooks personalizados y consultas React Query
├── lib/             # Cliente HTTP, adaptadores API, formateadores y query keys
├── pages/           # Vistas principales (dashboards por rol, préstamos, usuarios, auditoría, perfil, notificaciones)
└── types/           # Definiciones de tipos TypeScript
```

---

## Rutas y Vistas por Rol

La aplicación opera mediante `HashRouter` con protección de rutas autenticadas (`ProtectedRoute`) y control de permisos por rol (`owner`, `admin`, `investor`, `client`):

| Ruta | Vista | Roles con acceso |
| :--- | :--- | :--- |
| `/#/login` | Inicio de sesión y solicitud pública de acceso | Público (redirige a `/#/home` si hay sesión activa) |
| `/#/home` | Dashboard adaptado al rol (`AdminDashboard`, `InvestorDashboard`, `ClientDashboard`) | Todos los roles autenticados |
| `/#/loans` | Gestión y detalle de préstamos, cronograma, pagos y vouchers | `owner`, `admin`, `client` |
| `/#/investments` | Vista de portafolio e inversiones asignadas | `investor` (y roles administrativos) |
| `/#/users` | Gestión de usuarios operativos y cuentas Auth | `owner`, `admin` |
| `/#/requests` | Revisión de solicitudes de acceso (aprobación/rechazo) | `owner`, `admin` |
| `/#/audit` | Bitácora de auditoría con detalle de cambios por registro | `owner`, `admin` |
| `/#/notifications` | Centro de notificaciones y marcado de lectura en tiempo real | Todos los roles autenticados |
| `/#/profile` | Perfil de usuario, edición de datos, recorte/eliminación de avatar y cambio de contraseña | Todos los roles autenticados |

---

## Configuración

Crear un archivo `.env` en la raíz del proyecto a partir de `.env.example`:

```env
VITE_API_URL=http://localhost:3000
```

| Variable | Descripción | Valor por defecto |
| :--- | :--- | :--- |
| `VITE_API_URL` | URL base de `abc_inversiones_api` (REST y derivada a `ws://` / `wss://` para `/ws`) | `http://localhost:3000` |

---

## Scripts Disponibles

Ejecutar con `pnpm`:

| Comando | Descripción |
| :--- | :--- |
| `pnpm dev` | Inicia el servidor de desarrollo Vite en `http://localhost:5173` (`strictPort: true`). |
| `pnpm build` | Ejecuta validación de tipos (`tsc -b`) y genera el bundle optimizado (`vite build` con `codeSplitting` para `react-runtime` y `motion`). |
| `pnpm lint` | Ejecuta ESLint sobre el proyecto. |
| `pnpm preview` | Sirve localmente la compilación de producción generada en `dist/`. |
