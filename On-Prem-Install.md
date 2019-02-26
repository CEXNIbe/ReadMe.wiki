# Summary
- Tar and send the images to the client
- On the clients machine, ensure the correct version of docker is installed (should match nscale version).
- Move images to right server and load

## What you need from the client
- Certificate for nginx, preferably a `.pem` file
- Install the right version of docker
- Certificates for Yellowfin

## Sending the images to the client
- Save the images to tar archives, as of **v4** there should be 6 images
  - `server`, `rabbitmq`, `nginx`, `quartz`, `redis`, `elasticsearch`
  - Docker save syntax
    - `docker save -o <new_tar_archive>.tar <image_to_save>`
- Zip the tar file
  - `tar -cvzf <new_zipped_file>.tar.gz <tar_file_to_zip>.tar`
- To extracted the tar file from the gz
  - `tar -zxvf <archive_name>.tar.gz`