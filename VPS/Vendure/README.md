# Vendure Installation Guide (Ubuntu 24.04)

This guide installs:

* Node.js 22
* npm
* PostgreSQL
* Vendure

Official documentation:

* [https://vendure.io/docs](https://vendure.io/docs)
* [https://github.com/vendure-ecommerce/vendure](https://github.com/vendure-ecommerce/vendure)

---

## 1. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Install Node.js 22

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
```

## 3. Verify node & npm

```bash
node -v
npm -v
```

---


> Vendure works with npm, Yarn, or pnpm. npm is the official default and requires no extra setup.

---

## 4. Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
psql --version
```

Start and enable PostgreSQL:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo systemctl status postgresql
```

---

## 5. Create Database and User

Open PostgreSQL:

```bash
sudo -u postgres psql
```

Run:

```sql
CREATE DATABASE vendure;
CREATE USER vendure_user WITH PASSWORD 'Vendure@2026';
GRANT ALL PRIVILEGES ON DATABASE vendure TO vendure_user;

\c vendure
GRANT ALL ON SCHEMA public TO vendure_user;
\q
```

Optional: allow the user to create databases:

```bash
sudo -u postgres psql -c "ALTER USER vendure_user CREATEDB;"
```

---

## 6. Test Database Connection

```bash
psql -h localhost -U vendure_user -d vendure
```

Exit:

```sql
\q
```

---

## 7. Create a New Vendure Project

```bash
cd ~
npx @vendure/create my-vendure-store
cd my-vendure-store
```

During setup, choose:

* Database: PostgreSQL
* Database name: `vendure`
* Username: `vendure_user`
* Password: your chosen password
* Host: `localhost`
* Port: `5432`

---

## 8. Start Development Server

```bash
npm run dev
```

By default:

* Shop API: `http://localhost:3000/shop-api`
* Admin API: `http://localhost:3000/admin-api`
* Admin UI: `http://localhost:3000/admin`

Default login:

* Username: `superadmin`
* Password: `superadmin`

---

## 9. Configure Environment Variables

Create or edit `.env`:

```env
APP_ENV=dev
PORT=3000
SUPERADMIN_USERNAME=superadmin
SUPERADMIN_PASSWORD=superadmin
COOKIE_SECRET=some-random-secret
DB_HOST=localhost
DB_PORT=5432
DB_NAME=vendure
DB_USERNAME=vendure_user
DB_PASSWORD=Vendure@2026
```

> If your password contains `@`, use URL encoding or choose a simpler password.

---

## 10. Populate the Database

```bash
npm run vendure populate
```

This creates:

* Database schema
* Sample products
* Superadmin user

---

## 12. Build for Production

Option 1 — Start Vendure server first (recommended)
Open terminal 1:
```bash
cd ~/vendure
npm run dev -w server
```
Then open terminal 2:
```bash
cd ~/vendure
npm run build
npm run build -w server
npm run build -w storefront
```
Also check your storefront env
Inside:
`apps/storefront/.env.local
`Verify something like:
`NEXT_PUBLIC_VENDURE_API_URL=http://localhost:3000/shop-api
`or
`VENDURE_API_URL=http://localhost:3000/shop-api`
depending on your setup.

Build Vendure Dashboard (IMPORTANT)
```bash
cd ~/vendure
npx vite build
This generates:
dist/dashboard
npm run build -w server
```

Start production server:

```bash
npm run start -w server
npm run start -w storefront
NODE_ENV=production npm run start -w server
```

Install PM2:
```bash
cd ~/vendure
npm install -g pm2
pm2 start npm --name vendure -- run start -w server
pm2 save
pm2 startup
```

---

# Useful Commands and workflow
Recommended workflow for Vendure monorepo
Development:
npm run dev -w server
npm run dev -w storefront
Production build:
npm run build -w server
npm run build -w storefront
But ensure the API server is reachable before storefront build.

```bash
npm run dev
npm run build
npm run start
npm run test
npm run lint
npm run vendure populate
```

---

# Database Backup and Restore

## Backup

```bash
pg_dump -U vendure_user -h localhost vendure > vendure_backup.sql
```

## Restore

```bash
psql -U vendure_user -h localhost -d vendure < vendure_backup.sql
```

---

# PostgreSQL Authentication (If Needed)

Edit:

```bash
sudo nano /etc/postgresql/<version>/main/pg_hba.conf
```

Use:

```conf
local   all             all                                     md5
host    all             all             127.0.0.1/32            md5
host    all             all             ::1/128                 md5
```

Reload PostgreSQL:

```bash
sudo systemctl reload postgresql
```

---

# Troubleshooting

## `Error: password authentication failed`

* Verify DB username and password.
* Check `pg_hba.conf`.
* Test manually:

```bash
psql -h localhost -U vendure_user -d vendure
```

## `Cannot find module` or dependency errors

```bash
rm -rf node_modules package-lock.json
npm install
```

## Port 3000 already in use

Use a different port in `.env`:

```env
PORT=3001
```

## Recreate Database

```bash
sudo -u postgres psql -c "DROP DATABASE vendure;"
sudo -u postgres psql -c "CREATE DATABASE vendure;"
```

Then:

```bash
npm run vendure populate
```

---