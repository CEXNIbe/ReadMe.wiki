# Summary
- Tar and send the images to the client
- On the clients machine, ensure the correct version of docker is installed (should match nscale version).
- Move images to right server and load

## What you need from the client
- Openssl certificate and Private key for webserver (nginx):
  - Private key
  - The Certificate should:
    - be created from a certificate and an intermediate certificate, pasted back to back
    - certificate comes first and then the intermediate certificate goes below it
- Install the right version of docker
- Certificates for Yellowfin
  - This certificate will need to be generated from a csr that we provide to the client
  - This csr is generated on the YF server during the yf configuration process
  - It can be done early if client needs advance warning/time to generate a certificate
- Url for the application
  - The client will also need to map the ip address for the nginx box to url, as well as the ip for the yellowfin box
- SMTP Configuration info
```bash
# The from the users see in their inbox
MAIL_FROM=info@<hostname>
# The mail gateway the app connects to, that then sends the email.
MAIL_HOST=<mail-host-ip>
# The email domain emails from the system come from. Should match the MAIL_FROM hostname
MAILSRV_DOMAIN=<mail-host-domain>
```

## What you need to send the client
- The docker images, as of platform version 4 there should be 6 images
  - `server`, `rabbitmq`, `nginx`, `quartz`, `redis`, `elasticsearch`
  - First save the images
    - `docker save -o <new_tar_archive>.tar <image_repository_name>`
  - Then gzip the tar archives
    - `tar -cvzf <new_zipped_file>.tar.gz <tar_file_to_zip>.tar`
- You also need to send some miscellaneous files over the client.
  - The miscellaneous folder with scripts and env files
  - You might also want to generate and include a dhparam file, incase the clients machine generates an incompatible version.
    - `openssl dhparam -dsaparam -out dhparam.pem 4096`
- If you need to provide ports to the client
  - Provide the ports that show up when you `docker ps`
  - This [document](https://i-sight.atlassian.net/wiki/spaces/DKBV5/pages/324075579/Architecture) & the diagrams are a useful resource
  - Also don't forget yellowfin ports; browser to Yellowfin vm and app server vm to yellowfin vm
## During the install
Follow the `Deployment Guide` document, here are some broad strokes. For each server:
- Set the variables in the appropriate `.env` file
- Unzipping the gzip files
  - `tar -zxvf <archive_name>.tar.gz`
- Load the images from the `.tar` files
  - `sh load-images.sh`
- Check the images were correctly loaded
  - `docker images`
  - If you lost the repository name, you can tag it image
  - `docker tag <Image-ID> <desired Name:Tag>`
- Start the containers using the appropriate start-container script.
  - `sh start-server-container.sh`
- Check that the containers came up
  - `docker ps`
- To ensure Yellowfin restarts when the server reboots, follow numbers 9-12 of this [guide](https://community.yellowfinbi.com/knowledge-base/article/properly-installing-yellowfin-on-linux).