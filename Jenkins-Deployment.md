Download the word document from the IT Service Request.


## Orchestration

| Build Parameter| Description                                    |
| -------------- |:----------------------------------------------:|
| SAFETY_CHECK   | The DBASE INTERNAL IP address.                 |
| DESCRIPTION    | Provide a description, e.g. Initial Deploy     |
| GIT_TAG        | Your desired tag                               |
| BYPASS_TAG.    | uncheck to create a tag from branch GIT_BRANCH |
| GIT_BRANCH     | The branch to create a tag from                |
| TASK           | Other                                          |

**POSTRUN_SCRIPTS**: 
```bash
export NODE_ENV=development
make breakdown
make setup
make create-sample-users
```

**ENV**: 
```bash
ALLOWED_REFERERS=appName.i-sight.com
# add as needed
USAGE_SEAT_LIMIT=9
USAGE_STORAGE_LIMIT=10
USAGE_START_YEAR=202x
USAGE_START_MONTH=1-12
```

Build Project


Production
```
YF_ENABLED=true
YF_URL=<report server>
YF_URL_SVC=<report server>
YF_USER=
YF_PASSWORD=
YF_ORG_ID=1
YF_ORG=<org code>
```

Delete the isight2 account
```sql
update sys_user set deleted_date=now(), sys_active=false where nick='isight2';
```