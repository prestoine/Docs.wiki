# Images
### Convert JPG to WEBP
```
cwebp -q 80 {path_to_jpg}.jpg -o {path_to_webp}.webp
```
---
# Testing Terraform Ansible Servers
### Check if Nginx is installed and running:
```
sudo systemctl status nginx
```

### Check if Node.js is installed:
```
node --version
```

### Check if PM2 is installed:
```
pm2 --version
```

### Check if your Astro app is running (assuming it's managed by PM2):
```
pm2 list
```

### Check the contents of the web root directory:
```
ls -l /var/www/
```

### View the Nginx configuration:
```
cat /etc/nginx/sites-available/astro_app
```