# Repository configuration:
Automated repository configuration:

```console
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
```

# Install PostgreSQL:

```console
sudo apt install postgresql-18
```

```console
sudo service postgresql start
sudo -u postgres psql
```
# Usefull commands
psql -U postgres

You can then run \l to list all the databases.
From this, select the one you want to connect to by running \c <database_name>.
If you want to delete a database, run DROP DATABASE <database_name>;.
You can also run this dropdb <database_name>.
createdb your_database_name / CREATE DATABASE new_database_name;
