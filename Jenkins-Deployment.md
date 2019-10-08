Download the word document from the IT Service Request.


## Orchestration
Click on client from the `All`
Build with parameters from left nav

### Build Parameters

**SAFETY_CHECK**: The Database INTERNAL IP address.

**DESCRIPTION**: Provide a description, e.g. Initial Deploy

**GIT_TAG**: Desired tag

**BYPASS_TAG**: unchecked if you are specifying a branch below

**GIT_BRANCH**: The branch to build off, used if BYPASS_TAG is checked

**TASK**: Other

**PRERUN_SCRIPTS**: Leave Blank

**POSTRUN_SCRIPTS**: 
```bash
export NODE_ENV=development
make breakdown
make setup
make create-sample-users
```
Build Project
