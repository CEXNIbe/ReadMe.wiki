To setup oracle environment, follow the oracle setup guide doc in platform. ##Link Document


#### Login to oracle database
```bash
sqlplus <username>/<password>@//<host>/<service>
```

#### Executing an sql file
From the `SQL*Plus` command prompt, `@` the file. For example to run the file `create-users.sql`
```
SQL> @/path/to/file/create-users.sql
```