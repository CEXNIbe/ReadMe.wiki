### Summary
- Tar the images
- Send images to clients (e.g. through sftp site)
- Check docker is currently installed (version has to match NScale docker version)
- Move images to right server and load

## Sending the containers to the client
- Save the images to tar archives, as of **v4** there should be 6 images
  - `server`, `rabbitmq`, `nginx`, `quartz`, `redis`, `elastic-search`
  - Docker save syntax `docker save -o <new_tar_archive>.tar <image_to_save>`
- Zip the tar file
  - `tar -cvzf <new_zipped_file>.tar.gz <tar_file_to_zip>.tar`