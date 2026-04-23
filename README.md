# Ecommerce Microservices

Aplicacion de e-commerce construida con una arquitectura simple de microservicios. El proyecto incluye un frontend en React, un API Gateway en Express, un servicio de productos y un servicio de ordenes conectados a PostgreSQL.

## Arquitectura

```text
frontend (Vite + React) :5173
        |
        v
gateway (Express) :3000
  |- /api/auth
  |- /api/products  -> products-service :3001
  '- /api/orders    -> orders-service   :3002

products-service :3001 -> PostgreSQL
orders-service   :3002 -> PostgreSQL
```

## Stack

- React 19 + Vite
- Tailwind CSS
- Node.js + Express
- PostgreSQL
- JWT para autenticacion
- Axios y `http-proxy-middleware`

## Estructura del proyecto

```text
.
|- frontend/
|- gateway/
|- orders-service/
|- products-service/
|- package.json
'- README.md
```

## Funcionalidades

- Catalogo publico de productos
- Login con JWT usando credenciales demo
- Carrito de compras en memoria desde React Context
- Creacion de pedidos protegida por token
- Validacion de stock antes de confirmar la orden
- Descuento de inventario despues de crear un pedido
- Consulta de pedidos por usuario

## Credenciales demo

- Email: `ana@demo.com`
- Password: `123456`

## Puertos

- Frontend: `5173`
- Gateway: `3000`
- Products Service: `3001`
- Orders Service: `3002`
- PostgreSQL: `5432`

## Variables de entorno

### Raiz del proyecto

Archivo `.env`:

```env
PORT=3001
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=root
```

### Gateway

Archivo `gateway/.env`:

```env
PORT=3000
JWT_SECRET=secreto_seguro_ecommerce_2024
PRODUCTS_SERVICE=http://localhost:3001
ORDERS_SERVICE=http://localhost:3002
```

Nota: el codigo actual usa targets fijos `http://localhost:3001` y `http://localhost:3002` en `gateway/src/index.js`, y el login usa un secreto hardcodeado en `gateway/src/routes/auth.js`.

### Orders Service

Archivo `orders-service/.env`:

```env
PORT=3002
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=root
PRODUCTS_SERVICE_URL=http://localhost:3001
```

### Products Service

Este servicio tambien carga variables con `dotenv`, por lo que necesita valores equivalentes a estos:

```env
PORT=3001
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=root
```

## Base de datos

El proyecto espera al menos estas tablas:

- `products`
- `orders`
- `order_items`

No hay migraciones ni scripts SQL versionados en el repositorio, asi que el esquema debe crearse manualmente.

## Instalacion

Instala dependencias donde existe `package.json`:

```bash
npm install
cd frontend
npm install
cd ../gateway
npm install
```

Nota: `products-service` y `orders-service` no tienen `package.json` dentro del repositorio actual. El `package.json` de la raiz contiene dependencias backend comunes, pero para levantar ambos servicios desde sus carpetas necesitas agregar sus manifiestos o instalar sus dependencias manualmente.

## Ejecucion en desarrollo

Abre 4 terminales:

### 1. Products Service

```bash
cd products-service
node src/index.js
```

### 2. Orders Service

```bash
cd orders-service
node src/index.js
```

### 3. Gateway

```bash
cd gateway
node src/index.js
```

### 4. Frontend

```bash
cd frontend
npm run dev
```

Luego abre `http://localhost:5173`.

## Flujo principal

1. El frontend consulta productos publicos con `GET /api/products`.
2. El usuario inicia sesion en `POST /api/auth/login`.
3. El token JWT se guarda en `localStorage`.
4. El frontend envia el pedido a `POST /api/orders`.
5. El servicio de ordenes valida stock, calcula total, guarda la orden y descuenta inventario en products-service.

## Endpoints principales

### Gateway

- `GET /api/health`
- `POST /api/auth/login`
- `GET /api/products`
- `GET /api/products/:id`
- `POST /api/products` `auth`
- `PATCH /api/products/:id/stock` `auth`
- `DELETE /api/products/:id` `auth`
- `POST /api/orders` `auth`

### Products Service

- `GET /health`
- `GET /products`
- `GET /products/:id`
- `POST /products`
- `PATCH /products/:id/stock`
- `DELETE /products/:id`

### Orders Service

- `GET /health`
- `POST /orders`
- `GET /orders/user/:userId`

## Estado actual

- El frontend ya incluye catalogo, login y carrito.
- El gateway resuelve autenticacion y proxy hacia los microservicios.
- Los servicios backend estan implementados y conectados a PostgreSQL.
- Todavia faltan migraciones, seed y manifiestos independientes para `products-service` y `orders-service`.

## Mejoras pendientes

- Persistir carrito
- Agregar registro de usuarios
- Mover secretos a variables de entorno de forma consistente
- Agregar validacion de payloads
- Incorporar migraciones y seed de base de datos
- Añadir Docker Compose para levantar todo el stack
