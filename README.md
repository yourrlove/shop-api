<p align="center">
  <img src="assets/card.svg" alt="shop-api — E-commerce REST API" width="100%">
</p>

# shop-api

Node.js/Express REST API for an e-commerce website: product catalog, carts, orders,
discounts, payments, uploads and admin endpoints.

## Features

- **Catalog** — products, SKUs, brands, catalogues (categories) and tags
- **Shopping** — carts and cart items, delivery information, orders
- **Discounts** — discount codes with associations to products/categories
- **Payments** — PayOS integration (`@payos/node`)
- **Uploads** — Multer + Cloudinary image uploads
- **Auth & roles** — JWT, bcrypt, cookie parsing; users, roles and permissions
- **API docs** — Swagger UI for the admin and web APIs
- **Docker** — `Dockerfile` and `docker-compose.yml` for running the API

## Tech stack

Node.js · Express 4 · MySQL via Sequelize (`sequelize-cli` migrations) ·
MongoDB via Mongoose · PayOS · Cloudinary · Swagger (`swagger-jsdoc`,
`swagger-ui-express`) · Docker

## Getting started

### Option 1 — Docker

```bash
docker compose up -d --build
```

### Option 2 — Local

1. Install and start MySQL and MongoDB.
2. Create the database and a user, e.g.:

   ```sql
   CREATE DATABASE shopdb;
   CREATE USER 'admin'@'localhost' IDENTIFIED BY 'letmein';
   GRANT ALL PRIVILEGES ON shopdb.* TO 'admin'@'localhost';
   FLUSH PRIVILEGES;
   ```

3. Install dependencies and configure the environment:

   ```bash
   npm install
   cp .env.sample .env   # then fill in the values
   ```

4. Run the database migrations:

   ```bash
   npm run migrate:up
   ```

5. Start the server:

   ```bash
   npm run start:dev     # nodemon
   # or: npm run start:prod
   ```

### Environment variables

See `.env.sample`. MySQL: `MYSQL_DB_PORT`, `MYSQL_DB_HOST`, `MYSQL_RDS_DB_HOST`,
`DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_CONNECTION_LIMIT`; MongoDB: `MONGO_DB_PORT`,
`MONGO_DB_HOST`; server: `SERVER_PORT`, `NODE_ENV`.

## API overview

The server mounts three routers in `src/app.js`:

| Prefix | Router | Contents |
|---|---|---|
| `/v1` | `src/routes/auth.js` | authentication |
| `/v1/admin` | `src/routes/admin/index.js` | users, roles, products, brands, catalogues, tags, orders, discounts; Swagger at `/v1/admin/api-docs` |
| `/v1/web` | `src/routes/web/index.js` | products, cart, orders, payment, delivery info, user; Swagger at `/v1/web/api-docs` |

`GET /` returns a small JSON index with the documentation links.

Swagger path files live in `src/configs/Documentation/` and
`src/configs/swagger/swagger-config.yaml`.

## Project layout

```
server.js                     starts the HTTP server (default port 3000)
src/
  app.js                      Express app, CORS, routes, error handling
  configs/                    MySQL, MongoDB, Cloudinary, Multer, CORS, Swagger
  constants/                  shared constants and domains
  controllers/                auth, user, role, product, brand, catalogue, tag,
                              cart, order, discount, payment, upload, delivery info
  core/                       response helpers (error/success)
  databases/                  Sequelize + Mongoose init and migrations
  helpers/                    shared helpers
  middlewares/                auth, upload, credentials
  models/                     Sequelize models (brand, cart, ..., discounts, orders)
  routes/                     auth, admin/* and web/* routers
  services/                   business logic per resource
flask-api/                    small Python helper service
```

## License

MIT
