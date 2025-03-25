# Images
### Convert JPG to WEBP
```
cwebp -q 80 {path_to_jpg}.jpg -o {path_to_webp}.webp
```

# Run Script 
## Inside Docker Network 
```
docker run -it --rm --network saas-generator-astro_saas-network -v $(pwd):/usr/src/app -w /usr/src/app node:latest node scripts/{file.ext}
``` 

# Empty Database 
## But Leave the tables
```
DO $$ 
DECLARE
    r RECORD;
BEGIN
    FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = 'public') LOOP
        EXECUTE 'TRUNCATE TABLE ' || quote_ident(r.tablename) || ' CASCADE';
    END LOOP;
END $$;
```

# Database Connection
## Remote PostgreSQL via SSH Tunnel

```bash
# Get Docker container's internal IP
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name

# Create SSH tunnel to Docker container's PostgreSQL
ssh -i ~/.ssh/key_file -L local_port:container_ip:5432 user@remote_server