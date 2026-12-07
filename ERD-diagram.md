# Entity Relationship Diagram (ERD)
## Sistem Monitoring Gangguan Jaringan - SIWA Network

```mermaid
erDiagram
    %% ============================================================
    %% CORE ENTITIES
    %% ============================================================
    
    admins {
        bigint id PK
        string username UK "Unique username login"
        string password "Bcrypt hashed"
        timestamp created_at
        timestamp updated_at
    }

    devices {
        bigint id PK
        string customer_id UK "ID pelanggan unik"
        string customer_name "Nama pelanggan"
        string ip_address UK "IP address device"
        string device_model "Model perangkat"
        date installation_date "Tanggal pemasangan"
        text maps_url "URL Google Maps lokasi"
        enum source "manual | discovery"
        string core_router_ip "IP Core Router (untuk discovery)"
        timestamp created_at
        timestamp updated_at
    }

    rules {
        bigint id PK
        string code UK "Kode rule: R01, R02, dst"
        string name "Nama rule"
        enum target_type "specific | all"
        bigint target_device_id FK "FK ke devices (nullable)"
        boolean is_active "Toggle ON/OFF rule"
        timestamp created_at
        timestamp updated_at
    }

    rule_conditions {
        bigint id PK
        bigint rule_id FK "FK ke rules"
        enum parameter "bandwidth | latency | packet_loss"
        enum operator "> | < | >= | <= | ="
        decimal value "Threshold value"
        timestamp created_at
        timestamp updated_at
    }

    %% ============================================================
    %% MONITORING & LOGGING
    %% ============================================================

    device_metrics {
        bigint id PK
        bigint device_id FK "FK ke devices (unique)"
        float bandwidth "Bandwidth Mbps"
        float latency "Latency ms"
        float packet_loss "Packet Loss %"
        timestamp updated_at "Always UPDATE, no created_at"
    }

    issue_logs {
        bigint id PK
        bigint device_id FK "FK ke devices"
        bigint rule_id FK "FK ke rules"
        decimal bandwidth_actual "Bandwidth saat detect"
        decimal latency_actual "Latency saat detect"
        decimal packet_loss_actual "Packet Loss saat detect"
        enum status "new | ongoing | resolved"
        text notes "Catatan tambahan"
        timestamp detected_at "Waktu deteksi gangguan"
        timestamp created_at
        timestamp updated_at
    }

    %% ============================================================
    %% ALERT SYSTEM
    %% ============================================================

    alert_settings {
        bigint id PK
        text bot_token "Telegram bot token (encrypted)"
        string chat_id "Telegram chat ID"
        boolean is_active "Toggle alert ON/OFF"
        integer deduplication_ttl "TTL deduplikasi (detik)"
        integer retry_attempts "Jumlah retry attempt"
        integer retry_delay "Delay antar retry (detik)"
        timestamp created_at
        timestamp updated_at
    }

    alert_logs {
        bigint id PK
        bigint issue_log_id FK "FK ke issue_logs (nullable)"
        bigint device_id FK "FK ke devices (nullable)"
        bigint rule_id FK "FK ke rules (nullable)"
        string device_ip "Snapshot IP device"
        string device_name "Snapshot nama pelanggan"
        string device_model "Snapshot model device"
        string customer_id "Snapshot customer ID"
        string rule_code "Snapshot kode rule"
        string rule_name "Snapshot nama rule"
        text maps_url "Snapshot Maps URL"
        decimal bandwidth_actual "Snapshot bandwidth"
        decimal latency_actual "Snapshot latency"
        decimal packet_loss_actual "Snapshot packet loss"
        json rule_conditions "Snapshot rule conditions"
        text message "Pesan lengkap ke Telegram"
        enum status "pending | sent | failed"
        text error_message "Error detail jika failed"
        integer retry_count "Jumlah retry yang dilakukan"
        string telegram_message_id "ID pesan Telegram"
        timestamp sent_at "Waktu berhasil terkirim"
        timestamp detected_at "Waktu gangguan terdeteksi"
        timestamp created_at
        timestamp updated_at
    }

    %% ============================================================
    %% RELATIONSHIPS
    %% ============================================================

    %% Rules to Devices (specific target)
    rules ||--o| devices : "target_device_id (nullable)"

    %% Rules to Rule Conditions (1 rule banyak conditions)
    rules ||--o{ rule_conditions : "has many conditions (AND logic)"

    %% Devices to Device Metrics (1:1, always UPDATE)
    devices ||--|| device_metrics : "has latest metrics"

    %% Devices to Issue Logs (1 device banyak issues)
    devices ||--o{ issue_logs : "has many issues"

    %% Rules to Issue Logs (1 rule banyak matched issues)
    rules ||--o{ issue_logs : "matches many issues"

    %% Issue Logs to Alert Logs (1:1 saat alert dibuat)
    issue_logs ||--o| alert_logs : "triggers alert"

    %% Devices to Alert Logs (untuk snapshot data)
    devices ||--o{ alert_logs : "snapshot in alerts"

    %% Rules to Alert Logs (untuk snapshot data)
    rules ||--o{ alert_logs : "snapshot in alerts"
```

---

## Penjelasan Struktur Database

### 1. **admins**
- Single user authentication
- Username: `SiwaNetwork` (default)
- Password bcrypt untuk security

### 2. **devices**
- Target monitoring (manual add / discovery)
- `source`: 
  - `manual`: SNMP langsung ke device
  - `discovery`: Bandwidth via Simple Queue Core Router
- `core_router_ip`: IP Core Router untuk query bandwidth discovery devices

### 3. **rules**
- Forward Chaining rules (dynamic IF-AND-THEN)
- `target_type`:
  - `specific`: Untuk 1 device tertentu
  - `all`: Untuk semua devices
- `is_active`: Toggle ON/OFF rule

### 4. **rule_conditions**
- Kondisi rule (bisa multiple per rule, relasi AND)
- Parameter: `bandwidth`, `latency`, `packet_loss`
- Operator: `>`, `<`, `>=`, `<=`, `=`
- Value: Threshold numerik

### 5. **device_metrics**
- **Storage layer** untuk monitoring dashboard
- 1 row per device (UNIQUE constraint)
- **Always UPDATE**, no historical data
- Populated oleh CRON setiap 1 menit

### 6. **issue_logs**
- Log gangguan yang match dengan rule
- Status: `new`, `ongoing`, `resolved`
- Menyimpan metrics actual saat gangguan terdeteksi

### 7. **alert_settings**
- Single-row config Telegram Bot
- `deduplication_ttl`: Prevent spam alert (default 10 menit)
- Retry mechanism configuration

### 8. **alert_logs**
- **Report Gangguan** (history alert)
- Snapshot data device/rule (tetap ada walau relasi dihapus)
- Status pengiriman Telegram: `pending`, `sent`, `failed`
- Significant change detection (threshold ±10)

---

## Relasi Penting

### Forward Chaining Flow:
```
devices (target) 
    ↓
rules (IF conditions) 
    ↓
rule_conditions (AND logic) 
    ↓
issue_logs (MATCH result) 
    ↓
alert_logs (Telegram alert + Report)
```

### Monitoring Display Flow:
```
devices 
    ↓
device_metrics (CRON populate) 
    ↓
Dashboard (auto-refresh 60s)
```

### Cascade Delete Behavior:
- `devices` deleted → cascade: `rules`, `issue_logs`, `device_metrics`
- `rules` deleted → cascade: `rule_conditions`, `issue_logs`
- `issue_logs`/`devices`/`rules` deleted → `alert_logs` tetap ada (nullOnDelete untuk historical data)

---

## Karakteristik Unik:

1. **device_metrics**: No `created_at`, hanya `updated_at` (always fresh data)
2. **alert_logs**: Snapshot architecture (data preserved walau FK dihapus)
3. **rule_conditions**: Multiple rows per rule = AND logic (IF cond1 AND cond2 AND ...)
4. **devices.source**: Dual query strategy (manual SNMP vs Simple Queue)

---

**Generated:** 2026-11-08  
**Status:** Production Schema  
**Laravel Version:** 12
