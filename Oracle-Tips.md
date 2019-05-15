To setup an oracle environment locally, follow the [setup guide in platform](https://github.com/i-Sight/isight_main_v5_beta/blob/develop/docs/deployment/oracle_setup.md).


#### Logging in to an oracle database
The default port (1521), is used a port is not specified
```bash
sqlplus ${DB_USER}/${DB_PASS}@//${DB_HOST}:${DB_PORT}/${DB_NAME}
```

#### Executing an sql file
From the `SQL*Plus` prompt, `@` the file. For example to run the file `create-users.sql`
```
SQL> @/path/to/file/create-users.sql
```