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
