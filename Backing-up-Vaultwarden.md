# Container Image to Use
There are many ways we could backup Vaultwarden. We're going to use [ttionya/vaultwarden-backup](https://github.com/ttionya/vaultwarden-backup)'s version. 

Make sure you have rclone configured inside the `vaultwarden` user and not as your privileged user. 

---
<details>

<summary>Optional: Rclone Configuration - Change the Scope for Limited Visibility</summary>

* When configuring rclone:


* ```
  rclone config
  # Choose "n" for new remote
  # Select "drive" for Google Drive
  # When asked for scope, choose: 3 (drive.file)
  ```
* With drive.file scope, rclone will only see the backup folder it creates and files it writes. It won't show your other Drive   files. If you want to write to an existing folder you created manually, that won't work with drive.file scope. You'd need to let rclone create the folder, or use option 1 with full access.

</details>

---
### 1. Create the Backup Containers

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
    Environment=CRON=CRON="5 * * * *"
    Environment=ZIP_ENABLE=TRUE
    Environment=ZIP_TYPE=zip
    Environment=BACKUP_FILE_SUFFIX="%Y%m%d-%H%M%"
    Environment=ZIP_PASSWORD=zip_password
    Environment=BACKUP_KEEP_DAYS='7'
    Environment=DB_TYPE=postgresql
    Environment=PG_HOST=vaultwarden
    Environment=PG_PORT=5432
    Environment=PG_DBNAME=vaultwarden
    Environment=PG_PASSWORD=super_secret_password
    Environment=DATA_DIR=/data
    Image=docker.io/ttionya/vaultwarden-backup
    Pod=vaultwarden.pod
    Volume=vaultwarden-app.volume:/data
    Volume=vaultwarden-rclone-data:/config
    Volume=/home/vaultwarden/.config/rclone:/config/rclone # Mounts rclone
    DNS=1.1.1.1
    ```
- `vaultwarden-backup.volume`
  - ```
    [Volume]
    VolumeName=vaultwarden-rclone-data
    ```
---
### 2. Manually Run the Backup Script
* Execute the backup script by running: 
  * `podman exec vaultwarden-backup bash /app/backup.sh`
---

### 3. Restoring the PostgreSQL Dump

<details>

<summary>Once you have it downloaded on a Linux machine, run the following to extract a .zip:</summary>
    
* `unzip -p zip_password <file_name>/backup.service.zip`
* You should see a `.pem`, `.dump`, or more depending on your Vaultwarden instance
* Extract all remaining folders from the `.zip` if necessary

</details>

---

<details>

<summary>Create the new folders on the machine that's being migrated to</summary>

* Note: This assumes you have a **clean slate** on the new machine with the database being migrated over. 

  * ```
    mkdir -p ~/vaultwarden/{data,db,backup}
    cd ~/vaultwarden
    ```

* To ***restore*** and *overwrite* an existing instance, check out [ttionya/vaultwarden-backup/Restore](https://github.com/ttionya/vaultwarden-backup?tab=readme-ov-file#restore).
</details>

<details>
<summary>Copy the .pem, .rsa</summary>

* ```
  cp /path/to/backup/*.dump ~/vaultwarden/backup/
  cp /path/to/backup/*.pem ~/vaultwarden/data/
  ```

</details>
<details>
  <summary>Create a new Vaultwarden Instance</summary>

  <details>
    <summary>Docker Compose</summary>

```yaml
services:
  db:
    image: postgres:17
    container_name: vaultwarden-db
    environment:
      POSTGRES_DB: vaultwarden
      POSTGRES_USER: vaultwarden
      POSTGRES_PASSWORD: postgres_db_password
    volumes:
      - ./db:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  vaultwarden:
    image: vaultwarden/server:latest
    container_name: vaultwarden
    depends_on:
      - db
    environment:
      DATABASE_URL: "postgresql://vaultwarden:postgres_db_password@db:5432/vaultwarden"
    volumes:
      - ./data:/data
    ports:
      - "1111:80"
    restart: unless-stopped
```

<details>
<summary>Restore the Database</summary

```bash
docker exec -i vaultwarden-db pg_restore \
  --username=vaultwarden \
  --dbname=vaultwarden \
  --clean \
  --if-exists < /path-to/filename-backup.service.dump
```

</details>

</summary>