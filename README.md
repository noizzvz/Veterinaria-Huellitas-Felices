# Veterinaria-Huellitas-Felices
Clínica Veterinaria Huellitas Felices  Aplicación web **full stack** para la Clínica Veterinaria Huellitas Felices. Permite a los tutores de mascotas conocer los servicios, el equipo clínico y agendar citas en línea sin colisiones de horario, junto con un **panel administrativo** protegido por roles.
## Stack Tecnológico

### Frontend (`/client`)
| Tecnología | Uso |
|---|---|
| React 18 + Vite | UI y bundling |
| React Router v6 | Navegación SPA |
| Bootstrap 5 + React-Bootstrap | Estilos (personalizado con SASS) |
| Bootstrap Icons | Iconografía |
| React Hook Form + Zod | Formularios y validación |
| Axios | Comunicación con la API |
| Context API | Estado global (Auth, Toast) |
| react-helmet-async | SEO y metadatos |

### Backend (`/server`)
| Tecnología | Uso |
|---|---|
| Node.js + Express | Servidor HTTP |
| Prisma ORM | Acceso a base de datos |
| SQLite (dev) / PostgreSQL (prod) | Base de datos |
| JWT en cookie `httpOnly` | Autenticación segura |
| bcryptjs | Hash de contraseñas |
| Zod | Validación de entradas |
| Helmet + CORS + Rate Limit | Seguridad |

---

## Paleta de Colores

| Rol | Nombre | Hex |
|---|---|---|
| Primario | Verde Salvia Profundo | `#1F6E6C` |
| Secundario | Menta Suave | `#E6F3F1` |
| Acento | Coral Cálido | `#E07A5F` |
| Información | Azul Suave | `#4A90A4` |
| Fondo general | — | `#F9FBFA` |
| Texto principal | — | `#1F2D30` |

---

## Requisitos

- **Node.js** >= 18
- **npm** >= 9

---

## Instalación y Ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/veterinaria-huellitas-felices.git
cd veterinaria-huellitas-felices
```

### 2. Configurar variables de entorno

```bash
cp server/.env.example server/.env
```

Edita `server/.env` con tus valores (ver sección [Variables de Entorno](#-variables-de-entorno)).

### 3. Instalar dependencias y preparar la base de datos

```bash
npm run setup
```

> En **Windows PowerShell** con política restringida de scripts usa: `npm.cmd run setup`

Este comando instala dependencias de `/server` y `/client`, genera el cliente Prisma, sincroniza el esquema SQLite y carga los datos de prueba (seed).

### 4. Iniciar en modo desarrollo

```bash
npm run dev
```

| Servicio | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:4000 |

---

## Variables de Entorno (`/server/.env`)

```env
NODE_ENV=development
PORT=4000
CLIENT_URL=http://localhost:5173
DATABASE_URL="file:./dev.db"
JWT_SECRET=cambia-este-secreto-largo-y-seguro-en-produccion
JWT_EXPIRES_IN=8h
```

### Migración a PostgreSQL

1. En `server/prisma/schema.prisma` cambia `provider = "sqlite"` → `provider = "postgresql"`
2. Reemplaza `DATABASE_URL` en `.env` con tu cadena de conexión PostgreSQL
3. Ejecuta:
   ```bash
   cd server
   npx prisma migrate deploy
   npm run db:seed
   ```

---

## Scripts Disponibles

### Raíz del proyecto

| Comando | Descripción |
|---|---|
| `npm run setup` | Instala dependencias y prepara la base de datos SQLite con seed |
| `npm run dev` | Inicia API y frontend en paralelo con `concurrently` |
| `npm run build` | Genera el bundle de producción en `/client/dist` |
| `npm run lint` | Ejecuta ESLint en `/server` y `/client` |
| `npm run format` | Formatea el código con Prettier |

### Backend (`/server`)

| Comando | Descripción |
|---|---|
| `npm run dev` | Servidor con hot-reload (`node --watch`) |
| `npm run start` | Servidor en producción |
| `npm run db:generate` | Genera cliente Prisma |
| `npm run db:push` | Sincroniza schema con la DB |
| `npm run db:seed` | Carga datos de prueba |
| `npm run db:setup` | Generate + push + seed en un paso |

---

## Estructura del Proyecto

```text
/
├── package.json              # Scripts raíz + concurrently
├── README.md
├── server/
│   ├── .env.example
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── seed.js
│   └── src/
│       ├── config/           # Variables de entorno
│       ├── controllers/      # Lógica de peticiones HTTP
│       ├── lib/              # Cliente Prisma singleton
│       ├── middlewares/      # Auth, error handler, rate limiter, sanitize
│       ├── routes/           # Definición de endpoints
│       ├── services/         # Lógica de negocio
│       ├── utils/            # AppError y utilidades
│       ├── validators/       # Esquemas Zod
│       ├── app.js
│       └── server.js
└── client/
    ├── index.html
    ├── vite.config.js
    ├── public/
    │   ├── favicon.svg
    │   └── images/
    └── src/
        ├── components/       # Componentes reutilizables
        ├── config/           # Configuración de Axios, etc.
        ├── context/          # AuthContext, ToastContext
        ├── pages/
        │   ├── admin/        # Panel administrativo
        │   └── public/       # Páginas públicas
        ├── services/         # Llamadas a la API
        ├── styles/           # custom.scss (variables SASS)
        ├── App.jsx
        └── main.jsx
```

---

## Credenciales de Prueba (Panel Admin)

Accede en `http://localhost:5173/admin/login`:

| Rol | Correo | Contraseña | Permisos |
|---|---|---|---|
| **Administrador** | `admin@huellitasfelices.cl` | `Admin1234!` | Acceso completo (Resumen, Citas, Servicios, Mensajes) |
| **Recepcionista** | `recepcion@huellitasfelices.cl` | `Recep1234!` | Resumen, Citas y Mensajes de contacto |

> [!CAUTION]
> Estas credenciales son **solo para desarrollo/demo**. Cámbialas antes de desplegar en producción y asegúrate de usar un `JWT_SECRET` fuerte.

---

## API — Endpoints Principales

| Método | Ruta | Descripción | Auth |
|---|---|---|---|
| `POST` | `/api/auth/login` | Iniciar sesión | No |
| `POST` | `/api/auth/logout` | Cerrar sesión | Si |
| `GET` | `/api/auth/me` | Usuario autenticado | Si |
| `GET` | `/api/services` | Listar servicios | No |
| `POST` | `/api/appointments` | Crear cita | No |
| `GET` | `/api/appointments` | Listar citas | Si |
| `GET` | `/api/veterinarians` | Listar veterinarios | No |
| `POST` | `/api/contact` | Enviar mensaje | No |
| `GET` | `/api/dashboard` | Resumen del panel | Si |
