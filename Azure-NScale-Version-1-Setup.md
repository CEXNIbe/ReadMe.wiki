### Guide
This document walks through the Azure configuration for the [nscale deployment guide](https://i-sight.atlassian.net/wiki/spaces/DKBV5/pages/23429130/V5+Deployment+Setup)

### Walkthrough
- Clone nscale repo
```bash
cd ~/deploy
git clone git@github.com:i-Sight/nscale-config.git <project name>
```

##### Setup project configurations
```bash
cd <project name>
# this will bring up the files you need to edit in vim
make setup
```
###### `sys-config.json`
- Set the values below
- Delete the `canary` field

```javascript
{
  "system": {
      "name": "<project_name>",
      "namespace": "<project_name>",
      "id": "<generate_uuid>"
  },
  "containers": {
      "server": {
          "tag": "<set_tag>",
          "path": "git@github.com:i-Sight/config_<project_name>_v5.git"
      },
      "quartz": {
          "tag": "v1.1.2-vars-fix",
          "path": "git@github.com:i-Sight/quartz-http.git"
      },
  },
  "machines": {
    "defaults": {
      "nscale": {
        "minDiskSpaceGB" : "6.5"
      },
      "service": {
        "identityFile": "/home/cexadministrator/keys/uat-nscale-key"
             || "/home/cexadministrator/keys/prod-nscale-key",
        "user": "cexadministrator",
        "homePath": "/home/cexadministrator",
        "minDiskSpaceGB": "6.5"
      },
      "db": {
        "identityFile": "/home/cexadministrator/keys/uat-nscale-key"
             || "/home/cexadministrator/keys/prod-nscale-key",
        "user": "cexadministrator",
        "homePath": "/home/cexadministrator",
        "minDiskSpaceGB": "6.5",
        "esHeapSize": "512m",
        "ipDbAddress": "<database_hostname>"
      }
    },
    "uat": {
      "service": {
        "serverName": "<service_host_ip>",
        "certFile": "star_i-sightuat_com.pem",
        "keyFile": "i-sightuat_com.key",
        "ipAddress": "<service_host_ip>"
      },
      "db": {
        "ipAddress": "<data_host_ip>"
      }
    },
    "prod": {
      "service": {
        "serverName": "<service_host_ip>",
        "certFile": "star_i-sight_com.pem",
        "keyFile": "i-sight_com.key",
        "ipAddress": "<service_host_ip>"
      },
      "db": {
        "ipAddress": "<data_host_ip>"
      }
    }
  },
  "template": {
    "name": "azure"
  }
}
```

###### `config.js`
- Set the values below
- Delete the `canary` field
```javascript
module.exports = {
        identityFile: '/home/cexadministrator/keys/uat-nscale-key' || 
                     '/home/cexadministrator/keys/prod-nscale-key',
        user: 'cexadministrator'
};
```

###### `Makefile`
- Set `ENV?=uat` || `ENV?=prod`

##### Validate & Build
```bash
make validate
make link
# Check link
nscale system list
make compile
# Copy keys from another project
cp -R ~/deploy/<sample>/workspace/config_<sample>_v5/keys/ ./workspace/config_<project_name>_v5/keys/
```

###### Setup Service HOST
- Secure copy files over
```
mkdir temp_dir
cd temp_dir

scp -r -i ~/keys/uat-nscale-key cexadministrator@<source_ip>:/home/cexadministrator/cert ./
scp -i ~/keys/uat-nscale-key cexadministrator@<source_ip>:/home/cexadministrator/server.env ./
scp -i ~/keys/uat-nscale-key cexadministrator@<source_ip>:/home/cexadministrator/container-run.sh ./

scp -r -i ~/keys/uat-nscale-key ./cert cexadministrator@<destination_ip>:/home/cexadministrator/cert
scp -i ~/keys/uat-nscale-key ./server.env cexadministrator@<destination_ip>:/home/cexadministrator/server.env
scp -i ~/keys/uat-nscale-key ./container-run.sh cexadministrator@<destination_ip>:/home/cexadministrator/container-run.sh

cd ../
rm -rvf temp_dir
```

- SSH into Service host
- Set variables in `server.env`
- `exit` service host
- `make build`
- `make deploy`
- `make ssh`
- `./container-run.sh make setup`
- `./container-run.sh make create-sample-users`

### Production
If you're deploying to production
- Remove sample users.
```sql
update sys_user set deleted_date=now(), sys_active=false where nick='analyst' OR nick='system_administrator' OR nick='case_manager' OR nick='read_only';
```
- Reindex data
```bash
./container-run.sh make es-reindex-data
```


### Going into the Service & Data boxes
- Service Host: `make ssh`
- DB Host: `make ssh MACHINE=db`