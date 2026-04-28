# 📚 PANDUAN LENGKAP DEPLOYMENT VUE.JS 3 + VITE KE VPS LINUX DEBIAN

Panduan step-by-step untuk deploy SICOMP Solusi Digitalmu ke VPS dengan Nginx, SSL, dan monitoring.

---

## 📋 DAFTAR ISI
1. [Persiapan Awal VPS](#1-persiapan-awal-vps)
2. [Install Node.js](#2-install-nodejs)
3. [Build Project Lokal](#3-build-project-di-lokal)
4. [Upload File ke VPS](#4-upload-file-ke-vps)
5. [Konfigurasi Nginx](#5-konfigurasi-nginx)
6. [Setting Permissions](#6-setting-permission-folder)
7. [Install SSL (Gratis)](#7-install-ssl-certificate-https---gratis)
8. [Update & Redeploy](#8-cara-updateredeploy)
9. [Troubleshooting](#9-troubleshooting-umum)
10. [Monitoring](#10-perintah-monitoring-berguna)

---

## 1. PERSIAPAN AWAL VPS

### Step 1.1: SSH ke VPS
```bash
# Ganti IP_VPS dengan IP address VPS Anda
ssh root@IP_VPS

# Jika menggunakan private key:
ssh -i /path/to/private_key root@IP_VPS
```

### Step 1.2: Update & Upgrade Sistem Debian
```bash
# Update package list
apt update

# Upgrade semua package yang tersedia
apt upgrade -y

# Upgrade lebih dalam (opsional, untuk Debian major version)
apt dist-upgrade -y
```

### Step 1.3: Install Package Utama
```bash
# Install curl, git, nginx, ufw, dan build tools
apt install -y \
  curl \
  git \
  nginx \
  ufw \
  build-essential \
  htop \
  vim

# Verifikasi instalasi
nginx -v
git --version
```

### Step 1.4: Konfigurasi Firewall UFW
```bash
# Enable UFW firewall
ufw enable

# Buka port SSH (22) - PENTING! Agar tidak terkunci
ufw allow 22/tcp

# Buka port HTTP (80)
ufw allow 80/tcp

# Buka port HTTPS (443)
ufw allow 443/tcp

# Lihat status firewall
ufw status

# Output yang diharapkan:
# Status: active
# 22/tcp                     ALLOW       Anywhere
# 80/tcp                     ALLOW       Anywhere
# 443/tcp                    ALLOW       Anywhere
```

---

## 2. INSTALL NODE.JS

### Step 2.1: Install Node.js dari NodeSource (Recommended)
```bash
# Setup NodeSource repository (Node.js LTS v20)
curl -fsSL https://deb.nodesource.com/setup_20.x | bash -

# Install Node.js (npm akan ter-install otomatis)
apt install -y nodejs

# Verifikasi instalasi
node --version      # v20.x.x
npm --version       # 10.x.x atau lebih tinggi
```

### Step 2.2: Update NPM ke versi terbaru (Optional)
```bash
npm install -g npm@latest

# Verifikasi
npm --version
```

### Step 2.3: Install Global Packages Berguna (Optional)
```bash
# PM2 untuk process management (jika ingin background service)
npm install -g pm2

# Verifikasi
pm2 --version
```

---

## 3. BUILD PROJECT DI LOKAL

### Step 3.1: Buka Terminal di Project Folder Lokal
```bash
# Asumsikan Anda sudah di folder project
cd /path/to/your/vue-vite-project

# Contoh path di Windows:
# cd C:\Windows\System32\website
```

### Step 3.2: Install Dependencies (Jika belum)
```bash
npm install
```

### Step 3.3: Build untuk Production
```bash
# Jalankan build command
npm run build

# Hasil output:
# ✓ built in 2.34s
# 
# dist/
# ├── assets/
# │   ├── main.abc123def.js (bundled JavaScript)
# │   ├── main.xyz789abc.css (bundled CSS)
# │   └── [image files & other assets]
# └── index.html

# Folder dist/ adalah yang akan diupload ke server
```

### Step 3.4: Test Build Lokal (Optional)
```bash
# Preview build secara lokal
npm run preview

# Akses http://localhost:4173 di browser lokal
# Tekan Ctrl+C untuk stop
```

---

## 4. UPLOAD FILE KE VPS

### Persiapan di VPS: Buat Folder Destination
```bash
# SSH ke VPS terlebih dahulu
ssh root@IP_VPS

# Buat folder untuk project
mkdir -p /var/www/sicomp

# Verifikasi folder dibuat
ls -la /var/www/
```

---

### PILIHAN A: Upload via SCP (Simple Copy)

Jalankan di **terminal lokal** (Windows/Mac/Linux):

```bash
# Asumsikan folder project ada di ~/projects/sicomp
cd ~/projects/sicomp

# Upload folder dist ke VPS
scp -r ./dist/* root@IP_VPS:/var/www/sicomp/

# Jika menggunakan private key:
scp -r -i /path/to/private_key ./dist/* root@IP_VPS:/var/www/sicomp/

# Tunggu hingga selesai (tergantung ukuran project)
```

---

### PILIHAN B: Upload via Rsync (Lebih Cepat & Efisien)

Jalankan di **terminal lokal**:

```bash
# Rsync dengan opsi optimasi
rsync -avz --delete ./dist/ root@IP_VPS:/var/www/sicomp/

# Penjelasan opsi:
# -a = archive mode (preserve permissions)
# -v = verbose (tampilkan detail)
# -z = compress files during transfer
# --delete = hapus file di server jika tidak ada di lokal

# Jika menggunakan private key:
rsync -avz -e "ssh -i /path/to/private_key" ./dist/ root@IP_VPS:/var/www/sicomp/
```

---

### PILIHAN C: Upload via Git (Recommended untuk Project Besar)

#### Step 1: Push Project ke GitHub (di lokal)
```bash
# Inisialisasi git jika belum ada
git init

# Add files
git add .

# Commit
git commit -m "Initial commit: Vue.js pricing page"

# Tambah remote (ganti dengan URL repo Anda)
git remote add origin https://github.com/username/sicomp.git

# Push ke GitHub
git branch -M main
git push -u origin main
```

#### Step 2: Clone di VPS
```bash
# SSH ke VPS
ssh root@IP_VPS

# Navigasi ke folder
cd /var/www

# Clone repository
git clone https://github.com/username/sicomp.git sicomp

# Masuk folder project
cd /var/www/sicomp

# Install dependencies
npm install

# Build untuk production
npm run build

# Folder dist/ sudah siap!
```

---

## 5. KONFIGURASI NGINX

### Step 5.1: Buat File Konfigurasi Nginx Baru

Jalankan di **VPS**:

```bash
# Buat file konfigurasi
nano /etc/nginx/sites-available/sicomp
```

### Step 5.2: Copy-Paste Konfigurasi Lengkap

Paste konfigurasi berikut ke dalam editor nano:

```nginx
# ============================================
# NGINX CONFIGURATION FOR VUE.JS SPA
# SICOMP Solusi Digitalmu
# ============================================

# Redirect HTTP ke HTTPS (uncomment jika sudah ada SSL)
# server {
#     listen 80;
#     server_name IP_VPS_ANDA atau domain.com;
#     return 301 https://$server_name$request_uri;
# }

# Main server block untuk Vue.js SPA
server {
    # Listen pada port 80 (HTTP)
    # Ganti dengan 443 ssl jika sudah ada SSL certificate
    listen 80;
    listen [::]:80;

    # Server name - ganti dengan IP VPS atau domain Anda
    server_name IP_VPS_ANDA;

    # Root directory menunjuk ke folder dist
    root /var/www/sicomp/dist;

    # File index
    index index.html index.htm;

    # ============================================
    # GZIP COMPRESSION (untuk performa)
    # ============================================
    gzip on;
    gzip_types text/plain text/css text/javascript 
               application/json application/javascript application/x-javascript 
               image/svg+xml;
    gzip_min_length 1000;

    # ============================================
    # CACHING STRATEGY
    # ============================================

    # Cache static assets (JS, CSS, images) selama 1 tahun
    location ~* \.(js|css|jpg|jpeg|png|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        add_header X-Content-Type-Options "nosniff";
    }

    # Jangan cache HTML (agar selalu dapat versi terbaru)
    location = /index.html {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # ============================================
    # VUE ROUTER HISTORY MODE FIX
    # PENTING: Semua request mengarah ke index.html
    # ============================================
    location / {
        try_files $uri $uri/ /index.html;
    }

    # ============================================
    # SECURITY HEADERS
    # ============================================
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # ============================================
    # DENY ACCESS KE FILE TERSEMBUNYI
    # ============================================
    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

    # ============================================
    # CUSTOM ERROR PAGES (Optional)
    # ============================================
    error_page 404 /index.html;
    error_page 500 502 503 504 /index.html;
}

# ============================================
# HTTPS / SSL CONFIGURATION (Uncomment jika sudah ada SSL)
# ============================================
# server {
#     listen 443 ssl http2;
#     listen [::]:443 ssl http2;
#
#     server_name domain.com;
#
#     # Path ke SSL certificate (Certbot akan generate otomatis)
#     ssl_certificate /etc/letsencrypt/live/domain.com/fullchain.pem;
#     ssl_certificate_key /etc/letsencrypt/live/domain.com/privkey.pem;
#
#     # SSL configuration
#     ssl_protocols TLSv1.2 TLSv1.3;
#     ssl_ciphers HIGH:!aNULL:!MD5;
#     ssl_prefer_server_ciphers on;
#
#     root /var/www/sicomp/dist;
#     index index.html index.htm;
#
#     # [Copy semua location blocks dari HTTP server di atas]
# }
```

### Step 5.3: Simpan & Keluar Nano

```bash
# Tekan Ctrl + X
# Pilih Y (Yes) untuk save
# Tekan Enter untuk confirm
```

### Step 5.4: Aktivkan Konfigurasi Nginx

```bash
# Buat symlink dari sites-available ke sites-enabled
ln -s /etc/nginx/sites-available/sicomp /etc/nginx/sites-enabled/

# Verifikasi symlink dibuat
ls -la /etc/nginx/sites-enabled/ | grep sicomp
```

### Step 5.5: Disable Default Site (Optional)

```bash
# Jika ada default site, disable
rm /etc/nginx/sites-enabled/default

# Atau disable tanpa menghapus
# sed -i 's/^/#/' /etc/nginx/sites-enabled/default
```

### Step 5.6: Test Konfigurasi Nginx

```bash
# Test syntax konfigurasi
nginx -t

# Output yang diharapkan:
# nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### Step 5.7: Restart Nginx

```bash
# Restart Nginx untuk apply konfigurasi
systemctl restart nginx

# Verifikasi Nginx berjalan
systemctl status nginx

# Output:
# ● nginx.service - A high performance web server and a reverse proxy server
#    Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
#    Active: active (running) since ...
```

---

## 6. SETTING PERMISSION FOLDER

### Step 6.1: Set Ownership dan Permissions

```bash
# Set folder owner ke www-data (Nginx user)
chown -R www-data:www-data /var/www/sicomp

# Set folder permissions (755 = rwxr-xr-x)
chmod -R 755 /var/www/sicomp

# Set file permissions (644 = rw-r--r--)
find /var/www/sicomp -type f -exec chmod 644 {} \;

# Set directory permissions (755 = rwxr-xr-x)
find /var/www/sicomp -type d -exec chmod 755 {} \;

# Verifikasi permissions
ls -la /var/www/sicomp/
```

### Step 6.2: Verifikasi Akses dari Browser

```
Buka browser dan akses:
http://IP_VPS_ANDA

Contoh: http://192.168.1.100
atau: http://your-vps-ip

Halaman SICOMP Solusi Digitalmu seharusnya muncul!
```

---

## 7. INSTALL SSL CERTIFICATE (HTTPS) - GRATIS

### Prasyarat:
- Domain sudah terdaftar dan pointing ke IP VPS
- Akses SSH sebagai root

### Step 7.1: Install Certbot

```bash
# Install Certbot dan Nginx plugin
apt install -y certbot python3-certbot-nginx
```

### Step 7.2: Generate SSL Certificate

```bash
# Ganti domain.com dengan domain Anda
certbot certonly --nginx -d domain.com -d www.domain.com

# Atau gunakan interactive mode:
certbot certonly --standalone

# Ikuti petunjuk, berikan email untuk notifications
```

### Step 7.3: Update Konfigurasi Nginx dengan SSL

Edit konfigurasi Nginx:

```bash
nano /etc/nginx/sites-available/sicomp
```

Uncomment bagian HTTPS/SSL dan update dengan data Anda:

```nginx
# Redirect HTTP ke HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name domain.com www.domain.com;
    return 301 https://$server_name$request_uri;
}

# HTTPS server block
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;

    server_name domain.com www.domain.com;

    # SSL certificates dari Certbot
    ssl_certificate /etc/letsencrypt/live/domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/domain.com/privkey.pem;

    # SSL configuration
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    root /var/www/sicomp/dist;
    index index.html index.htm;

    gzip on;
    gzip_types text/plain text/css text/javascript 
               application/json application/javascript application/x-javascript;

    location ~* \.(js|css|jpg|jpeg|png|gif|ico|svg|woff|woff2)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location = /index.html {
        expires -1;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
}
```

### Step 7.4: Test & Restart Nginx

```bash
# Test konfigurasi
nginx -t

# Restart Nginx
systemctl restart nginx
```

### Step 7.5: Setup Auto-Renewal

```bash
# Certbot auto-renewal sudah otomatis via systemd timer
# Verify:
systemctl status certbot.timer

# Manual test renewal (tanpa benar-benar renew):
certbot renew --dry-run

# Jika sukses, renewal otomatis setiap 30 hari sebelum expiry
```

---

## 8. CARA UPDATE/REDEPLOY

### Scenario: Ada update code, perlu redeploy

### Jika Menggunakan SCP/Rsync:

**Di lokal:**
```bash
# Build ulang
npm run build

# Upload ke server (pilih salah satu)

# Option 1: SCP
scp -r ./dist/* root@IP_VPS:/var/www/sicomp/

# Option 2: Rsync
rsync -avz --delete ./dist/ root@IP_VPS:/var/www/sicomp/
```

**Di VPS (Optional - hanya untuk verify):**
```bash
# Cek apakah file sudah ter-update
ls -la /var/www/sicomp/
```

### Jika Menggunakan Git:

**Di lokal:**
```bash
# Update code, commit & push ke GitHub
git add .
git commit -m "Update pricing page styling"
git push origin main
```

**Di VPS:**
```bash
# SSH ke VPS
ssh root@IP_VPS

# Masuk folder project
cd /var/www/sicomp

# Pull changes terbaru
git pull origin main

# Build ulang
npm run build

# Nginx tidak perlu di-restart (file statis)
```

### Verifikasi Update:

```bash
# Buka browser:
# - Clear browser cache (Ctrl+Shift+Delete)
# - Atau buka Incognito/Private mode
# - Akses https://domain.com atau http://IP_VPS
# - Lihat perubahan aplikasi
```

---

## 9. TROUBLESHOOTING UMUM

### Error 1: 403 Forbidden

**Penyebab:** Permission folder tidak benar

**Solusi:**
```bash
# Check permissions
ls -la /var/www/sicomp/

# Jika bukan www-data owner, set ulang:
chown -R www-data:www-data /var/www/sicomp
chmod -R 755 /var/www/sicomp

# Verifikasi
systemctl restart nginx
```

---

### Error 2: 404 Saat Refresh Halaman (Vue Router Issue)

**Penyebab:** `try_files` di Nginx tidak dikonfigurasi

**Solusi:**
```bash
# Pastikan konfigurasi Nginx punya:
location / {
    try_files $uri $uri/ /index.html;
}

# Verify konfigurasi:
nano /etc/nginx/sites-available/sicomp

# Test & restart:
nginx -t
systemctl restart nginx
```

---

### Error 3: Halaman Tidak Update Setelah Upload

**Penyebab:** Browser cache atau CDN cache

**Solusi:**
```bash
# Di browser:
1. Buka DevTools (F12)
2. Settings > Network > Disable cache
3. Buka Incognito/Private mode
4. Hard refresh (Ctrl+Shift+R di Chrome, Cmd+Shift+R di Mac)

# Di VPS - jika ada cache HTTP:
curl -H "Cache-Control: no-cache" http://IP_VPS/index.html
```

---

### Error 4: Nginx Gagal Start

**Penyebab:** Syntax error di konfigurasi

**Solusi:**
```bash
# Check error syntax
nginx -t

# Lihat error message lebih detail:
nginx -T

# Cek Nginx error log:
tail -100 /var/log/nginx/error.log

# Perbaiki konfigurasi:
nano /etc/nginx/sites-available/sicomp

# Test ulang dan restart:
nginx -t
systemctl restart nginx
```

---

### Error 5: Port 80/443 Tidak Bisa Diakses (Firewall)

**Penyebab:** UFW firewall menutup port

**Solusi:**
```bash
# Check status firewall
ufw status

# Buka port yang dibutuhkan
ufw allow 80/tcp
ufw allow 443/tcp

# Atau allow dari IP tertentu saja:
ufw allow from 192.168.1.100 to any port 80

# Reload firewall
ufw reload

# Verifikasi port terbuka:
netstat -tlnp | grep LISTEN
# atau
ss -tlnp | grep LISTEN
```

---

### Error 6: Memory Leak atau Server Lambat

**Penyebab:** RAM habis atau CPU 100%

**Solusi:**
```bash
# Check resource usage
free -h      # Memory usage
df -h        # Disk usage
top          # Real-time monitoring (Tekan Q untuk exit)

# Jika Nginx menggunakan banyak memory:
# Kurangi worker processes di /etc/nginx/nginx.conf
nano /etc/nginx/nginx.conf

# Ubah ini (sesuaikan dengan CPU cores):
worker_processes auto;  # atau jumlah CPU cores
worker_rlimit_nofile 65535;

# Test & restart:
nginx -t
systemctl restart nginx
```

---

## 10. PERINTAH MONITORING BERGUNA

### Status Nginx

```bash
# Check apakah Nginx running
systemctl status nginx

# Start Nginx
systemctl start nginx

# Stop Nginx
systemctl stop nginx

# Restart Nginx
systemctl restart nginx

# Reload Nginx (tanpa disconnect connection)
systemctl reload nginx

# Enable auto-start saat boot
systemctl enable nginx
```

---

### Error Log Real-Time

```bash
# Lihat last 100 lines error log
tail -100 /var/log/nginx/error.log

# Follow log real-time (live)
tail -f /var/log/nginx/error.log

# Tekan Ctrl+C untuk stop

# Search error tertentu
grep "502" /var/log/nginx/error.log
```

---

### Access Log

```bash
# Lihat last 50 requests
tail -50 /var/log/nginx/access.log

# Follow real-time
tail -f /var/log/nginx/access.log

# Count request per IP
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn
```

---

### Resource Monitoring

```bash
# Memory usage
free -h

# Disk usage
df -h

# Disk usage per folder (top 10)
du -sh /var/www/sicomp/*

# CPU & Memory real-time
top
# Atau gunakan:
htop  # (jika sudah install)

# Network connections
netstat -tlnp
# atau
ss -tlnp

# Check port yang sedang listening
lsof -i -P -n | grep LISTEN
```

---

### Project Info

```bash
# Check project size
du -sh /var/www/sicomp

# List files di dist
ls -lah /var/www/sicomp/dist/

# File count
find /var/www/sicomp -type f | wc -l

# Check dist size
du -sh /var/www/sicomp/dist
```

---

### Nginx Config Info

```bash
# Lihat konfigurasi aktif Nginx
nginx -T

# Lihat path config files
nginx -V

# Cek worker processes yang running
ps aux | grep nginx

# Total connections Nginx
netstat -an | grep ESTABLISHED | wc -l
```

---

### Performance Monitoring

```bash
# Test website speed (jika curl installed)
curl -w "Time: %{time_total}s\n" http://IP_VPS

# Check SSL certificate expiry
openssl s_client -connect domain.com:443 -servername domain.com 2>/dev/null | \
openssl x509 -noout -dates

# Benchmark dengan Apache Bench
ab -n 1000 -c 10 http://IP_VPS/
```

---

## 📝 CHECKLIST FINAL

Sebelum production, pastikan semua ini sudah done:

- [ ] UFW firewall sudah enable dengan port 22, 80, 443 terbuka
- [ ] Node.js v20+ sudah installed
- [ ] Project sudah di-build dengan `npm run build`
- [ ] Folder /var/www/sicomp sudah ada dengan file dist
- [ ] Nginx config di /etc/nginx/sites-available/sicomp sudah benar
- [ ] Symlink ke sites-enabled sudah dibuat
- [ ] `nginx -t` tidak ada error
- [ ] Nginx sudah restart dengan `systemctl restart nginx`
- [ ] Permissions sudah di-set: `chown -R www-data:www-data /var/www/sicomp`
- [ ] Website bisa diakses di http://IP_VPS
- [ ] Vue Router history mode berfungsi (coba refresh halaman sub-route)
- [ ] Static assets (JS, CSS, images) loading dengan cepat
- [ ] Browser console tidak ada error
- [ ] SSL certificate sudah installed (jika ada domain)
- [ ] Monitoring tools siap (tail logs, htop, dll)

---

## 🚀 QUICK START REFERENCE

### Deploy untuk Pertama Kali (Dari Awal):
```bash
# 1. Di LOCAL
npm run build

# 2. Upload ke VPS
rsync -avz ./dist/ root@IP_VPS:/var/www/sicomp/

# 3. Di VPS
ssh root@IP_VPS
chown -R www-data:www-data /var/www/sicomp
chmod -R 755 /var/www/sicomp
systemctl restart nginx

# 4. Test
curl http://IP_VPS  # atau buka browser
```

### Update Project (Sudah ada sebelumnya):
```bash
# 1. Di LOCAL
npm run build

# 2. Upload
rsync -avz ./dist/ root@IP_VPS:/var/www/sicomp/

# 3. Done! (Nginx sudah refresh otomatis)
```

### Troubleshoot Cepat:
```bash
# SSH ke VPS
ssh root@IP_VPS

# 1. Check Nginx
nginx -t

# 2. Check error log
tail -50 /var/log/nginx/error.log

# 3. Check permissions
ls -la /var/www/sicomp/

# 4. Restart Nginx
systemctl restart nginx

# 5. Check website
curl http://localhost
```

---

## 📞 SUPPORT & REFERENSI

- **Nginx Docs:** https://nginx.org/en/docs/
- **Vue Router:** https://router.vuejs.org/
- **Vite:** https://vitejs.dev/
- **Certbot:** https://certbot.eff.org/
- **Debian:** https://www.debian.org/

---

**Terakhir Updated:** April 28, 2026  
**Untuk:** SICOMP Solusi Digitalmu (Vue 3 + Vite)
