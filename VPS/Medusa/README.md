# MedusaJS Installation Guide (Ubuntu 24.04 / 22.04)

This guide installs:

* [Node.js](https://nodejs.org/en?utm_source=chatgpt.com) (recommended v20)
* [Yarn Berry](https://yarnpkg.com/getting-started/install?utm_source=chatgpt.com)
* [PostgreSQL](https://www.postgresql.org/?utm_source=chatgpt.com)
* [MedusaJS](https://docs.medusajs.com?utm_source=chatgpt.com)
* [Turborepo](https://turborepo.com/docs?utm_source=chatgpt.com)

---

## 1. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Install Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
```

Verify:

```bash
node -v
npm -v
```

---

## 3. Enable Corepack and Yarn

```bash
corepack enable
corepack prepare yarn@stable --activate
yarn -v
```

---

## 4. Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
psql --version
```

Enable and start:

```bash
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo systemctl status postgresql
```

---

## 5. Create Database and User

Open PostgreSQL shell:

```bash
sudo -u postgres psql
```

Run:

```sql
CREATE DATABASE medusa;
CREATE USER medusa_user WITH PASSWORD 'Medusa@2026';
GRANT ALL PRIVILEGES ON DATABASE medusa TO medusa_user;

\c medusa
GRANT ALL ON SCHEMA public TO medusa_user;
\q
```

Grant database creation permission:

```bash
sudo -u postgres psql -c "ALTER USER medusa_user CREATEDB;"
sudo -u postgres psql -c "\du"
```

---

## 6. Test Database Login

```bash
psql -h localhost -U medusa_user -d medusa
```

Exit with:

```sql
\q
```

---

## 7. Database Connection String

Use this in your `.env` file:

```env
DATABASE_URL=postgres://medusa_user:Medusa@2026@localhost:5432/medusa
```

> If your password contains `@`, it should be URL-encoded as `%40`. A safer alternative is to use a password without special URL characters.

Example:

```env
DATABASE_URL=postgres://medusa_user:StrongMedusaPassword123!@localhost:5432/medusa
```

---

## 8. PostgreSQL Authentication (If Needed)

Edit:

```bash
sudo nano /etc/postgresql/<version>/main/pg_hba.conf
```

Replace `<version>` with your installed version, such as `16`.

Ensure these lines exist:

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

# 9. Clone Your Medusa Project

```bash
cd ~
git clone <your-repository-url> medusa
cd medusa
```

If you already have the project, just:

```bash
cd ~/medusa
```

---

## 10. Install Dependencies

```bash
yarn install
```

---

## 11. Fix `package.json` Scripts for Yarn 4

If your `package.json` contains:

```json
"dev": "yarn -r dev",
"build": "yarn -r build"
```

replace them with:

```json
"scripts": {
  "dev": "turbo dev",
  "build": "turbo build",
  "start": "turbo start",
  "lint": "turbo lint",
  "test": "turbo test",
  "backend:seed": "turbo seed --filter=@dtc/backend",
  "backend:dev": "turbo dev --filter=@dtc/backend",
  "storefront:dev": "turbo dev --filter=@dtc/storefront"
}
```

### Automatic Fix

```bash
sed -i 's/"dev": "yarn -r dev"/"dev": "turbo dev"/' package.json
sed -i 's/"build": "yarn -r build"/"build": "turbo build"/' package.json
```

---

## 12. Install Turborepo

```bash
yarn add -D turbo
```

---

## 13. Create `.env`

In your backend app (for example `apps/backend/.env` or wherever your project expects it), set:

```env
DATABASE_URL=postgres://medusa_user:StrongMedusaPassword123!@localhost:5432/medusa
```

Also add any other required Medusa environment variables for your project.

---

## 14. Seed the Database

```bash
yarn backend:seed
```

---

## 15. Start Development

```bash
yarn dev
```

This should start:

* Backend: `http://localhost:9000`
* Storefront: `http://localhost:8000`

---

# Production Build

Build first:

```bash
yarn build
```

Then start:

```bash
yarn start
```

---

# Database Backup and Restore

### Backup

```bash
pg_dump -U medusa_user -h localhost medusa > medusa_backup.sql
```

### Restore

```bash
psql -U medusa_user -h localhost -d medusa < medusa_backup.sql
```

---

# Useful Commands

```bash
yarn backend:dev
yarn storefront:dev
yarn lint
yarn test
```

---

# Troubleshooting

## `Unknown Syntax Error: Unsupported option name ("-r")`

Fix the scripts in `package.json` as shown above.

## `turbo: command not found`

Install turbo:

```bash
yarn add -D turbo
```

## `Could not find a production build in the '.next' directory`

Use:

```bash
yarn dev
```

or run:

```bash
yarn build
yarn start
```

## Database Connection Errors

Verify:

```bash
sudo systemctl status postgresql
psql -h localhost -U medusa_user -d medusa
```

---

# Official Documentation

* [MedusaJS Documentation](https://docs.medusajs.com?utm_source=chatgpt.com)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/?utm_source=chatgpt.com)
* [Yarn Documentation](https://yarnpkg.com/?utm_source=chatgpt.com)
* [Turborepo Documentation](https://turborepo.com/docs?utm_source=chatgpt.com)

---

After completing the steps above, your Medusa project should be running successfully with:

```bash
yarn dev
```
