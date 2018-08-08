#### Copy Insert Statements From Table
```sql
pg_dump -h localhost -U postgres -d isight --table=<table_name> --data-only --column-inserts  > /path/dump.sql
```