### Deploying with new nscale
This document outlines the AWS configuration for the [nscale deployment guide](https://i-sight.atlassian.net/wiki/spaces/DKBV5/pages/23429130/V5+Deployment+Setup)

#### Walkthrough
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

```json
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
      }
  },
  "machines": {
    "defaults": {
      "nscale": {
        "minDiskSpaceGB" : "6.5"
      },
      "service": {
        "identityFile": "/home/cexnscaleadmin/keys/stage/stage_nscale" || 
                "/home/cexnscaleprodadmin/keys/prod/prod_nscale",
        "user": "cexstageadmin" || "cexusprodadmin",
        "homePath": "/home/cexstageadmin" || "/home/cexusprodadmin",
        "minDiskSpaceGB": "6.5"
      },
      "db": {
       "identityFile": "/home/cexnscaleadmin/keys/stage/stage_nscale" || 
                "/home/cexnscaleprodadmin/keys/prod/prod_nscale",
        "user": "cexstageadmin" || "cexusprodadmin",
        "homePath": "/home/cexstageadmin" || "/home/cexusprodadmin",
        "minDiskSpaceGB": "6.5",
        "ipDbAddress": "<database_host_name>"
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
        "ipAddress": "<db_host_ip>"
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
        "ipAddress": "<db_host_ip>"
      }
    }
  },
  "template": {
    "name": "amazon"
  }
}
```

###### `config.js`
- Set the values below
- Delete the `canary` field
```javascript
module.exports = {
        identityFile: '/home/cexnscaleadmin/keys/stage/stage_nscale' ||
             '/home/cexnscaleprodadmin/keys/prod/prod_nscale',
        user: 'cexstageadmin' || 'cexusprodadmin'
};
```

###### `Makefile`
- Set `ENV?=uat`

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
- SSH into Service host
- Set vairbles in `server.env`
- exit
- `make build`
- `make deploy`
- `make ssh`
- `./container-run.sh make setup`
- `./container-run.sh make create-sample-users`


##### SSH into Service & DB Box
- Service Host `make ssh`
- DB Host `make ssh MACHINE=db`