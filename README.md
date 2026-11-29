# Embutidos Coquito — Backend API & Tiempo Real

![Node.js](https://img.shields.io/badge/Node.js-24-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?style=flat-square&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)

API RESTful y servidor WebSocket en tiempo real para el sistema POS y de gestión comercial de **Embutidos Coquito**. Construido bajo principios de **Clean Architecture**, gestiona inventario estándar y por lotes de peso variable, ventas multi-método con pagos QR transaccionales, cierres de caja, auditoría de actividad y autenticación con verificación por correo.

> **Repositorio Frontend:** [UniversityDegreeProject/Coquitos-Dashboard](https://github.com/UniversityDegreeProject/Coquitos-Dashboard)

---

## Arquitectura del sistema

El proyecto separa la lógica de negocio de los detalles de infraestructura y entrega (`presentation` -> `domain` <- `infrastructure`), desacoplando casos de uso, entidades, DTOs, repositorios y datasources.

```mermaid
flowchart LR
    Client["Frontend POS (React + Socket.IO)"] -->|HTTP REST / JWT| Express["Presentation Layer (Routes & Controllers)"]
    Client <-->|WebSockets| Socket["SocketService (Singleton IO)"]
    Express --> UseCases["Domain Layer (Use Cases, Entities & Services)"]
    UseCases --> Repo["Domain Repositories (Interfaces)"]
    Repo -.->|Implementación| Infra["Infrastructure Layer (Datasources & Repositories)"]
    Infra --> Prisma["Prisma 7 (@prisma/adapter-pg)"]
    Prisma --> DB[("PostgreSQL 17")]
    UseCases -->|Email Verification & Reset| Mailer["EmailService (Resend / Nodemailer)"]
    UseCases -->|Cobros QR| Libelula["Pasarela Libélula API"]
```

### Estructura de carpetas (`src/`)

```text
src/
├── app.ts                 # Punto de entrada de la aplicación
├── config/                # Adaptadores de entorno, JWT, bcrypt, Resend y Nodemailer
├── data/postgres/         # Pool de PostgreSQL + PrismaPg adapter
├── domain/                # Núcleo de negocio independiente del framework
│   ├── datasource/        # Contratos de acceso a datos
│   ├── dto/               # Objetos de transferencia y validación
│   ├── entities/          # Entidades del dominio
│   ├── errors/            # Excepciones HTTP personalizadas
│   ├── repositories/      # Contratos de repositorios
│   ├── schemas/           # Esquemas de validación con Zod
│   ├── services/          # EmailService, ActivityLoggerService y QrCheckoutService
│   └── use-cases/         # Casos de uso por módulo
├── infrastructure/        # Implementación de datasources y repositorios con Prisma / Axios
└── presentation/          # Servidor Express + Socket.IO, middlewares JWT y rutas REST
```

---

## Flujo destacado: Pago QR con Reserva Atómica de Stock

Para evitar que dos cajeros vendan las últimas unidades o lotes de un producto de forma simultánea mientras esperan la confirmación de un pago QR, `QrCheckoutService` implementa un checkout transaccional con idempotencia sobre `QrCheckoutSession`:

```mermaid
sequenceDiagram
    actor Cajero
    participant API as Backend (QrCheckoutService)
    participant DB as PostgreSQL (Prisma Tx)
    participant Lib as Pasarela Libélula

    Cajero->>API: POST /api/payments/generate-qr
    API->>Lib: Registrar deuda y generar QR
    Lib-->>API: qr_simple_url + codigo_recaudacion
    API->>DB: Transacción atómica: decrementa stock/lote + crea QrCheckoutSession (Reservado)
    API-->>Cajero: Devuelve imagen/URL QR

    alt Pago confirmado
        Cajero->>API: GET /api/payments/status/:id
        API->>Lib: Verificar estado del pago
        Lib-->>API: pagado = true
        API->>DB: Crea Sale + actualiza CashRegister + marca sesión Completado (idempotente)
        API-->>Cajero: Venta completada
    else Cajero cancela o cambia de método
        Cajero->>API: POST /api/payments/cancel-qr
        API->>DB: Restaura stock/lote + marca sesión Cancelado
        API-->>Cajero: Reserva liberada
    end
```

---

## Módulos de la API (`/api/*`)

| Ruta base | Responsabilidad |
| :--- | :--- |
| `/api/auth` | Login, registro, verificación de email, refresh token y recuperación de contraseña |
| `/api/users` | Gestión de usuarios, roles (`Administrador` / `Vendedor`) y estados |
| `/api/categories` | Administración de categorías de productos |
| `/api/products` | Catálogo de productos estándar, peso variable y lotes (`ProductBatch`) |
| `/api/stock-movements` | Registro y consulta de movimientos de inventario |
| `/api/customers` | Gestión de clientes (`Regular`, `VIP`, `Ocasional`) |
| `/api/cash-register` | Apertura, consulta activa y cierre de caja por vendedor |
| `/api/sales` | Registro y gestión de ventas e ítems |
| `/api/payments` | Generación, verificación de estado y cancelación de cobros QR (Libélula) |
| `/api/reports` | Endpoints analíticos para exportación y métricas del dashboard |
| `/api/activity-logs` | Auditoría de acciones ejecutadas por los usuarios |
| `/api/system-config` | Parámetros de configuración del sistema |

> El detalle completo de endpoints, payloads y respuestas se encuentra en [API_DOCUMENTATION.md](./API_DOCUMENTATION.md).

---

## Modelo de datos (PostgreSQL + Prisma)

- **Identidad y auditoría:** `User`, `ActivityLog`, `SystemConfig`.
- **Catálogo e inventario:** `Category`, `Product` (soporta `isVariableWeight` y `pricePerKg`), `ProductBatch` (peso, precio unitario y fecha de vencimiento), `StockMovement`.
- **Operación comercial:** `Customer`, `CashRegister` (desglose por efectivo, tarjeta y QR), `Sale`, `SaleItem`, `QrCheckoutSession`.

---

## Inicio rápido (Desarrollo local)

### Requisitos previos
- **Node.js** (v20+ / probado con v24) y **pnpm** (o `npm`)
- **Docker** y **Docker Compose** (o PostgreSQL 17 local)

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/UniversityDegreeProject/Coquito-Backend.git
cd Coquito-Backend
pnpm install
```

### 2. Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto (este archivo nunca debe subirse al repositorio). Plantilla de referencia con valores de ejemplo:

```env
# Servidor
PORT=3000
PUBLIC_PATH=public
NODE_ENV=development
JWT_SEED=reemplazar_por_una_clave_secreta_segura

# URLs (para enlaces en correos y CORS)
WEBSERVICE_URL=http://localhost:3000/api
FRONTEND_URL=http://localhost:5173

# Base de datos (Docker Compose + Prisma)
POSTGRES_USER=postgres_user
POSTGRES_PASSWORD=postgres_password
POSTGRES_DB=COQUITO_DB
POSTGRES_PORT=5432
POSTGRES_URL="postgresql://postgres_user:postgres_password@localhost:5432/COQUITO_DB"

# pgAdmin
PGADMIN_DEFAULT_EMAIL=admin@ejemplo.com
PGADMIN_DEFAULT_PASSWORD=admin_password

# Correos ("resend" o configuración SMTP vía Nodemailer)
MAILER_PROVIDER=resend
MAILER_FROM_EMAIL="Embutidos Coquito <no-reply@ejemplo.com>"
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxx

# Pasarela QR (Libélula)
LIBELULA_API_URL=https://api.libelula.bo/rest
LIBELULA_APP_KEY=tu_app_key_de_libelula
```

### 3. Levantar base de datos, generar cliente y migrar

```bash
docker compose up -d
pnpm run build
pnpm run prisma:migrate:prod
```

### 4. Iniciar el servidor en desarrollo

```bash
pnpm dev
```

El servidor quedará escuchando en `http://localhost:3000` y Socket.IO en `ws://localhost:3000`.

### Scripts disponibles

| Comando | Descripción |
| :--- | :--- |
| `pnpm dev` | Inicia el servidor en modo watch con `tsx` |
| `pnpm build` | Genera el cliente de Prisma (`prisma generate`) |
| `pnpm start` | Ejecuta el servidor con `tsx` sin watch |
| `pnpm prisma:migrate:prod` | Aplica las migraciones pendientes (`prisma migrate deploy`) |

> Para la guía completa de entorno en Windows (Scoop, `nvm`, Infisical y configuración de túneles con `ngrok`), consultar [SETUP_BACKEND.md](./SETUP_BACKEND.md).
