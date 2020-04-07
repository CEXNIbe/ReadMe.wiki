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
| PRERUN_SCRIPTS | Leave Blank                                    |

**POSTRUN_SCRIPTS**: 
```bash
export NODE_ENV=development
make breakdown
make setup
make create-sample-users

# Round 2 & Beyound
export NODE_ENV=development
make users-export
make breakdown
make setup
make create-sample-users
make users-import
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
YELLOWFIN_IP=copy
YELLOWFIN_PORT=copy
```

Delete the isight2 account
```sql
update sys_user set deleted_date=now(), sys_active=false where nick='isight2';
```