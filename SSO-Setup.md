## SSO Setup

Following this [SSO Documentation](https://i-sight.atlassian.net/wiki/spaces/DTG/pages/108989269/SSO+Documentation)

## Create logs in containers before testing out SSO
* Docker exec into container
```bash
docker exec -it <container_id> bash
```
* Console log the `profile` object in `node_modules/isight/lib/api/saml-adfs-auth.js` & `node_modules/isight/lib/api/saml-auth.js`
* Exit containder & commit changes
```bash
docker commit <container_id> <new_container_image_name>
```
* run `.start-server-container`