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