# Images
### Convert JPG to WEBP
```
cwebp -q 80 {path_to_jpg}.jpg -o {path_to_webp}.webp
```

# Run Script 
## Inside Docker Network 
```
docker run -it --rm --network saas-generator-astro_saas-network -v $(pwd):/usr/src/app -w /usr/src/app node:latest node scripts/json_to_sql.js
``` 