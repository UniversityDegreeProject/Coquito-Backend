# Guía de Instalación y Arranque — Coquito Backend

Guía paso a paso para levantar `Coquito-Backend` desde cero en Windows (por ejemplo, tras formatear la computadora), incluyendo la instalación de herramientas con **Scoop**, base de datos en **Docker**, migraciones con **Prisma**, variables de entorno desde **Infisical** y túnel con **ngrok**.

---

## 1. Arquitectura rápida del Backend

- **Stack**: Node.js + TypeScript + Express 5 + Socket.IO + Prisma 7 (`@prisma/adapter-pg` + `pg`) + PostgreSQL 17.
- **Puertos por defecto**:
  - API REST + Socket.IO: `http://localhost:3000` (API bajo `/api`, WebSocket en `ws://localhost:3000`).
  - PostgreSQL (Docker): `localhost:5432`.
  - pgAdmin (Docker): `http://localhost:5050`.
- **Servicios externos integrados**:
  - **Resend** o **Nodemailer** para correos de verificación de cuenta y recuperación de contraseña.
  - **Libélula** (`https://api.libelula.bo/rest`) para generación y verificación de pagos QR.
  - **ngrok** para exponer el backend local por HTTPS (necesario para enlaces de correo desde otros dispositivos y para consumir la API desde el frontend a través del túnel).

---

## 2. Instalar herramientas base en Windows (Scoop + Docker)

### 2.1 Instalar Scoop

Abrir **PowerShell** (no requiere permisos de administrador) y ejecutar:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
```

Agregar el bucket `extras` (para herramientas adicionales como TablePlus):

```powershell
scoop bucket add extras
```

### 2.2 Instalar CLI y utilidades con Scoop

Ejecutar el siguiente comando para instalar el entorno base:

```powershell
scoop install git gh nvm pnpm ngrok 7zip curl jq
```

*(Opcional)* Si se desea un cliente visual ligero para PostgreSQL además de pgAdmin:

```powershell
scoop install tableplus
```

### 2.3 Instalar Node.js usando `nvm`

El proyecto fue trabajado con **Node.js v24.16.0** (a través de `nvm` instalado por Scoop):

```powershell
nvm install 24.16.0
nvm use 24.16.0
```

Verificar que todo responda correctamente (abrir una nueva terminal si `node` o `pnpm` no se reconocen de inmediato):

```powershell
git --version
node -v
pnpm -v
ngrok version
```

### 2.4 Instalar Docker Desktop

Docker Desktop no se instala desde Scoop. Descargarlo e instalarlo desde el sitio oficial de Docker y asegurarse de que **Docker Engine** esté iniciado antes de continuar:

```powershell
docker --version
docker compose version
```

---

## 3. Clonar el repositorio e instalar dependencias

```powershell
git clone https://github.com/UniversityDegreeProject/Coquito-Backend.git
cd Coquito-Backend
pnpm install
```

*(Nota: el repositorio incluye `package-lock.json`, pero funciona correctamente tanto con `pnpm install` como con `npm install`).*

---

## 4. Configurar variables de entorno (`.env`) desde Infisical

El archivo `.env` está ignorado en `.gitignore` y **no está en GitHub**.

1. Ingresar a **Infisical** iniciando sesión con Google en la cuenta **`iijandgii@gmail.com`**.
2. Copiar las variables guardadas del backend y crear el archivo `.env` en la raíz del proyecto (`Coquito-Backend/.env`).

> **Importante:** el archivo `.env.template` del repositorio está incompleto respecto a lo que exige el código (`src/config/env.adapter.ts` y `src/infrastructure/datasource/payment.datasource.impl.ts`). Asegurar que `.env` contenga todas las variables siguientes:

```env
# Servidor y entorno
PORT=3000
PUBLIC_PATH=public
NODE_ENV=development
JWT_SEED=<tu_jwt_seed_secreto>

# URLs (enlaces de email y CORS)
# Con ngrok activo:
WEBSERVICE_URL=https://transferable-lawana-roadworthy.ngrok-free.dev/api
# En desarrollo solo local (sin ngrok):
# WEBSERVICE_URL=http://localhost:3000/api
FRONTEND_URL=http://localhost:5173

# Base de datos PostgreSQL + Docker Compose
POSTGRES_USER=<usuario_postgres>
POSTGRES_PASSWORD=<password_postgres>
POSTGRES_DB=COQUITO_DB
POSTGRES_PORT=5432
POSTGRES_URL="postgresql://<usuario_postgres>:<password_postgres>@localhost:5432/COQUITO_DB"

# pgAdmin (Docker)
PGADMIN_DEFAULT_EMAIL=<email_pgadmin>
PGADMIN_DEFAULT_PASSWORD=<password_pgadmin>

# Proveedor de correo ("resend" o cualquier otro valor para Nodemailer)
MAILER_PROVIDER=resend
MAILER_FROM_EMAIL="Embutidos Coquito <soporte-coquito@jezedev.pro>"
RESEND_API_KEY=<tu_resend_api_key>

# Solo si MAILER_PROVIDER no es "resend" (Nodemailer)
MAILER_SERVICE=
MAILER_EMAIL=
MAILER_SECRET_KEY=

# Pasarela de pagos QR (Libélula)
LIBELULA_API_URL=https://api.libelula.bo/rest
LIBELULA_APP_KEY=<tu_libelula_app_key>
```

Notas clave sobre estas variables:
- `NODE_ENV=development` en local: si se coloca `production`, `src/data/postgres/index.ts` activa `ssl: { rejectUnauthorized: false }` en `pg.Pool` y `dotenv` deja de leer el archivo `.env`.
- `WEBSERVICE_URL` se usa en `EmailService` para generar los enlaces de verificación de correo (`/api/auth/verify-email/:token`) y restablecimiento de contraseña (`/api/auth/reset-password-page/:token`).

---

## 5. Levantar PostgreSQL y ejecutar migraciones de Prisma

1. Levantar los contenedores de PostgreSQL 17 y pgAdmin definidos en `docker-compose.yml`:

   ```powershell
   docker compose up -d
   ```

2. Generar el cliente de Prisma (crea la carpeta `generated/prisma`):

   ```powershell
   pnpm run build
   ```
   *(Equivale a `prisma generate`.)*

3. Aplicar todas las migraciones existentes en `prisma/migrations`:

   ```powershell
   pnpm run prisma:migrate:prod
   ```
   *(Equivale a `prisma migrate deploy`.)*

### Nota sobre el primer usuario Administrador

El proyecto no incluye un script de `seed` en `prisma/`, y según `prisma/schema.prisma` los usuarios nuevos se crean por defecto con `role = Vendedor` y `emailVerified = false`. Si la base de datos arranca vacía:
1. Registrar un usuario mediante `POST /api/auth/register`.
2. Abrir Prisma Studio (`pnpm exec prisma studio`) o pgAdmin (`http://localhost:5050`) / TablePlus y cambiar manualmente en la tabla `users` su `role` a `Administrador` y `email_verified` a `true`.

---

## 6. Configurar y levantar ngrok

El proyecto está preparado para trabajar con **ngrok** apuntando al puerto `3000`:
- `src/presentation/server.ts` ya incluye `"https://transferable-lawana-roadworthy.ngrok-free.dev"` en `allowedOrigins` y permite el header `"ngrok-skip-browser-warning"` en Express y Socket.IO.
- El frontend (`Coquitos-Dashboard`) envía ese mismo header automáticamente tanto en Axios como en Socket.IO.

### 6.1 Vincular la cuenta de ngrok (solo una vez tras formatear)

Obtener el authtoken desde el panel de ngrok e ingresarlo:

```powershell
ngrok config add-authtoken <TU_AUTHTOKEN_DE_NGROK>
```

Esto crea el archivo de configuración en `%LOCALAPPDATA%\ngrok\ngrok.yml`.

### 6.2 Iniciar el túnel hacia el backend

Con el dominio estático configurado en el proyecto:

```powershell
ngrok http --url=transferable-lawana-roadworthy.ngrok-free.dev 3000
```

> Si en algún momento cambia el dominio de ngrok (por usar uno aleatorio con `ngrok http 3000`), se debe actualizar:
> 1. `WEBSERVICE_URL` en `Coquito-Backend/.env`.
> 2. `allowedOrigins` en `Coquito-Backend/src/presentation/server.ts`.
> 3. `VITE_API_URL` en `Coquitos-Dashboard/.env`.

---

## 7. Iniciar el Backend

Con Docker corriendo (y `ngrok` iniciado en otra terminal si se va a usar el túnel):

```powershell
pnpm dev
```

La consola debe mostrar:

```text
Server is running on port 3000
Socket.IO ready on ws://localhost:3000
```

---

## 8. Orden de arranque diario (resumen)

1. Abrir **Docker Desktop** y asegurar que la base esté arriba: `docker compose up -d` (solo si no quedó corriendo).
2. En `Coquito-Backend`: `pnpm dev`.
3. En otra terminal: `ngrok http --url=transferable-lawana-roadworthy.ngrok-free.dev 3000`.
4. Levantar `Coquitos-Dashboard` siguiendo `SETUP_FRONTEND.md`.
