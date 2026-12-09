# 01 · BRD Ringkas + Process Map As-Is / To-Be · H8Mart Quick-Commerce Ops

**Nama:**

> Template dokumen Milestone (maksimal W3D3 23.59). Isi langsung berkas ini (`docs/01-brd-process-map.md`), lalu hapus baris petunjuk yang diawali `>`.
> Strukturnya sama dengan Lab Sesi 13 (BRD ringkas + process map + tabel translasi). Bahan wawancara: bagian 1 *Skenario* di README milestone.

## 1. BRD Ringkas

> Kolom Sumber berisi potongan cerita bisnis atau data yang mendasari baris itu. Bila tidak ada sumbernya, tulis "asumsi" dan taruh di bagian 6.

| Item | Isi | Sumber |
| --- | --- | --- |
| Masalah bisnis (minimal 3, mencakup stok, SLA atau refund, dan reliability) |Stok merchant tidak sinkron, order batal karena stok_habis. Merchant tanya "produk apa yang habis / menipis?" tapi tidak ada daftar yang jelas. |WF1 Stock Sync, WF3 pertanyaan stok habis / menipis, Aturan Stok: HABIS qty 0, MENIPIS 1-5 |
|  |SSync WF1 berhenti di 1 merchant yang gagal, merchant lain ikut tertunda. Alert tidak sampai / nyasar karena lewat webhook intermediate. |Aturan Khusus Kompensasi WF3: status eskalasi, buat tiket CS, tanpa nominal |
|  |N8n Connection lost / SSL Not Secure, 403 Authorization saat Console panggil webhook, dan UI Console salah tampilkan status error padahal aman. |Troubleshooting Nginx SSL h8martarif.duckdns.org:8443, auth webhook token vs X-Api-Key, normalizeAssistantResponse |
| Tujuan & ukuran keberhasilan (angka) | Semua merchant non-gagal tetap tersinkron walau ada merchant gagal (dead-letter status=open). 2. Pertanyaan merchant dijawab WF3 dengan workflow_ok / ui_status benar, bukan error palsu. 3. Target angka GMV / cancel rate / SLA: belum ditetapkan di chat - perlu kamu isi targetnya, jangan pakai angka contoh.|WF1 dead-letter pattern, WF3 routing ke WF3, Console di https://h8martarif.duckdns.org:8443/api/console |
| Stakeholder & actor |Stakeholder: Tim Ops, Tim CS, Merchant (M001-M...), Mentor (arsitektur). Actor sistem: Merchant via Telegram, Console UI, n8n WF1/WF3/WF4/WF5, Postgres, MCP Server, Mock-API, Telegram Bot. |Telegram Tim Ops group -1005641311002, WF1/WF3/WF4, MCP di 217.217.46.138:8081, Mock-API |
| Volume & frekuensi |Frekuensi: Jadwal Sinkron 15 Menit (WF1). Katalog: core.products P001-P030. Volume order harian: belum ada angka valid dari core.data_info / core.orders di chat - perlu ambil dari tool KPI, jangan isi asumsi. |Jadwal Sinkron 15 Menit, core.products P001-P030, core.daily_report / core.orders |
| Aturan bisnis BR1 |BR1 - Dead-letter: Merchant yang gagal sync dicatat di dead_letter dengan status=open, merchant lain tetap lanjut sync. Continue using error output dipasang di node Ambil Stok Merchant API, bukan di Loop. | WF1 Loop per Merchant, dead_letter table|
| Aturan bisnis BR2 |BR2 - Routing WF3: Semua pertanyaan merchant di Console / Telegram dirutekan ke WF3 via Telegram Trigger. Keyword difilter di IF/Switch setelah Trigger, bukan di Trigger. Respond to Webhook sebagai node akhir, pakai Production path + Active. |Console hardcode routing ke WF3, Telegram Trigger WF3 |
| Aturan bisnis BR3 |BR3 - Idempotensi & Auth: Order yang sudah ada dibatalkan insert/update-nya dan return 200 OK. Auth Console ke n8n dicek: webhook token vs header X-Api-Key - salah satu yang menyebabkan 403 harus dibedakan. merchant_id diambil dari Code Python, bukan dari Webhook, dan unwrap nested key "0" dari Merge. |WF3 order intake, webhook 507ada67-6aff-41bf-bb14-b94bb78d4198, Console normalizeAssistantResponse |
| Dalam scope automasi |WF1 Stock Sync + dead-letter + alert Tim Ops, WF3 Merchant Assistant (KPI, Alasan Batal, Status Stok, Kompensasi eskalasi, Kata Pelanggan ditolak, Prediksi ditolak, Ubah Harga ditolak), WF4 Telegram / CS escalation tiket, Console UI lihat state + trigger event ke n8n, MCP baca KPI merchant + Alasan Batal Teratas, Jadwal Sinkron 15 Menit. |WF1, WF3, WF4, Console, MCP Alasan Batal Teratas |
| Di luar scope (saat ini) |Membaca / meringkas customer_note pelanggan. 2. Menghitung / menyebut nominal kompensasi / voucher / refund. 3. Memprediksi order besok naik / turun. 4. Mengubah harga / stok / produk lewat chat. 5. Menentukan tanggal cair kompensasi. Semua itu sudah kita sepakati ditolak / eskalasi, bukan dikerjakan AI. |Aturan Khusus WF3 yang sudah dibuat: Kata Pelanggan, Kompensasi, Prediksi, Ubah Harga |

## 2. Process Map As-Is (proses manual hari ini)

> Gambarkan proses yang berjalan **sekarang**: siapa menunggu siapa, di mana jeda terjadi. Ganti setiap `ISI`. Minimal empat process step, dua decision point berlabel, satu jalur exception.

```mermaid
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    START([START: Pertanyaan merchant masuk via Telegram / Console]) --> P1[P1: Validasi chat_id merchant<br/>chat_id = 90000000 + angka merchant_id]
    P1 --> P2[P2: AI Agent panggil Tool wajib<br/>Tool KPI Merchant / Tool Status Stok / Tool Alasan Batal]
    P2 --> D1{D1: Perlu eskalasi?}
    D1 -- Ya --> P3[P3: Buat tiket + kirim eskalasi<br/>ke Telegram Tim Ops]
    D1 -. Tidak .-> E1[E1: Jawab langsung ke merchant<br/>perlu_eskalasi: false, status: dijawab]
    P3 --> END([END: Tiket tercatat, merchant dapat balasan])
    E1 --> END
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class START,END orange
    class P1,P2,P3,D1,E1 navy
```

## 3. Process Map To-Be (rancangan automasi)

> Tandai titik yang diautomasi, titik yang tetap manusia (approval Finance, eskalasi CS), dan titik AI. Kode node di sini dipakai lagi di tabel translasi (bagian 4); kolom *Nama node / workflow* di tabel itu harus sama dengan nama node di export, tetapi kode tidak wajib muncul di nama node. Titik keputusan bisnis memakai kode yang sama dengan tabel keputusan di dokumen 02 (D1-D5).

```mermaid
---
---
config:
  look: classic
  flowchart:
    subGraphTitleMargin:
      top: 12
      bottom: 12
---
flowchart TD
    T1([T1: Usulan refund masuk<br/>dari WF3 / Console]) --> P1[P1: Catat usulan refund +<br/>Tentukan Kebijakan<br/>order, amount, alasan]
    P1 --> D1{D1: Perlu approval Finance?}
    D1 -- Ya --> H1[/H1: Persetujuan manusia<br/>Finance approve / reject<br/>via tombol Telegram/]
    D1 -- Tidak --> END([END: Ditolak / tidak dilanjutkan])
    H1 --> END([END: Approval tercatat,<br/>lanjut eksekusi Payment API])
    linkStyle default stroke-width:3px
    classDef navy fill:#1C4587,stroke:#1C4587,color:#FFFFFF
    classDef orange fill:#F06634,stroke:#F06634,color:#FFFFFF
    classDef opt fill:none,stroke:#F06634,stroke-width:3px,stroke-dasharray:6 4
    class T1,END orange
    class P1,D1,H1 navy
```

## 4. Tabel Translasi ke Automation Flow

| Kode | Langkah manual (as-is) | Elemen automation flow (n8n) | Nama node / workflow | Alasan (bukan sekadar mengulang nama node) |
| --- | --- | --- | --- | --- |
| S1|Ops cek stok tiap merchant satu per satu manual, kalau 1 merchant error, pengecekan berhenti |Loop per Merchant + Continue on Error |WF1 - Stock Sync / Node: Loop per Merchant + Ambil Stok Merchant API | Supaya 1 merchant gagal tidak menghentikan sync merchant lain, karena kegagalan itu lokal, bukan kegagalan sistem|
| S2|Ops catat manual merchant yang gagal sync di catatan / chat, sering hilang / lupa follow-up |Insert ke tabel dead-letter |WF1 / Node: Postgres - Simpan Dead Letter + Telegram - Alert Merchant Gagal | Supaya merchant gagal terisolasi, tercatat dengan status=open, dan bisa ditindaklanjuti tanpa mengulang sync dari awal|
| S3|Ops balas manual pertanyaan merchant di Telegram: "KPI kemarin berapa?", "Kenapa banyak batal?", "Stok apa yang habis?" |AI Agent + Tool routing + Respond to Webhook |WF3 - Merchant Assistant / Node: Telegram Trigger + AI Agent + Tool KPI / Alasan Batal / Status Stok + Respond to Webhook | Supaya jawaban konsisten dari tool, bukan dari hafalan, dan merchant dapat jawaban langsung tanpa menunggu Ops online|
|S4|Ops / CS hitung manual kompensasi / voucher / refund kalau merchant komplain order batal|Eskalasi + Buat Tiket, tanpa hitung nominal|WF3 -> WF4 / Node: IF Kompensasi + Buat Tiket CS|Supaya AI tidak mengarang nominal dan keputusan uang tetap di tangan CS yang punya wewenang, AI hanya meneruskan|
|S5|Merchant / Ops tanya status lewat chat, Ops buka database manual untuk cek state|Console UI + Trigger Event via Webhook|Console H8Mart / WF3 / Node: Webhook - Console Trigger + Console - Normalize Response|Supaya Ops bisa lihat state dan picu event tanpa buka database / n8n langsung, dan status UI tidak salah tampil error padahal aman|
|S6|Ops cek KPI harian + alasan batal teratas dengan query manual ke Postgres tiap hari|MCP Tool / Query terjadwal|MCP Server / Node: Tool KPI Merchant + Tool Alasan Batal Teratas|Supaya angka KPI dan alasan batal diambil dari core.data_info.hari_data_terakhir yang sama, bukan dari tanggal sistem yang bisa beda|
|S7|Ops kirim alert manual ke grup Telegram kalau ada error, kadang lewat webhook intermediate dan gagal chat not found|Direct Telegram Node|WF1 / WF4 / Node: Telegram - Kirim ke Tim Ops -1005641311002|Supaya alert sampai ke satu grup yang pasti, tanpa gagal karena webhook perantara / bad request|

## 5. Langkah yang Sengaja Tidak Diautomasi

| Langkah | Kenapa tetap manusia | Bentuknya di workflow |
| --- | --- | --- |
|Menentukan nominal kompensasi / voucher / refund| Nominal uang butuh wewenang, verifikasi bukti, dan akuntabilitas. Kalau AI yang tentukan, tidak ada yang bertanggung jawab kalau salah.|WF3 status eskalasi, buat tiket CS, jawaban baku: "Maaf, pertanyaan kamu perlu pengecekan CS. Tiket sudah dibuat, CS akan segera menghubungi kamu." Tanpa nominal, tanpa tanggal cair|
|Menentukan tanggal cair kompensasi|Tanggal cair diputuskan CS / keuangan berdasarkan proses internal, bukan dari data order kemarin.|WF3 tidak menjawab tanggal. Sama seperti di atas, eskalasi ke CS|
|Membaca / menafsirkan kata pelanggan di customer_note|Isi customer_note adalah keluhan / konteks pelanggan yang butuh empati dan penafsiran manusia. AI tidak punya tool-nya dan dilarang mengarang ringkasan.|WF3 tidak panggil tool, tidak eskalasi, status dijawab, jawaban baku: "Menjawab isi kata pelanggan di order batal bukan wewenang saya. Data untuk pertanyaan ini belum tersedia di tanggal ..."|
|Mengubah harga / stok / produk toko|Mengubah harga / data toko adalah aksi write yang berdampak ke penjualan. Salah ketik Rp50.000 bisa rugi. Harus diubah manual oleh pemilik toko / orang yang berwenang.|WF3 tidak panggil tool, tidak jawab "sudah diubah", status dijawab, jawaban baku: "Saya tidak bisa mengubah harga / data toko lewat chat ini. Perubahan belum dilakukan. Silakan ubah manual di sistem toko kamu."|
|Memprediksi order besok naik / turun|Prediksi butuh model / data tren yang tidak ada di WF3. Tebakan AI terlihat yakin padahal mengarang.|WF3 tidak panggil tool prediksi, tidak tebak tren, status dijawab, jawaban baku: "Saya tidak bisa memprediksi order besok naik atau turun. Yang bisa saya cek adalah performa kemarin..."|
|Menindaklanjuti merchant gagal sync di dead_letter|dead_letter hanya mencatat merchant gagal. Keputusan hubungi merchant, perbaiki API / stok, dan tutup tiket butuh manusia yang cek kondisi lapangan.|WF1 hanya insert dead_letter dengan status=open + kirim alert ke Telegram Tim Ops -1005641311002. Penutupan / follow-up dilakukan manual oleh Tim Ops|
|Mengubah arsitektur / wiring workflow|Perubahan Merge / Combine / struktur flow berdampak ke semua merchant. Harus sesuai arsitektur mentor, tidak boleh diubah AI / otomatis.|Tidak ada node AI yang mengubah wiring. Perubahan hanya manual di n8n, dan hanya pada Fields / setting node, bukan pada kabel Merge / Combine|

## 6. Asumsi & pertanyaan terbuka

| No. | Asumsi / Pertanyaan Terbuka | Kenapa ini penting | Perlu dijawab oleh | Status |
| --- | --- | --- | --- | --- |
|A1|Asumsi: Semua pertanyaan "kemarin" memakai core.data_info.hari_data_terakhir, bukan now()|Kalau tanggalnya beda, KPI / alasan batal / stok bisa salah hari|Sudah diputuskan di WF3|Sudah diputuskan|
|A2|Asumsi: merchant_id selalu diambil dari Code Python / KONTEKS, bukan dari Webhook|Kalau salah merchant_id, jawaban jadi milik merchant lain|Sudah diputuskan di WF3|Sudah diputuskan|
|A3|Asumsi: Batas stok menipis tetap 1-5, habis 0, aman >5|Kalau batas diubah sembarangan, daftar habis / menipis jadi tidak konsisten|Sudah diputuskan di WF3|Sudah diputuskan|
|Q1|Pertanyaan: Berapa target angka keberhasilan? Contoh: cancel rate maksimal berapa? GMV minimal berapa? SLA on-time minimal berapa?|Tanpa target angka, tidak bisa dinilai WF1 / WF3 berhasil atau tidak|Saya|Terbuka|
|Q2|Pertanyaan: Berapa volume order harian yang valid? Ambil dari core.orders / core.daily_report tanggal berapa?|Volume dipakai untuk menilai beban sync 15 menit dan beban WF3|Data dari Tool KPI|Terbuka|
|Q3|Pertanyaan: Siapa yang menutup dead_letter dengan status=open? Tim Ops atau CS? Berapa lama maksimal dibiarkan open?|Kalau tidak ada yang menutup, daftar merchant gagal menumpuk dan tidak ketahuan sudah ditindaklanjuti atau belum|Tim Ops|Terbuka|
|Q4|Pertanyaan: Siapa yang menentukan nominal kompensasi / voucher / refund? CS saja atau ada persetujuan lain?|AI sudah eskalasi, tapi belum jelas alur CS setelah tiket dibuat|Tim CS|Terbuka|
|Q5|Pertanyaan: Apakah semua permintaan ubah harga / stok harus eskalasi ke CS, atau cukup ditolak dan suruh ubah manual?|Saat ini aturannya ditolak saja, belum eskalasi. Kalau mau eskalasi, workflow-nya beda|Saya+Tim CS|Terbuka|
|Q6|Pertanyaan: Apakah customer_note boleh dibaca manusia (CS / Ops) secara manual, atau memang tidak boleh dibaca sama sekali?|Saat ini AI dilarang baca / ringkas. Tapi belum diputuskan apakah CS boleh baca manual untuk follow-up|Saya+Tim CS|Terbuka|
|Q7|Pertanyaan: Apakah prediksi order besok mau dibuatkan tool / model terpisah di masa depan, atau tetap tidak diautomasi selamanya?|Kalau mau dibuat, perlu data tren + model, bukan sekadar tambah aturan|Saya|Terbuka|
|Q8|Pertanyaan: Berapa lama retensi data dead_letter dan log n8n disimpan? Apakah ada jadwal hapus / arsip?|Kalau tidak ada retensi, tabel membesar dan sync melambat| VPS|Terbuka|
