## Useful Commands.

### Database

Log into local db
```bash
psql -h localhost -U postgres isight
```
Dump table creation statement
```bash
pg_dump -h localhost -U postgres isight -t <table_name> --schema-only
```

### SCP
#### AWS Prod
```bash
mkdir temp_dir
cd temp_dir

scp -r -i ~/keys/prod/prod_nscale cexusprodadmin@<old_service_host>:/home/cexusprodadmin/cert/ ./
scp -i ~/keys/prod/prod_nscale cexusprodadmin@<old_service_host>:/home/cexusprodadmin/server.env ./
scp -i ~/keys/prod/prod_nscale cexusprodadmin@<old_service_host>:/home/cexusprodadmin/container-run.sh ./

scp -r -i ~/keys/prod/prod_nscale ./cert/ cexusprodadmin@<new_service_host>:/home/cexusprodadmin/
scp -i ~/keys/prod/prod_nscale ./server.env cexusprodadmin@<new_service_host>:/home/cexusprodadmin/
scp -i ~/keys/prod/prod_nscale ./container-run.sh cexusprodadmin@<new_service_host>:/home/cexusprodadmin/

cd ..
rm -rf temp_dir
```

#### AWS UAT
```bash
mkdir temp_dir
cd temp_dir

scp -r -i ~/keys/stage/stage_nscale cexstageadmin@<old_service_host>:/home/cexstageadmin/cert/ ./
scp -i ~/keys/stage/stage_nscale cexstageadmin@<old_service_host>:/home/cexstageadmin/server.env ./
scp -i ~/keys/stage/stage_nscale cexstageadmin@<old_service_host>:/home/cexstageadmin/container-run.sh ./

scp -r -i ~/keys/stage/stage_nscale ./cert/ cexstageadmin@<new_service_host>:/home/cexstageadmin/
scp -i ~/keys/stage/stage_nscale ./server.env cexstageadmin@<new_service_host>:/home/cexstageadmin/
scp -i ~/keys/stage/stage_nscale ./container-run.sh cexstageadmin@<new_service_host>:/home/cexstageadmin/

cd ..
rm -rf temp_dir
```

#### AZURE UAT
```bash
mkdir temp_dir
cd temp_dir

scp -r -i /home/cexadministrator/keys/uat-nscale-key cexadministrator@<old_ip>:/home/cexadministrator/cert/ ./
scp -i /home/cexadministrator/keys/uat-nscale-key cexadministrator@<old_ip>:/home/cexadministrator/server.env ./
scp -i /home/cexadministrator/keys/uat-nscale-key cexadministrator@<old_ip>:/home/cexadministrator/container-run.sh ./

scp -r -i /home/cexadministrator/keys/uat-nscale-key ./cert/ cexadministrator@<new_ip>:/home/cexadministrator/
scp -i /home/cexadministrator/keys/uat-nscale-key ./server.env cexadministrator@<new_ip>:/home/cexadministrator/
scp -i /home/cexadministrator/keys/uat-nscale-key ./container-run.sh cexadministrator@<new_ip>:/home/cexadministrator/

cd ..
rm -rf temp_dir
```

### Common Make Commands

```bash
make create-sample-users
make sync-data-dictionary
make populate-translations
make populate-lists
make es-reindex-data
make reset-user-roles
make sync-translations
make sync-data-dictionary
```

```bash
./container-run.sh make setup
./container-run.sh make create-sample-users
./container-run.sh make sync-data-dictionary
./container-run.sh make populate-translations
./container-run.sh make populate-lists
./container-run.sh make es-reindex-data
./container-run.sh make reset-user-roles

./container-run.sh make sync-data-dictionary
./container-run.sh make sync-translations
./container-run.sh make es-reindex-data
```

#### Run make command from platform
```bash
make -C node_modules/isight <command>
```
### Change column type
```SQL
alter table sys_case alter column department type character varying[] using department::character varying[];
```

### Clearing Docker Images & Restarting NScale
```bash
docker images | grep 'ago' | awk '{print $3}' | uniq | xargs docker rmi -f
docker ps -a | grep 'ago' | awk '{print $1}' | uniq | xargs docker rm -f
nscale stop
rm -fr ~/.nscale/data/registry
nscale start
nscale login
```

### Grep docker logs
```bash
docker logs <id> 2>&1 | grep <query>
```

### NScale Build
```bash
ps aux | grep make
ps aux | grep node
```

### 4.0 rabbitmq
```bash
docker run -d -p 5672:5672 -p 15672:15672 rabbitmq:3.6-management-alpine
```

### Cron JOBS
Prod Cron Job
```bash
0 6 * * 1 /home/cexusprodadmin/container-run.sh node script/import-integration-parties/index.js >/dev/null
```

UAT Cron Job
```bash
10 12 * * * /home/cexstageadmin/container-run.sh node script/import-external-data/index.js && /home/cexstageadmin/container-run.sh make es-reindex-data >/dev/null
```

### Git
```bash
# Set remote url
git remote set-url origin <https_github_link>

# Add new remote
git remote add <remote_name> <ssh_github_link>

# Fetch from remote
git fetch <remote_name> <branch_name>

# Cherry pick
git cherry-pick --signoff <commit_to_cherry_pick>

#Push new branch to remote
git push --set-upstream origin <branch_name>

# Clean Git
git clean -df
git reset --hard HEAD
```

### TMUX
 
```bash
# New Session
tmux new -s <session_name>

# Get a list of running sessions
tmux list-sessions || tmux ls 

# Attach to a session
tmux attach -t <session_name> || tmux a -t <session_name>

# Kill Session
tmux kill-session -t <session_name>
```