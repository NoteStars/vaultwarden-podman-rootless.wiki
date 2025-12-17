# Container Image to Use
There are many ways we could backup Vaultwarden. We're going to use [ttionya/vaultwarden-backup](https://github.com/ttionya/vaultwarden-backup)'s version. 

Make sure you have rclone configured inside the `vaultwarden` user and not as your privileged user. 

## Create the Backup Containers

- To retrieve the secret for `PG_PASSWORD`, run the following command:
   - `podman run --rm --secret postgres_password alpine cat /run/secrets/postgres_password`
   - Replace `PG_PASSWORD` in `vaultwarden-backup.container` with the value it returned
---
- `vaultwarden-backup.container`
  - ```systemd
    [Container]
    ContainerName=vaultwarden-backup 
    Environment=RCLONE_REMOTE_NAME=BitwardenBackup
    Environment=RCLONE_REMOTE_DIR=/BitwardenBackup/
    Environment=RCLONE_GLOBAL_FLAG=''
    Environment=CRON=CRON=5 * * * * bash /app/backup.sh
    Environment=ZIP_ENABLE=TRUE
    Environment=ZIP_TYPE=zip
    Environment=BACKUP_FILE_SUFFIX='%Y%m%d' 
    Environment=ZIP_PASSWORD=zip_password
    Environment=BACKUP_KEEP_DAYS='7'
    Environment=DB_TYPE=postgresql
    Environment=PG_HOST=vaultwarden
    Environment=PG_PORT=5432
    Environment=PG_DBNAME=vaultwarden
    Environment=PG_PASSWORD=super_secret_password
    Image=docker.io/ttionya/vaultwarden-backup
    Pod=vaultwarden.pod
    Volume=vaultwarden-app.volume:/bitwarden/data
    Volume=vaultwarden-rclone-data:/config
    Volume=/home/vaultwarden/.config/rclone:/config/rclone:ro # Mounts rclone
    DNS=1.1.1.1
    ```
- `vaultwarden-backup.volume`
  - ```
    [Volume]
    VolumeName=vaultwarden-rclone-data
    ```