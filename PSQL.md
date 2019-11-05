### Preserve UAT users (NOT WORKING, don't have permission to disable triggers on uat)

###### Backup users
```bash
PGPASSWORD=$DB_PASS pg_dump -h $DB_HOST -U $DB_USER --disable-triggers --data-only --table sys_user $DB_NAME > user_backup.sql
```
###### Delete all users
After breakdown & setup, delete all users. This includes system users, they will be restored along with the other users
```bash
PGPASSWORD=$DB_PASS psql -h $DB_HOST -U $DB_USER $DB_NAME -c "ALTER TABLE public.sys_user DISABLE TRIGGER ALL; DELETE FROM sys_user; ALTER TABLE public.sys_user ENABLE TRIGGER ALL;"
```
###### Restore users
```bash
PGPASSWORD=$DB_PASS psql -h $DB_HOST -U $DB_USER -d $DB_NAME -f $BACKUP_PATH;
```

### Dump create/insert statements from table

###### table create statement
```bash
PGPASSWORD=$DB_PASS pg_dump -h $DB_HOST -U $DB_USER isight -t <table_name> --schema-only
```

###### data insert statements
```bash
PGPASSWORD=$DB_PASS pg_dump -h $DB_HOST -U $DB_USER -d isight --table=<table_name> --data-only --column-inserts > /path/file.sql
```

###### data insert statements with conditions
Create table with the rows you want to export
```sql
CREATE TABLE export_locations AS (SELECT * FROM sys_translation WHERE key='case.locations');
```
Dump the table you created
```bash
PGPASSWORD=$DB_PASS pg_dump --table=export_locations --data-only --column-inserts isight > data.sql
```

### Backup & Restore databse

###### Backup
```bash
PGPASSWORD=$DB_PASS pg_dump -h $DB_HOST -U $DB_USER -d $DB_NAME > /path/file.sql
```
###### Restore
```bash
PGPASSWORD=$DB_PASS psql -h $DB_HOST -U $DB_USER -d $DB_NAME -f /path/file.sql
```

### Miscellaneous
###### Run sql file
```bash
PGPASSWORD=$DB_PASS psql -h $DB_HOST -U $DB_USER -d $DB_NAME < /path/file.sql
```

###### Find the connection info from inside the database
```sql
SELECT CURRENT_USER usr, :'HOST' host, inet_server_port() port;
```

###### (LOCAL ONLY) update new user "analyst" password to known "isight" password
```sql
update sys_user set password=(select password from sys_user where nick='isight'), salt=(select salt from sys_user where nick='isight'), password_expiry=null where nick='analyst';
```
###### (LOCAL ONLY) set isight user to sso user
```sql
update sys_user set sso_user=true, saml_id='isight' where nick='isight';
```