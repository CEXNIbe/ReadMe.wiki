### Preserve UAT users

###### Backup users
```bash
PGPASSWORD=$DB_PASS pg_dump -h $DB_HOST -U $DB_USER --disable-triggers --data-only --table sys_user $DB_NAME > user_backup.sql
```
###### Delete all users
After breakdown & setup, delete all users. This includes system users, they will be restored along with the other users
```bash
PGPASSWORD=$DB_PASS psql  -h $DB_HOST -U $DB_USER $DB_NAME -c "ALTER TABLE public.sys_user DISABLE TRIGGER ALL; DELETE FROM sys_user; ALTER TABLE public.sys_user ENABLE TRIGGER ALL;"
```
###### Restore users
```bash
PGPASSWORD=$DB_PASS psql -h $DB_HOST -U $DB_USER -d $DB_NAME -f $BACKUP_PATH;
```

#### Export create statement
```bash
pg_dump -h localhost -U postgres isight -t <table_name> --schema-only
```

#### Export column insert statements from a table
```bash
pg_dump -h localhost -U postgres -d isight --table=<table_name> --data-only --column-inserts  > /path/file.sql
```
#### Export specific insert statements for specific records from a table (Have to create a temp table/view)
* Create table with the rows you want to export
```sql
CREATE TABLE export_locations AS (SELECT * FROM sys_translation WHERE key='case.locations');
```
* From command line `pg_dump` the table
```bash
pg_dump --table=export_locations --data-only --column-inserts isight > data.sql
```
#### Backing up / Copying a database
```bash
pg_dump -h localhost -U postgres -d isight > /path/file.sql
```
#### Read into database from File
```bash
psql -h localhost -U postgres -d isight -f /path/file.sql
```

#### Run SQL File
```bash
psql -h localhost -U postgres -d isight < /path/file.sql
```

#### Find the connection info from inside the database
```sql
SELECT CURRENT_USER usr, :'HOST' host, inet_server_port() port;
```

#### (LOCAL ONLY) update new user "analyst" password to known "isight" password
```sql
update sys_user set password=(select password from sys_user where nick='isight'), salt=(select salt from sys_user where nick='isight'), password_expiry=null where nick='analyst';
```
#### (LOCAL ONLY) set isight user to sso user
```sql
update sys_user set sso_user=true, saml_id='isight' where nick='isight';
```