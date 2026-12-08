# Skenario Pengujian Black Box Testing
## Sistem Pakar Monitoring Gangguan Jaringan - SIWA Network

**Tanggal Pengujian:** _______________  
**Tester:** _______________  
**Versi Sistem:** 1.0

---

## 1. Modul Login

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 1.1 | Login dengan kredensial valid | Username: `SiwaNetwork`<br>Password: `Admin123` | Redirect ke dashboard, session aktif | | ☐ Diterima ☐ Ditolak |
| 1.2 | Login dengan username salah | Username: `AdminSalah`<br>Password: `Admin123` | Error message: "Username atau password salah" | | ☐ Diterima ☐ Ditolak |
| 1.3 | Login dengan password salah | Username: `SiwaNetwork`<br>Password: `PasswordSalah` | Error message: "Username atau password salah" | | ☐ Diterima ☐ Ditolak |
| 1.4 | Login dengan field kosong | Username: (kosong)<br>Password: (kosong) | Error validation required fields | | ☐ Diterima ☐ Ditolak |
| 1.5 | Login dengan username kosong | Username: (kosong)<br>Password: `Admin123` | Error validation "Username harus diisi" | | ☐ Diterima ☐ Ditolak |
| 1.6 | Login dengan password kosong | Username: `SiwaNetwork`<br>Password: (kosong) | Error validation "Password harus diisi" | | ☐ Diterima ☐ Ditolak |
| 1.7 | SQL Injection attempt | Username: `' OR '1'='1`<br>Password: `' OR '1'='1` | Login ditolak, tidak ada SQL injection | | ☐ Diterima ☐ Ditolak |

---

## 2. Modul Dashboard

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 2.1 | Akses dashboard setelah login | - | Tampil metrics summary, device cards, monitoring toggle | | ☐ Diterima ☐ Ditolak |
| 2.2 | Toggle monitoring ON (tanpa device) | Klik toggle ON | Status berubah "Aktif", worker PID tercatat, warning "Belum ada device" | | ☐ Diterima ☐ Ditolak |
| 2.3 | Toggle monitoring ON (dengan device) | Klik toggle ON (minimal 1 device terdaftar) | Status "Aktif", worker running, metrics mulai update | | ☐ Diterima ☐ Ditolak |
| 2.4 | Toggle monitoring OFF | Klik toggle OFF saat aktif | Status "Nonaktif", worker berhenti, PID file dihapus | | ☐ Diterima ☐ Ditolak |
| 2.5 | Metrics display - device normal | Device dengan metrics dalam batas normal | Card status "NORMAL" (hijau), metrics hitam | | ☐ Diterima ☐ Ditolak |
| 2.6 | Metrics display - device gangguan | Device dengan metrics match rule | Card status "GANGGUAN" (merah), metrics merah, rule text tampil | | ☐ Diterima ☐ Ditolak |
| 2.7 | Metrics display - device idle | Device tanpa data/stale (>2 menit) | Card status "IDLE" (abu-abu), metrics abu-abu | | ☐ Diterima ☐ Ditolak |
| 2.8 | Search device by name | Input: `PT SIWA` | Tampil device matching customer name | | ☐ Diterima ☐ Ditolak |
| 2.9 | Search device by IP | Input: `192.168.1` | Tampil device matching IP prefix | | ☐ Diterima ☐ Ditolak |
| 2.10 | Search keyword tidak ditemukan | Input: `XYZ999` | Empty state: "Tidak ada device yang cocok" | | ☐ Diterima ☐ Ditolak |
| 2.11 | Logout saat monitoring aktif | Klik logout | Alert: "Monitoring masih aktif. Harap matikan monitoring terlebih dahulu" | | ☐ Diterima ☐ Ditolak |
| 2.12 | Logout saat monitoring nonaktif | Klik logout | Redirect ke halaman login, session destroyed | | ☐ Diterima ☐ Ditolak |

---

## 3. Modul Manajemen Target Device

### 3.1 Create Device Manual

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 3.1.1 | Tambah device dengan data valid | IP: `192.168.1.100`<br>Nama: `PT SIWA Network`<br>Device Model: (auto-fill)<br>Tanggal: `2026-01-15`<br>Maps URL: `https://maps.google.com/?q=-6.200000,106.816666` | Device tersimpan, customer_id auto-generate (CUST-202612-001), redirect ke list | | ☐ Diterima ☐ Ditolak |
| 3.1.2 | Tambah device IP invalid format | IP: `999.999.999.999`<br>Nama: `Test Invalid` | Error: "Format IP address tidak valid" | | ☐ Diterima ☐ Ditolak |
| 3.1.3 | Tambah device IP duplicate | IP: `192.168.1.100` (sudah ada)<br>Nama: `Test Duplicate` | Error: "IP address sudah terdaftar" | | ☐ Diterima ☐ Ditolak |
| 3.1.4 | Tambah device field required kosong | IP: (kosong)<br>Nama: (kosong) | Error validation: "Field wajib diisi" | | ☐ Diterima ☐ Ditolak |
| 3.1.5 | Tambah device maps URL invalid | IP: `192.168.1.101`<br>Nama: `Test Maps`<br>Maps URL: `bukan-url` | Error: "Format URL tidak valid" atau tersimpan dengan warning | | ☐ Diterima ☐ Ditolak |
| 3.1.6 | Tambah device tanggal future | IP: `192.168.1.102`<br>Nama: `Test Future`<br>Tanggal: `2027-12-31` (1 tahun ke depan) | Warning atau error: "Tanggal tidak boleh di masa depan" | | ☐ Diterima ☐ Ditolak |
| 3.1.7 | Ping device - IP tidak reachable | Klik "Connect" dengan IP offline | Status: "Device tidak dapat dijangkau" | | ☐ Diterima ☐ Ditolak |
| 3.1.8 | Ping device - IP reachable | Klik "Connect" dengan IP online (di Prometheus) | Status: "UP", device_model auto-fill | | ☐ Diterima ☐ Ditolak |

### 3.2 Create Device via Discovery (MikroTik)

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 3.2.1 | Connect Core Router valid | IP Core Router: `192.168.88.1`<br>Username: `admin`<br>Password: `mikrotik123` | Koneksi berhasil, tampil list client ARP/DHCP | | ☐ Diterima ☐ Ditolak |
| 3.2.2 | Connect Core Router invalid IP | IP Core Router: `10.10.10.99` (tidak exist) | Error: "Tidak dapat terhubung ke router" | | ☐ Diterima ☐ Ditolak |
| 3.2.3 | Connect Core Router invalid credentials | IP: `192.168.88.1`<br>Username: `wrong`<br>Password: `wrong` | Error: "Username atau password salah" | | ☐ Diterima ☐ Ditolak |
| 3.2.4 | Add client dari discovery | Pilih client dari list<br>Nama: `Client Warnet A`<br>Tanggal: `2026-02-01`<br>Maps: (optional) | Device tersimpan dengan source='discovery', core_router_ip tersimpan | | ☐ Diterima ☐ Ditolak |
| 3.2.5 | Add client duplicate IP | Pilih client dengan IP sudah terdaftar | Error: "IP address sudah terdaftar" | | ☐ Diterima ☐ Ditolak |

### 3.3 Update Device

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 3.3.1 | Update device dengan data valid | Ubah nama: `PT SIWA Network (Cabang Jakarta)`<br>Ubah maps URL | Data terupdate, redirect ke list dengan notifikasi sukses | | ☐ Diterima ☐ Ditolak |
| 3.3.2 | Update IP menjadi duplicate | Ubah IP ke IP yang sudah ada di device lain | Error: "IP address sudah digunakan" | | ☐ Diterima ☐ Ditolak |
| 3.3.3 | Update dengan IP invalid | Ubah IP: `invalid-ip-format` | Error: "Format IP address tidak valid" | | ☐ Diterima ☐ Ditolak |
| 3.3.4 | Update field required menjadi kosong | Hapus nama pelanggan (kosong) | Error: "Nama pelanggan wajib diisi" | | ☐ Diterima ☐ Ditolak |

### 3.4 Delete Device

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 3.4.1 | Delete device tidak dipakai rule | Klik delete pada device yang tidak ada rule terkait | Konfirmasi muncul, setelah confirm device terhapus | | ☐ Diterima ☐ Ditolak |
| 3.4.2 | Delete device yang dipakai rule (target specific) | Klik delete pada device yang jadi target rule | Error: "Device tidak dapat dihapus, masih digunakan oleh rule" (foreign key constraint) | | ☐ Diterima ☐ Ditolak |
| 3.4.3 | Delete device dengan issue logs | Klik delete pada device yang punya log gangguan | Device terhapus, issue logs CASCADE delete atau ditolak (tergantung constraint) | | ☐ Diterima ☐ Ditolak |

---

## 4. Modul Rule Forward Chaining

### 4.1 Create Rule

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 4.1.1 | Create rule valid - single condition | Nama: `Bandwidth Overload`<br>Target: `All Device`<br>Condition: Bandwidth > 100 Mbps | Rule tersimpan, code auto R01, status inactive default | | ☐ Diterima ☐ Ditolak |
| 4.1.2 | Create rule valid - multiple conditions (AND) | Nama: `High Latency + Packet Loss`<br>Target: `All Device`<br>Condition 1: Latency > 50 ms<br>Condition 2: Packet Loss > 5% | Rule tersimpan dengan 2 conditions, logika AND | | ☐ Diterima ☐ Ditolak |
| 4.1.3 | Create rule dengan target specific device | Nama: `Monitoring VIP Client`<br>Target: `Specific Device` (pilih IP)<br>Condition: Bandwidth > 80 Mbps | Rule tersimpan dengan target_device_id | | ☐ Diterima ☐ Ditolak |
| 4.1.4 | Create rule tanpa condition | Nama: `Rule Tanpa Kondisi`<br>Target: `All Device`<br>Condition: (kosong) | Error: "Minimal 1 kondisi harus ditambahkan" | | ☐ Diterima ☐ Ditolak |
| 4.1.5 | Create rule dengan nilai negatif | Nama: `Test Negative`<br>Condition: Bandwidth > -10 Mbps | Error: "Nilai harus positif" atau tersimpan (validasi frontend/backend) | | ☐ Diterima ☐ Ditolak |
| 4.1.6 | Create rule dengan operator invalid | Condition: Bandwidth `!=` 100 | Operator tidak tersedia di dropdown, tidak bisa submit | | ☐ Diterima ☐ Ditolak |
| 4.1.7 | Create rule target specific tanpa pilih device | Target: `Specific Device` (tidak pilih IP)<br>Condition: Latency > 30 ms | Error: "Pilih device target" | | ☐ Diterima ☐ Ditolak |
| 4.1.8 | Create rule dengan nama kosong | Nama: (kosong)<br>Target: `All Device`<br>Condition: valid | Error: "Nama rule wajib diisi" | | ☐ Diterima ☐ Ditolak |
| 4.1.9 | Auto-generate code dengan gap-fill | Hapus R02, lalu tambah rule baru | Code baru: R02 (isi gap), bukan R03 | | ☐ Diterima ☐ Ditolak |

### 4.2 Update Rule

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 4.2.1 | Update rule - ubah nama | Ubah nama: `Bandwidth Critical` | Nama terupdate, code tetap | | ☐ Diterima ☐ Ditolak |
| 4.2.2 | Update rule - ubah conditions | Ubah threshold: Bandwidth > 150 Mbps (dari 100) | Condition terupdate, rule re-evaluate saat monitoring aktif | | ☐ Diterima ☐ Ditolak |
| 4.2.3 | Update rule - tambah condition baru | Tambah condition 2: Latency > 40 ms | Rule punya 2 conditions dengan logika AND | | ☐ Diterima ☐ Ditolak |
| 4.2.4 | Update rule - ubah target All → Specific | Target: `All Device` → `Specific Device (192.168.1.100)` | target_device_id tersimpan, rule hanya evaluasi 1 device | | ☐ Diterima ☐ Ditolak |
| 4.2.5 | Update rule - hapus semua conditions | Hapus semua baris condition | Error: "Minimal 1 kondisi harus ada" | | ☐ Diterima ☐ Ditolak |

### 4.3 Delete Rule

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 4.3.1 | Delete rule inactive | Klik delete pada rule is_active=false | Konfirmasi, rule terhapus (cascade delete conditions) | | ☐ Diterima ☐ Ditolak |
| 4.3.2 | Delete rule active | Klik delete pada rule is_active=true | Konfirmasi, rule terhapus (tidak ada blocking) | | ☐ Diterima ☐ Ditolak |
| 4.3.3 | Delete rule dengan issue logs | Hapus rule yang punya log gangguan | Rule terhapus, issue logs CASCADE atau tetap (tergantung constraint) | | ☐ Diterima ☐ Ditolak |

### 4.4 Toggle Rule

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 4.4.1 | Activate rule | Klik toggle OFF → ON | is_active=true, rule mulai di-evaluate saat monitoring cycle | | ☐ Diterima ☐ Ditolak |
| 4.4.2 | Deactivate rule | Klik toggle ON → OFF | is_active=false, rule tidak di-evaluate, issue logs existing tetap | | ☐ Diterima ☐ Ditolak |
| 4.4.3 | Toggle multiple rules | Activate 3 rules sekaligus | Semua rules aktif, evaluasi berjalan untuk semua | | ☐ Diterima ☐ Ditolak |

---

## 5. Modul Log Gangguan

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 5.1 | View all logs | Akses menu Log Gangguan | Tampil semua issue logs (tanpa filter tanggal), sorted detected_at DESC | | ☐ Diterima ☐ Ditolak |
| 5.2 | Search by customer name | Input: `PT SIWA` | Tampil logs matching customer_name LIKE %PT SIWA% | | ☐ Diterima ☐ Ditolak |
| 5.3 | Search by IP address | Input: `192.168.1.100` | Tampil logs matching ip_address LIKE %192.168.1.100% | | ☐ Diterima ☐ Ditolak |
| 5.4 | Search by rule code | Input: `R01` | Tampil logs matching rule.code LIKE %R01% | | ☐ Diterima ☐ Ditolak |
| 5.5 | Search by rule name | Input: `Bandwidth` | Tampil logs matching rule.name LIKE %Bandwidth% | | ☐ Diterima ☐ Ditolak |
| 5.6 | Search keyword tidak ditemukan | Input: `XYZ999` | Empty state: "Tidak ada log gangguan terdeteksi. Pencarian: XYZ999" | | ☐ Diterima ☐ Ditolak |
| 5.7 | Auto-refresh setiap 60 detik | Wait 60 detik | Data refresh otomatis via AJAX, timestamp "Terakhir update" berubah | | ☐ Diterima ☐ Ditolak |
| 5.8 | Manual refresh | Klik button "Refresh Manual" | Data refresh immediately, loading indicator muncul | | ☐ Diterima ☐ Ditolak |
| 5.9 | View metrics - only matched displayed | Log dengan bandwidth match rule | Hanya metric bandwidth tampil (merah), latency/packet_loss tidak tampil | | ☐ Diterima ☐ Ditolak |
| 5.10 | View maps URL | Klik "Buka Maps" pada log dengan maps_url | Open new tab ke Google Maps | | ☐ Diterima ☐ Ditolak |
| 5.11 | Scrollable table | Scroll table dengan 50+ logs | Sticky header, smooth scroll, custom scrollbar | | ☐ Diterima ☐ Ditolak |

---

## 6. Modul Manajemen Alert

### 6.1 Settings Alert

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 6.1.1 | Setup Telegram valid | Bot Token: `1234567890:ABCDEFGHIJKLMNOP`<br>Chat ID: `-1001234567890`<br>Retry: `3`<br>Delay: `5` | Settings tersimpan, status inactive default | | ☐ Diterima ☐ Ditolak |
| 6.1.2 | Setup dengan bot token invalid format | Bot Token: `invalid-token`<br>Chat ID: `-100123` | Error: "Format bot token tidak valid" atau tersimpan (validasi di test connection) | | ☐ Diterima ☐ Ditolak |
| 6.1.3 | Setup dengan chat ID invalid | Bot Token: (valid)<br>Chat ID: `bukan-angka` | Error: "Chat ID harus berupa angka" | | ☐ Diterima ☐ Ditolak |
| 6.1.4 | Setup field kosong | Bot Token: (kosong)<br>Chat ID: (kosong) | Error: "Field wajib diisi" | | ☐ Diterima ☐ Ditolak |
| 6.1.5 | Setup retry attempts = 0 | Retry: `0` | Error: "Retry minimal 1" atau tersimpan default 1 | | ☐ Diterima ☐ Ditolak |
| 6.1.6 | Setup retry delay negatif | Delay: `-5` | Error: "Delay harus positif" | | ☐ Diterima ☐ Ditolak |

### 6.2 Test Connection

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 6.2.1 | Test connection valid token | Klik "Test Connection" dengan bot token valid | Success: "Koneksi berhasil! Bot ditemukan: @SiwaBot" | | ☐ Diterima ☐ Ditolak |
| 6.2.2 | Test connection invalid token | Klik "Test Connection" dengan token invalid | Error: "Koneksi gagal: Unauthorized" | | ☐ Diterima ☐ Ditolak |
| 6.2.3 | Test connection tanpa internet | Test saat tidak ada koneksi | Error: "Exception: Connection timeout" | | ☐ Diterima ☐ Ditolak |

### 6.3 Test Alert

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 6.3.1 | Send test alert valid config | Klik "Send Test Alert" dengan config lengkap | Success: "Test alert berhasil dikirim!" + pesan masuk Telegram | | ☐ Diterima ☐ Ditolak |
| 6.3.2 | Send test alert invalid chat ID | Config valid tapi chat_id salah | Error: "Gagal mengirim test alert: Chat not found" | | ☐ Diterima ☐ Ditolak |
| 6.3.3 | Send test alert bot token expired | Token expired | Error: "Gagal mengirim test alert: Unauthorized" | | ☐ Diterima ☐ Ditolak |

### 6.4 Toggle Alert

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 6.4.1 | Activate alert | Klik toggle OFF → ON | is_active=true, alert mulai terkirim saat gangguan | | ☐ Diterima ☐ Ditolak |
| 6.4.2 | Deactivate alert | Klik toggle ON → OFF | is_active=false, alert tidak terkirim, report tetap tercatat | | ☐ Diterima ☐ Ditolak |
| 6.4.3 | Toggle tanpa setting config | Toggle ON saat bot token kosong | Error: "Lengkapi konfigurasi terlebih dahulu" | | ☐ Diterima ☐ Ditolak |

---

## 7. Modul Report Gangguan

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 7.1 | View report index | Akses menu Report Gangguan | Tampil list alert logs dengan stats hari ini | | ☐ Diterima ☐ Ditolak |
| 7.2 | Export PDF dengan data | Klik "Export PDF" (ada 10+ logs) | Download file PDF dengan format laporan, data lengkap | | ☐ Diterima ☐ Ditolak |
| 7.3 | Export PDF tanpa data | Klik "Export PDF" (tidak ada logs) | Download PDF empty state: "Tidak ada data laporan" | | ☐ Diterima ☐ Ditolak |
| 7.4 | Export Excel dengan data | Klik "Export Excel" (ada logs) | Download file .xlsx dengan sheet berisi logs | | ☐ Diterima ☐ Ditolak |
| 7.5 | Export Excel tanpa data | Klik "Export Excel" (tidak ada logs) | Download Excel empty atau message "Tidak ada data" | | ☐ Diterima ☐ Ditolak |
| 7.6 | Clear all logs dengan konfirmasi | Klik "Clear All" → Confirm dialog → Yes | Semua alert_logs terhapus, notifikasi sukses | | ☐ Diterima ☐ Ditolak |
| 7.7 | Clear all logs cancel | Klik "Clear All" → Confirm dialog → Cancel | Data tidak terhapus, tetap di halaman | | ☐ Diterima ☐ Ditolak |
| 7.8 | View stats today | Check stats card | Tampil total gangguan hari ini, group by status (sent/failed/-) | | ☐ Diterima ☐ Ditolak |
| 7.9 | Resend failed alert | Klik "Resend" pada alert status=failed | Alert status → pending, retry kirim ke Telegram | | ☐ Diterima ☐ Ditolak |

---

## 8. Modul Kelola Admin

| No | Skenario | Input | Output yang Diharapkan | Pengamatan | Kesimpulan |
|----|----------|-------|------------------------|------------|------------|
| 8.1 | View profile | Akses menu Kelola Admin | Tampil form dengan data admin current (name, email, password fields) | | ☐ Diterima ☐ Ditolak |
| 8.2 | Update name valid | Ubah name: `Admin Siwa Network` | Name terupdate, notifikasi sukses | | ☐ Diterima ☐ Ditolak |
| 8.3 | Update email valid | Ubah email: `admin@siwanetwork.com` | Email terupdate, notifikasi sukses | | ☐ Diterima ☐ Ditolak |
| 8.4 | Update email format invalid | Email: `bukan-email` | Error: "Format email tidak valid" | | ☐ Diterima ☐ Ditolak |
| 8.5 | Update password valid | Old Password: (current)<br>New Password: `NewPass123`<br>Confirm: `NewPass123` | Password terupdate, bisa login dengan password baru | | ☐ Diterima ☐ Ditolak |
| 8.6 | Update password - old password salah | Old Password: `PasswordSalah`<br>New Password: `NewPass123` | Error: "Password lama tidak sesuai" | | ☐ Diterima ☐ Ditolak |
| 8.7 | Update password - confirm tidak match | New Password: `NewPass123`<br>Confirm: `NewPass456` | Error: "Konfirmasi password tidak cocok" | | ☐ Diterima ☐ Ditolak |
| 8.8 | Update password - too short | New Password: `12345` (kurang dari 8 karakter) | Error: "Password minimal 8 karakter" | | ☐ Diterima ☐ Ditolak |
| 8.9 | Update field required kosong | Name: (kosong)<br>Email: (kosong) | Error: "Field name dan email wajib diisi" | | ☐ Diterima ☐ Ditolak |

---

## Catatan Tambahan

### Legend Kesimpulan:
- ☐ Diterima: Hasil sesuai ekspektasi, sistem berfungsi dengan benar
- ☐ Ditolak: Hasil tidak sesuai ekspektasi, ditemukan bug/error

### Instruksi Pengujian:
1. Lakukan pengujian secara berurutan per modul
2. Catat hasil pengamatan secara detail di kolom "Pengamatan"
3. Centang checkbox di kolom "Kesimpulan" sesuai hasil pengujian
4. Screenshot error message atau hasil output jika diperlukan
5. Bug yang ditemukan dicatat di dokumen terpisah dengan severity level

### Environment Testing:
- **Browser:** _______________
- **OS:** _______________
- **Network:** _______________
- **Prometheus Status:** ☐ Running ☐ Stopped
- **Database:** ☐ Fresh ☐ Seeded

---

**Catatan Tester:**

_______________________________________________________

_______________________________________________________

_______________________________________________________

**Tanda Tangan Tester:** _______________

**Tanggal Selesai:** _______________
