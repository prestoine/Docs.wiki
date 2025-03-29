# SaaS Platform Helpful Commands

## Images

### Convert JPG to WEBP
```
cwebp -q 80 {path_to_jpg}.jpg -o {path_to_webp}.webp
```

## Run Script 

### Inside Docker Network 
```
docker run -it --rm --network saas-generator-astro_saas-network -v $(pwd):/usr/src/app -w /usr/src/app node:latest node scripts/{file.ext}
``` 

## Database Operations

### Empty Database But Leave the Tables
```sql
DO $$ 
DECLARE
    r RECORD;
BEGIN
    FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = 'public') LOOP
        EXECUTE 'TRUNCATE TABLE ' || quote_ident(r.tablename) || ' CASCADE';
    END LOOP;
END $$;
```

## Backup Management

### Copy Remote Backups to Local Machine
```bash
# On the remote server, create a tar archive of the backups
ssh root@45.79.143.119 "cd ~/saas_platform && tar -czf backups.tar.gz backups"

# Download the tar file to your local machine
scp root@45.79.143.119:~/saas_platform/backups.tar.gz /mnt/c/Users/prest/coding/projects/saas-platform/

# Extract the tar file locally
cd /mnt/c/Users/prest/coding/projects/saas-platform/
tar -xzf backups.tar.gz
```

### Copy Local Backups to Remote Server
```bash
# On your local machine, create a tar archive of the backups
tar -czf backups.tar.gz backups

# Upload the tar file to the remote server
scp backups.tar.gz root@45.79.143.119:~/saas_platform/

# SSH into the remote server and extract the tar file
ssh root@45.79.143.119 "cd ~/saas_platform && tar -xzf backups.tar.gz && rm backups.tar.gz"
```

## Database Connection

### Remote PostgreSQL via SSH Tunnel
```bash
# Get Docker container's internal IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name

# Create SSH tunnel to Docker container's PostgreSQL
ssh -i ~/.ssh/key_file -L local_port:container_ip:5432 user@remote_server
```

### Staging Environment
```bash
# Get PostgreSQL Docker container IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' saas_platform-postgres-db-1
# Returns 172.18.0.2

# Create SSH tunnel to container
ssh -i ~/.ssh/linode -L 5433:172.18.0.2:5432 root@45.79.143.119
```

### Production Environment
```bash
# Create SSH tunnel to container
ssh -i ~/.ssh/linode -L 5433:172.18.0.2:5432 root@69.164.210.128
```