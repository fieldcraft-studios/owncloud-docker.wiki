## 1. Docker installation

1. [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell) into the NAS box as [`admin`](https://en.wikipedia.org/wiki/Superuser).
2. In the [`home directory`](https://en.wikipedia.org/wiki/Home_directory) (`/share/CACHEDEV2_DATA/home/` on the Hard Disk Drive array), create 4 folders:
    1. `home/owncloud/volumes/files`
    2. `home/owncloud/volumes/mysql`
    3. `home/owncloud/volumes/backup`
    4. `home/owncloud/volumes/redis`
3. [`cd`](https://en.wikipedia.org/wiki/Cd_(command)) into `home/owncloud`
4. [`wget`](https://en.wikipedia.org/wiki/Wget) latest [Fieldcraft owncloud-docker zipfile](https://github.com/fieldcraft-studios/owncloud-docker/archive/master.zip)
5. `unzip` then delete file, rename unzipped folder `owncloud`
6. `cd` into `home/owncloud/owncloud`
7. Create `.env` file, with contents from `.env ownCloud` from qnap Slack channel
8. Run `docker-compose up -d` command

## 2. Admin browser setup

1. Open browser at http://localhost:4490
2. Fill in username and password with details from `ownCloud & ResourceSpace details` file in qnap Slack channel
