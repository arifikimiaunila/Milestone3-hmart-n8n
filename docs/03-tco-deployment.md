# 03 · TCO 12 Bulan + Keputusan Deployment · H8Mart Quick-Commerce Ops

**Nama:** Arif Irawan

> Template dokumen Milestone (maksimal W3D3 23.59). Isi langsung berkas ini.
> Harga dan kurs ditulis dengan **tanggal dan sumber** (halaman harga resmi). Jangan menebak.

## 1. Opsi yang Dibandingkan

| Opsi | Bentuk | Biaya awal | Biaya bulanan | Biaya 12 bulan | Catatan kepatuhan / data |
| --- | --- | --- | --- | --- | --- |
| Cloud (n8n Cloud) |n8n Cloud Starter, di-host n8n, tanpa kelola server | Rp 0| Rp 384.000| Rp 4.608.000|Data workflow + eksekusi lewat server n8n di luar negeri. Credential disimpan di n8n Cloud. Paling mudah patuh soal uptime, paling lemah soal kontrol data dan lokasi data |
| Self-hosted (VPS + Docker Compose) | VPS + Docker Compose: n8n + Postgres + PostgREST + mock-api + Uptime Kuma, domain DuckDNS + Cloudflare Tunne| Rp 0|Rp 130.000 |Rp 1.560.000 | Data H8Mart (merchant, order, refund) tetap di VPS sendiri. Credential di n8n Credentials, bukan di node/code. Role DB dipisah mcp_reader / ops_writer / h8mart_admin. Paling sesuai untuk proyek ini|
| On-premise (server H8Mart) |Server fisik / mini-PC di lokasi H8Mart, Docker Compose sama seperti VPS | Rp 3.500.000| Rp 75.000| Rp 4.400.000|Data 100% di dalam jaringan H8Mart. Kontrol paling penuh, tapi tanggung jawab penuh: listrik, internet, backup, dan keamanan fisik di tangan H8Mart |

Rincian self-hosted: Rp 130.000/bulan
Rumus biaya tunai:
    Biaya bulanan tunai = VPS + n8n dari Awan + Storage + Backup + Domain
    
    = Rp 65.000 + Rp 65.000 + Rp 0 + Rp 0 + Rp 0
    
    = Rp 130.000/bulan
    
    Biaya 12 bulan tunai = 130.000 x 12 = Rp 1.560.000

> Rincian self-hosted: instance, storage, backup, domain, waktu admin (jam × tarif). Rumus ditulis di kolom Catatan atau di bawah tabel.

## 2. Keputusan & Justifikasi

Opsi yang dipilih dan alasannya (dua alasan teknis atau bisnis, dan satu syarat kepatuhan yang relevan untuk data order dan pelanggan):

**Alasan 1 — Teknis:**
Workflow WF1–WF5 sudah berjalan di n8n self-hosted. Dengan self-hosted, `compose.yaml` yang sama bisa dipindahkan dari laptop ke VPS tanpa membangun ulang workflow, dan semua service (n8n, postgres, postgrest, mock-api, nginx, prometheus) berada dalam satu network internal sehingga antar-service bisa saling panggil pakai nama service (`http://pushgateway:9091`, `postgres:5432`) tanpa terekspos ke internet.

**Alasan 2 — Bisnis:**
Biaya bulanan bersifat flat per VPS dan tidak naik mengikuti jumlah eksekusi / workflow aktif, berbeda dengan n8n Cloud yang biayanya naik per eksekusi. Untuk skala H8Mart (sinkron tiap 15 menit + WF3 AI Agent + WF4 approval), model flat ini lebih mudah diprediksi dan lebih murah dalam 12 bulan.

**Syarat Kepatuhan — Data Order dan Pelanggan:**
Data order dan pelanggan (nama, alamat, telepon, isi order) tidak boleh keluar dari VPS dan tidak boleh dikirim ke layanan pihak ketiga. Karena itu:
- PostgreSQL hanya dibuka di `127.0.0.1:5440`, tidak dibuka ke publik
- Akses DB dipisah least-privilege: `mcp_reader` hanya SELECT untuk WF2/WF3, `ops_writer` hanya tulis tabel yang dibutuhkan WF1/WF4/WF5
- Credential hanya disimpan di n8n Credentials / `.env`, tidak di node, Code, atau repo
- Metrik ke Prometheus/Pushgateway hanya berisi agregat (`merchants_total`, `rows_synced`, `new_stockouts`), tanpa data pribadi pelanggan

## 3. Rencana Deployment (final)

| Item | Nilai |
| --- | --- |
| Penyedia & spesifikasi instance |VPS (Awan.co.id) — 1 VPS untuk semua stack H8Mart. Akses via SSH + Cloudflare Tunnel untuk n8n lokal. IP VPS: 191.222.35.68. Domain: h8martarif.duckdns.org |
| `compose.yaml`: service yang dijalankan | n8n, postgres (h8mart-ops-postgres), nginx, traefik, mock-api, postgrest, adminer, uptime-kuma. task-runners wajib, sandbox opsional. Tidak ada traefik_default di setup laptop, hanya di VPS|
| Variabel penting di `.env` (tanpa nilai rahasia) |N8N_HOST, N8N_PORT, WEBHOOK_URL, POSTGRES_DB=h8mart, POSTGRES_USER, POSTGRES_PASSWORD, N8N_BASIC_AUTH_USER, N8N_BASIC_AUTH_PASSWORD, GENERIC_TIMEZONE=Asia/Jakarta, TZ=Asia/Jakarta, MCP_URL, TELEGRAM_BOT_TOKEN, H8MART_MOCK_KEY, H8MART_WEBHOOK_TOKEN. Nilai password / token hanya di .env di VPS, tidak di-commit. .env.example tanpa nilai nyata |
| Database n8n | 2 database di 1 Postgres h8mart: (1) Database internal n8n untuk workflows + executions, (2) Database bisnis h8mart dengan schema core.* (data operasional: core.orders, core.merchant_stock, core.data_info) dan ops.* (otomasi: ops.telegram_merchants, ops.dead_letter). Host Postgres di n8n pakai postgres:5432, bukan localhost|
| HTTPS (domain + reverse proxy + sertifikat) | Domain h8martarif.duckdns.org via DuckDNS. Reverse proxy Nginx di VPS: HTTP 8080, HTTPS 8443. Sertifikat Let's Encrypt via Certbot, exp 5 Mar 2027. N8N_HOST harus pakai https://h8martarif.duckdns.org:8443, bukan IP http://. Location /rest/push di Nginx harus ada header Upgrade + Connection dan anti-buffer, tanpa 301, biar tidak Connection lost kode 1008|
| Production URL yang dipanggil penilai |Console: https://h8martarif.duckdns.org:8443/api/console — Mock API: https://h8martarif.duckdns.org:8443/api/ — n8n: https://h8martarif.duckdns.org:8443/ — Webhook WF3 (Production): https://h8martarif.duckdns.org:8443/webhook/507ada67-6aff-41bf-bb14-b94bb78d4198/webhook (header X-H8Mart-Token) |
| Backup (apa, seberapa sering, uji restore) |Apa: (1) Export semua workflow n8n ke 1 file workflow.json, (2) Dump Postgres h8mart via pg_dump, (3) Salinan compose.yaml + .env.example (tanpa .env asli). Seberapa sering: setiap ada perubahan workflow / sebelum rebuild Docker, dan sebelum migrasi laptop -> VPS. Uji restore: docker compose down lalu docker compose up -d + import workflow.json + restore dump ke Postgres baru, lalu test 1 order masuk dan 1 pertanyaan merchant ke WF3 sampai dijawab |

## 4. Bukti Verifikasi

> Tempel path screenshot di `evidence/`: browser dengan HTTPS, `docker compose ps`, eksekusi Production berhasil.

| Bukti | File |
| --- | --- |
|https deploy |(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/deploy/n8n%20https.png) |
|docker ps|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/deploy/Deploy.png)|
|WF1-15 menit|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf1/WF1-15.png)|
|WF1-07.00|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf1/WF1-07.00.png)|
|WF1-Order|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf1/WF1-Order.png)|
|WF2|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf2/WF2-1.png)|
|WF3-Telegram|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf3/WF3-Telegram.png)|
|WF3-Telegram Merchant AI|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf3/WF3-AI%20Agent.png)|
|WF4|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf4/WF-4%20Workflow.png)|
|WF5|(https://github.com/arifikimiaunila/Milestone3-hmart-n8n/blob/main/evidence/wf5/WF5-Error%20Watcher.png)|

