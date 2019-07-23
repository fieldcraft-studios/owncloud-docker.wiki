This is a custom ownCloud installation, which means you need to use the command line on the NAS box to administer the app.

## To stop ResourceSpace gracefully

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/home/owncloud/owncloud/`
3. `docker-compose stop`

## To start ResourceSpace

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/home/owncloud/owncloud/`
3. `docker-compose start`

Use `docker-compose --help` to list the commands available. You _shouldn’t_ need to do much administration, only in emergencies!