# Nginx Reverse-Proxy dengan SSL untuk aldep.online

## Struktur Direktori

```
d:\Code\nginx/
├── docker-compose.yml          # File konfigurasi Docker Compose
├── .gitignore                  # File untuk mengabaikan sertifikat di git
├── README.md                   # File ini
├── nginx/
│   ├── default.conf            # Konfigurasi nginx (port 80 → 443)
│   ├── html/
│   │   ├── index.html          # Halaman welcome nginx
│   │   └── .well-known/acme-challenge/  # Untuk validasi Let's Encrypt
├── letsencrypt/                # Folder sertifikat SSL Let's Encrypt (auto-generated)
│   └── live/aldep.online/
│       ├── fullchain.pem       # Sertifikat SSL lengkap
│       └── privkey.pem         # Private key
└── letsencrypt_lib/            # Folder data Let's Encrypt (auto-generated)
```

## Langkah-Langkah Menjalankan Sistem

### 1. Prerequisites (Prasyarat)

Sebelum mulai, pastikan:

- Docker dan Docker Compose sudah terinstall di Windows
- Domain `aldep.online` DNS A record sudah mengarah ke IP public server ini
- Port 80 dan 443 sudah bisa diakses dari internet (tidak di-block firewall)
- Berada di direktori `d:\Code\nginx`

### 2. Memulai Layanan

Untuk menjalankan nginx dan certbot:

```bash
cd d:\Code\nginx
docker-compose up -d
```

Perintah ini akan:

- Menjalankan container `reverse-proxy` (nginx)
- Menjalankan container `certbot-renew` (untuk auto-renewal sertifikat)
- Membuat Docker network `nginx-net`

### 3. Verifikasi Layanan Berjalan

Cek status container:

```bash
docker-compose ps
```

Anda akan melihat output seperti:

```
NAME              IMAGE                   STATUS
reverse-proxy     nginx:alpine            Up (healthy)
certbot-renew     certbot/certbot:latest  Up (healthy)
```

### 4. Cara Kerja HTTP → HTTPS Redirect

**Port 80 (HTTP):**

```
Client → Port 80 → HTTP Server
         ↓
    Validasi Let's Encrypt ACME Challenge
    ↓
    Redirect ke HTTPS (301 Moved Permanently)
         ↓
    Browser → Port 443
```

**Port 443 (HTTPS):**

```
Client → Port 443 → HTTPS Server (dengan SSL/TLS)
         ↓
    Sertifikat SSL dari Let's Encrypt
    ↓
    Reverse Proxy ke Web App (Port 3000)
    ↓
    Tampilkan halaman aplikasi dengan HTTPS
```

**Konfigurasi di `nginx/default.conf`:**

```nginx
# HTTP server - redirect ke HTTPS
server {
    listen 80;
    server_name aldep.online www.aldep.online;

    # Izinkan Let's Encrypt ACME challenge
    location /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    # Redirect semua request lain ke HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}

# HTTPS server - reverse proxy ke port 3000
server {
    listen 443 ssl http2;
    server_name aldep.online www.aldep.online;

    # Sertifikat SSL dari Let's Encrypt
    ssl_certificate /etc/letsencrypt/live/aldep.online/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/aldep.online/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Forward semua request ke web app di port 3000
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;

        # Header configuration untuk proxying yang tepat
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;

        # WebSocket support
        proxy_set_header Connection "upgrade";
        proxy_set_header Upgrade $http_upgrade;

        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

## Sertifikat SSL

### Status Sertifikat Saat Ini

- **Domain:** aldep.online, www.aldep.online
- **Penerbit:** Let's Encrypt
- **Tanggal Expire:** 2026-04-02
- **Path di Host:** `d:\Code\nginx\letsencrypt\live\aldep.online\`
- **Validasi:** Sudah valid dan aman untuk production

## Reverse Proxy ke Web App (Port 3000)

Nginx sekarang dikonfigurasi untuk forward semua HTTPS requests ke web aplikasi Anda yang berjalan di port 3000.

### Cara Kerja

1. User mengakses https://aldep.online
2. Nginx menerima request di port 443 (HTTPS)
3. Nginx men-decrypt dengan SSL/TLS
4. Nginx forward request ke http://localhost:3000
5. Aplikasi Anda memproses request dan mengirim response
6. Nginx encrypt response dengan SSL/TLS
7. Response dikirim ke user (tetap di HTTPS)

### Konfigurasi Proxy Headers

Headers yang dikirim ke aplikasi:

- `Host` — domain yang diakses client (`aldep.online`)
- `X-Real-IP` — IP address client sesungguhnya
- `X-Forwarded-For` — IP chain jika ada proxy sebelumnya
- `X-Forwarded-Proto` — protocol yang digunakan client (`https`)
- `X-Forwarded-Host` — host yang diakses client
- `Connection: upgrade` — untuk WebSocket support
- `Upgrade` — untuk WebSocket support

Pastikan aplikasi Anda di port 3000 menggunakan headers ini jika perlu mengetahui IP client asli atau protocol yang digunakan.

### Testing Web App

Setelah restart nginx, test aplikasi Anda:

```bash
# Test dari browser
https://aldep.online

# Test dengan curl
curl -I https://aldep.online
```

Jika mendapat response dari aplikasi (bukan 404 atau error), berarti reverse proxy bekerja.

### Auto-Renewal Sertifikat

Service `certbot-renew` otomatis menjalankan renewal setiap 12 jam.

**Cara kerja:**

1. Certbot check apakah sertifikat perlu di-renew (30 hari sebelum expire)
2. Jika perlu, request sertifikat baru menggunakan webroot method
3. Simpan sertifikat baru di `letsencrypt/live/aldep.online/`
4. Nginx otomatis membaca sertifikat baru saat di-reload

### Manual Renewal

Untuk segera renew sertifikat:

```bash
docker-compose exec certbot certbot renew --webroot -w /var/www/html
```

## Testing & Verifikasi

### Test dari Browser

1. Buka https://aldep.online di browser
2. Anda akan melihat halaman "Welcome to nginx"
3. Klik ikon lock di address bar untuk melihat detail sertifikat SSL

### Test dari Terminal

**Test HTTP redirect:**

```bash
curl -I http://aldep.online
```

Expected: `HTTP/1.1 301 Moved Permanently`

**Test HTTPS:**

```bash
curl -I https://aldep.online
```

Expected: `HTTP/1.1 200 OK`

## Menghentikan Sistem

```bash
docker-compose down
```

## Logs

```bash
docker-compose logs nginx -f
docker-compose logs certbot -f
```

## Cheat Sheet

```bash
docker-compose up -d       # Start
docker-compose stop        # Stop
docker-compose ps          # Status
docker-compose logs nginx -f   # Live logs
docker-compose restart nginx   # Restart nginx
```

## Backup Sertifikat

```bash
mkdir d:\Code\nginx\backups
xcopy d:\Code\nginx\letsencrypt d:\Code\nginx\backups\letsencrypt /E /I
```

## Catatan Penting

- Sertifikat Let's Encrypt gratis dan auto-renew
- Keep `letsencrypt/` folder aman
- Backup sertifikat jika ingin pindah server
- Port 80 dan 443 harus accessible dari internet
- DNS harus pointing ke IP server ini
- Auto-renewal berjalan background setiap 12 jam
