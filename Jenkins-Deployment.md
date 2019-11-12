Download the word document from the IT Service Request.


## Orchestration

### Build Parameters

**SAFETY_CHECK**: The Database INTERNAL IP address.

**DESCRIPTION**: Provide a description, e.g. Initial Deploy

**GIT_TAG**: Desired tag

**BYPASS_TAG**: uncheck to create a new tag from a branch

**GIT_BRANCH**: The branch to build off

**TASK**: `Other`

**PRERUN_SCRIPTS**: Leave Blank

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
ES_USER=elastic
ES_PASS=changeme
MAIL_DISABLE_DNS_VALID=true
YF_ENABLED=true
YF_URL=https://report49.i-sight.com/
YF_URL_SVC=https://report49.i-sight.com/
YF_USER=admin@yellowfin.com.au
YF_PASSWORD=sgG6y6KKUteNjmMksebH
YF_ORG_ID=1
YF_ORG=sbk12
YELLOWFIN_IP=10.0.10.250
YELLOWFIN_PORT=80
```