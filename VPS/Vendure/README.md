# Vendure Installation Guide (Ubuntu 24.04 / 22.04)

> Note: Vendure does **not require Yarn**. The official scaffolding tool uses npm by default, and npm is the simplest option. You can still use Yarn if you prefer, but this guide uses npm throughout.

This guide installs:

* Node.js 20
* npm (recommended; Yarn optional)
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

## 2. Install Node.js 20

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

Verify:

```bash
node -v
npm -v
```

---

## 3. Verify npm

npm is installed automatically with Node.js.

```bash
npm -v
```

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

## 8. Install Dependencies (if needed)

```bash
npm install
```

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

## 11. Start Development Server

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

## 12. Build for Production

```bash
npm run build
```

Start production server:

```bash
npm run start
```

---

# Useful Commands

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

# Recommended Folder Structure

```text
~/my-vendure-store
├── src/
├── static/
├── .env
├── package.json
└── tsconfig.json
```

---

# Comparison: Medusa vs Vendure

| Feature        | Medusa             | Vendure             |
| -------------- | ------------------ | ------------------- |
| Language       | TypeScript         | TypeScript          |
| API            | REST + Modules     | GraphQL-first       |
| Admin UI       | Included           | Included            |
| Plugin System  | Excellent          | Excellent           |
| Multi-channel  | Good               | Excellent           |
| Learning Curve | Easier             | More advanced       |
| Best For       | Custom storefronts | Enterprise commerce |

---

# Official Resources

* [https://vendure.io/docs](https://vendure.io/docs)
* [https://github.com/vendure-ecommerce/vendure](https://github.com/vendure-ecommerce/vendure)
* [https://www.postgresql.org/docs/](https://www.postgresql.org/docs/)
* [https://nodejs.org/](https://nodejs.org/)

---

# Quick Install Summary

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install postgresql postgresql-contrib -y
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
corepack enable
corepack prepare yarn@stable --activate

sudo -u postgres psql
CREATE DATABASE vendure;
CREATE USER vendure_user WITH PASSWORD 'Vendure@2026';
GRANT ALL PRIVILEGES ON DATABASE vendure TO vendure_user;
\c vendure
GRANT ALL ON SCHEMA public TO vendure_user;
\q

npx @vendure/create my-vendure-store
cd my-vendure-store
npm run vendure populate
npm run dev
```

---

After installation, open:

* [http://localhost:3000/admin](http://localhost:3000/admin)

and log in with your superadmin credentials.
