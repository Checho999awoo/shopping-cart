# Ecommerce Microservices

Aplicación de e-commerce construida con una arquitectura simple de microservicios. El proyecto incluye un frontend en React, un API Gateway en Express, un servicio de productos y un servicio de órdenes conectados a PostgreSQL.

## Arquitectura

```text
frontend (Vite + React)
        |
        v
gateway :3000
  |- /api/auth
  |- /api/products  -> products-service :3001
  '- /api/orders    -> orders-service   :3002

products-service :3001 -> PostgreSQL
orders-service   :3002 -> PostgreSQL
```

## Tecnologías

- React 19 + Vite
- Tailwind CSS
- Node.js + Express
- PostgreSQL
- JWT para autenticación
- Axios y `http-proxy-middleware`

## Estructura del proyecto

```text
.
|- frontend/
|- gateway/
|- products-service/
|- orders-service/
|- package.json
'- .env
```

## Funcionalidades

- Listado público de productos
- Login con JWT
- Carrito de compras en memoria del frontend
- Creación de pedidos protegida por token
- Validación y descuento de stock al confirmar un pedido
- Consulta de pedidos por usuario

## Credenciales demo

- Email: `ana@demo.com`
- Password: `123456`

## Puertos usados

- Frontend: `5173` en desarrollo con Vite
- Gateway: `3000`
- Products Service: `3001`
- Orders Service: `3002`
- PostgreSQL: `5432`

## Variables de entorno

### Raíz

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

Este servicio usa `dotenv` en `products-service/src/db.js` y `products-service/src/index.js`, por lo que necesita variables equivalentes a las de la raíz:

```env
PORT=3001
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=root
```

## Base de datos

El código espera al menos estas tablas:

- `products`
- `orders`
- `order_items`

No hay migraciones ni scripts SQL versionados en el repositorio, así que la creación del esquema debe hacerse manualmente.

## Instalación

Instala dependencias en las carpetas que sí incluyen `package.json`:

```bash
npm install
cd frontend && npm install
cd ../gateway && npm install
```

Nota: `products-service` y `orders-service` no tienen `package.json` dentro del repositorio actual. Para ejecutarlos correctamente debes agregar sus manifiestos o instalar manualmente sus dependencias (`express`, `cors`, `dotenv`, `pg` y `axios` en orders).

## Ejecución en desarrollo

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

1. El frontend consulta productos públicos desde `GET /api/products`.
2. El usuario inicia sesión en `POST /api/auth/login`.
3. El token JWT se guarda en `localStorage`.
4. Al confirmar compra, el frontend envía el pedido a `POST /api/orders`.
5. El servicio de órdenes valida stock en `products-service`, calcula el total, guarda la orden y descuenta inventario.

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
- `GET /api/orders/user/:userId` `auth`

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

## Estado actual del repositorio

- El frontend ya tiene implementación funcional con catálogo, login y carrito.
- El gateway ya resuelve autenticación y proxy hacia microservicios.
- Los servicios backend están implementados, pero faltan archivos de soporte importantes para una puesta en marcha limpia del proyecto:
  - `package.json` en `products-service`
  - `package.json` en `orders-service`
  - scripts SQL o migraciones

## Posibles mejoras

- Persistir el carrito
- Agregar registro de usuarios
- Mover secretos a variables de entorno en todas las rutas
- Agregar validación de payloads
- Incorporar migraciones y seed de base de datos
- Añadir Docker Compose para levantar todo el stack
