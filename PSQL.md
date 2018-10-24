#### Copy Insert Statements From Table
```bash
pg_dump -h localhost -U postgres -d isight --table=<table_name> --data-only --column-inserts  > /path/file.sql
```
#### Backing up / Copying a database
```bash
pg_dump -h localhost -U postgres -d isight > /path/file.sql
```
#### Read from File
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