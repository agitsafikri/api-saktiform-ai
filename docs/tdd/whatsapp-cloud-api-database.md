# Database Design: WhatsApp Cloud API Module & Provider Switch

| Field | Value |
|---|---|
| Fitur | WhatsApp Cloud API Module + Workspace Provider Switch |
| DB | PostgreSQL (`ddl-auto=update` + skrip SQL manual untuk constraint/index/backfill) |
| PRD | [Backend](../prd/whatsapp-cloud-api-provider.md) · [Frontend](../prd/whatsapp-cloud-api-provider-frontend.md) |
| Plan | [Development plan](./whatsapp-cloud-api-development-plan.md) |
| Last updated | 2026-11-26 |

---

## 1. Prinsip Desain

1. **Modul Cloud terpisah (D1).** Nomor Cloud punya tabel sendiri. `whatsapp_business_api` (gowa) tidak diubah.
2. **Additive only.** Semua perubahan pada tabel existing berupa kolom baru yang *nullable* atau ber-*default*. Tidak ada rename/drop, jadi rollback aplikasi aman.
3. **Tenant isolation.** Setiap tabel baru yang terikat workspace memiliki `id_workspace` (BIGINT, sesuai `workspace.id`) atau terjangkau lewat FK ke workspace.
4. **Konvensi existing:**
   - PK UUID untuk data transaksional bervolume tinggi, BIGSERIAL untuk log/ledger.
   - Kolom `created_at`/`updated_at` (`TIMESTAMPTZ`), soft delete `deleted_at`.
   - Nama snake_case, prefix `id_` untuk FK.
5. **Secret terenkripsi.** Kolom `*_enc` berisi `base64(iv ‖ ciphertext ‖ tag)` hasil AES-256-GCM. Key dari env `WA_CLOUD_SECRET_KEY`, tidak pernah disimpan di DB.
6. **Enum disimpan sebagai `VARCHAR`** + `CHECK` constraint, mengikuti gaya `status` text yang ada (mudah diperluas tanpa migrasi tipe).

---

## 2. ERD

```
                         ┌─────────────────────────┐
                         │ whatsapp_business_api   │  (existing, gowa)
                         └───────────▲─────────────┘
                                     │ waba_id
┌──────────────────────────┐   ┌─────┴───────────────────┐   ┌──────────────────────────────┐
│ whatsapp_cloud_number    │◄──┤ workspace               ├──►│ workspace_whatsapp_setting   │ 1:1
│ (baru)                   │   │ + whatsapp_provider     │   │ (baru) delay, budget, alert  │
└───▲──────────▲───────────┘   │ + cloud_number_id       │   └──────────────────────────────┘
    │          │               └──┬───────────┬──────────┘
    │          │                  │           │
    │   ┌──────┴──────────────┐   │   ┌───────┴────────────────────┐
    │   │ whatsapp_meta_      │◄──┼───┤ whatsapp_template_binding  │ (purpose per workspace)
    │   │ template            │   │   └────────────────────────────┘
    │   └─────────────────────┘   │
    │                             │   ┌────────────────────────────┐
    │                             ├──►│ whatsapp_provider_audit    │
    │                             │   └────────────────────────────┘
    │   ┌─────────────────────┐   │   ┌────────────────────────────┐     ┌──────────┐
    └───┤ whatsapp_cloud_usage├───┘   │ order_followup_job         ├────►│ "order"  │
        │ (ledger)            │──────►│                            │     └──────────┘
        └─────────────────────┘ chat  └────────────────────────────┘
                 │
                 ▼
        ┌─────────────┐   ┌──────────────┐   ┌───────────┐
        │ chat (+kol) ├──►│ conversation ├──►│ contact   │
        └─────────────┘   │ (+kol)       │   │ (+kol)    │
                          └──────────────┘   └───────────┘

Standalone: whatsapp_cloud_rate (rate card), whatsapp_webhook_event (dedupe), app_config (seed key baru)
```

---

## 3. Tabel Baru

### 3.1 `whatsapp_cloud_number`
Nomor WhatsApp Cloud API beserta kredensial per nomor (D3).

| Kolom | Tipe | Null | Default | Keterangan |
|---|---|---|---|---|
| `id` | UUID | N | gen | PK |
| `label` | TEXT | Y | | nama tampilan internal |
| `nomor_whatsapp` | TEXT | N | | normalisasi `62…` dari `display_phone_number` |
| `display_name` | TEXT | Y | | `verified_name` Meta |
| `phone_number_id` | TEXT | N | | Phone Number ID Meta |
| `waba_id` | TEXT | N | | WABA ID Meta |
| `app_id` | TEXT | N | | Meta App ID |
| `app_secret_enc` | TEXT | N | | App Secret terenkripsi (validasi HMAC webhook) |
| `access_token_enc` | TEXT | N | | System user token terenkripsi |
| `access_token_last4` | VARCHAR(4) | Y | | untuk tampilan |
| `verify_token` | TEXT | N | | token verifikasi webhook (acak, tidak rahasia tinggi) |
| `webhook_key` | VARCHAR(64) | N | | segmen URL webhook, acak 32 hex |
| `webhook_verified_at` | TIMESTAMPTZ | Y | | diisi saat GET verify Meta sukses |
| `status` | VARCHAR(20) | N | `'DISCONNECTED'` | `CONNECTED` \| `DISCONNECTED` |
| `status_reason` | VARCHAR(40) | Y | | `TOKEN_INVALID` \| `PERMISSION` \| `RESTRICTED` \| `WEBHOOK_NOT_CONFIGURED` \| `META_NOT_CONNECTED` |
| `quality_rating` | VARCHAR(10) | Y | | `GREEN` \| `YELLOW` \| `RED` \| `UNKNOWN` |
| `messaging_limit_tier` | VARCHAR(20) | Y | | tier Meta |
| `last_health_check_at` | TIMESTAMPTZ | Y | | |
| `created_by` | BIGINT | Y | | FK `account.id` |
| `created_at` | TIMESTAMPTZ | N | now() | |
| `updated_at` | TIMESTAMPTZ | Y | | |
| `deleted_at` | TIMESTAMPTZ | Y | | soft delete |

Index & constraint:
- `uq_wcn_phone_number_id` UNIQUE (`phone_number_id`) WHERE `deleted_at IS NULL`
- `uq_wcn_nomor` UNIQUE (`nomor_whatsapp`) WHERE `deleted_at IS NULL`
- `uq_wcn_webhook_key` UNIQUE (`webhook_key`), lookup setiap webhook
- `ck_wcn_status` CHECK (`status IN ('CONNECTED','DISCONNECTED')`)

### 3.2 `workspace_whatsapp_setting` (1:1 dengan workspace)
Pengaturan follow-up dan budget per workspace. Dibuat *lazy* saat pertama diubah. Kalau baris tidak ada, nilai default yang berlaku.

| Kolom | Tipe | Null | Default | Keterangan |
|---|---|---|---|---|
| `id_workspace` | BIGINT | N | | PK, FK `workspace.id` |
| `followup_delay_seconds` | INT | Y | | null = ikut `app_config.order.followup.delay.seconds` |
| `budget_monthly_limit` | NUMERIC(14,2) | Y | | null = tanpa batas |
| `budget_currency` | VARCHAR(3) | N | `'IDR'` | harus sama dengan rate card |
| `budget_warning_pct` | SMALLINT | N | 80 | 1–99 |
| `budget_action` | VARCHAR(20) | N | `'BLOCK_PAID'` | `BLOCK_PAID` \| `ALERT_ONLY` |
| `budget_allow_overrun_until` | TIMESTAMPTZ | Y | | override sementara |
| `budget_last_alert_period` | CHAR(7) | Y | | `YYYY-MM` |
| `budget_last_alert_level` | VARCHAR(10) | Y | | `WARNING` \| `EXCEEDED` |
| `updated_by` | BIGINT | Y | | FK `account.id` |
| `updated_at` | TIMESTAMPTZ | Y | | |

Constraint:
- `ck_wws_delay` CHECK (`followup_delay_seconds IS NULL OR followup_delay_seconds BETWEEN 0 AND 86400`)
- `ck_wws_warn` CHECK (`budget_warning_pct BETWEEN 1 AND 99`)
- `ck_wws_action` CHECK (`budget_action IN ('BLOCK_PAID','ALERT_ONLY')`)

Baris ini juga menjadi **objek lock** untuk budget check (`SELECT … FOR UPDATE`). Kalau baris belum ada, dibuat lebih dulu dengan `INSERT … ON CONFLICT DO NOTHING`.

### 3.3 `whatsapp_meta_template`
Cache template Meta per nomor Cloud (sinkron dari `GET /{WABA}/message_templates`).

| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `id` | UUID | N | PK |
| `id_cloud_number` | UUID | N | FK `whatsapp_cloud_number.id` |
| `meta_template_id` | TEXT | N | ID template Meta |
| `name` | TEXT | N | |
| `language` | VARCHAR(15) | N | mis. `id`, `en_US` |
| `category` | VARCHAR(20) | Y | `MARKETING` \| `UTILITY` \| `AUTHENTICATION` |
| `status` | VARCHAR(20) | Y | `APPROVED`, `PENDING`, `REJECTED`, `PAUSED`, `DISABLED`, `DELETED`, … |
| `parameter_format` | VARCHAR(12) | Y | `POSITIONAL` \| `NAMED` |
| `components` | JSONB | Y | raw `components` |
| `header_param_count` | SMALLINT | N (0) | hasil parse |
| `body_param_count` | SMALLINT | N (0) | hasil parse |
| `button_param_count` | SMALLINT | N (0) | hasil parse (tombol URL dinamis) |
| `body_preview` | TEXT | Y | teks BODY untuk preview & render |
| `quality_score` | VARCHAR(10) | Y | |
| `rejected_reason` | TEXT | Y | |
| `synced_at` | TIMESTAMPTZ | N | |

Index:
- `uq_wmt_number_name_lang` UNIQUE (`id_cloud_number`, `name`, `language`)
- `idx_wmt_number_status` (`id_cloud_number`, `status`)

### 3.4 `whatsapp_template_binding`
Pemetaan tujuan bisnis ke template Meta per workspace.

| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `id` | BIGSERIAL | N | PK |
| `id_workspace` | BIGINT | N | FK `workspace.id` |
| `purpose` | VARCHAR(30) | N | `FOLLOWUP-COD` \| `FOLLOWUP-TRANSFER` \| `CONFIRMATION-COD` \| `CONFIRMATION-TRANSFER` |
| `id_meta_template` | UUID | N | FK `whatsapp_meta_template.id` |
| `param_mapping` | JSONB | N | `{"header":[],"body":["nama_customer","kode_order"],"buttons":[]}` |
| `created_by` / `updated_by` | BIGINT | Y | |
| `created_at` / `updated_at` | TIMESTAMPTZ | | |

Index & constraint:
- `uq_wtb_ws_purpose` UNIQUE (`id_workspace`, `purpose`)
- `ck_wtb_purpose` CHECK (purpose IN (…4 nilai…))

Catatan: kalau `workspace.cloud_number_id` diganti ke nomor lain, binding lama menunjuk template nomor lama. Service menandainya invalid (`switchBlockers`), dan binding harus diatur ulang. Binding tidak dihapus otomatis, supaya pengaturan tidak hilang kalau nomor dikembalikan.

### 3.5 `order_followup_job`
Jadwal dan status follow-up order (kedua provider).

| Kolom | Tipe | Null | Default | Keterangan |
|---|---|---|---|---|
| `id` | BIGSERIAL | N | | PK |
| `id_order` | UUID | N | | FK `"order".id` |
| `id_workspace` | BIGINT | N | | denormalisasi untuk query & lock |
| `purpose` | VARCHAR(30) | N | | `FOLLOWUP-COD` \| `FOLLOWUP-TRANSFER` |
| `delay_seconds` | INT | N | | delay efektif saat dibuat (audit) |
| `due_at` | TIMESTAMPTZ | N | | |
| `status` | VARCHAR(20) | N | `'PENDING'` | lihat state machine §5 |
| `reason` | VARCHAR(40) | Y | | `CONFIRMED_VIA_CHAT`, `ORDER_INACTIVE`, `TEMPLATE_NOT_SET`, `BUDGET_EXCEEDED`, `CHANNEL_DISCONNECTED`, `META_ERROR`, `REPLACED` |
| `provider_used` | VARCHAR(20) | Y | | provider saat eksekusi |
| `send_kind` | VARCHAR(10) | Y | | `TEXT` \| `TEMPLATE` |
| `attempt` | SMALLINT | N | 0 | |
| `last_error` | TEXT | Y | | detail error Meta/gowa |
| `id_chat` | UUID | Y | | chat hasil kirim |
| `executed_at` | TIMESTAMPTZ | Y | | |
| `resent_by` | BIGINT | Y | | account yang kirim ulang |
| `created_at` | TIMESTAMPTZ | N | now() | |
| `updated_at` | TIMESTAMPTZ | Y | | |

Index:
- `idx_ofj_pending_due` (`due_at`) WHERE `status = 'PENDING'`, untuk recovery poller (partial index, kecil)
- `idx_ofj_order` (`id_order`, `status`), untuk pembatalan konfirmasi & detail order
- `uq_ofj_order_pending` UNIQUE (`id_order`) WHERE `status IN ('PENDING','PROCESSING')`, maksimal satu job aktif per order
- `idx_ofj_ws_status` (`id_workspace`, `status`, `created_at`), untuk monitoring

### 3.6 `whatsapp_cloud_usage` (ledger)
Satu baris per pesan Cloud keluar yang relevan dengan biaya.

| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `id` | BIGSERIAL | N | PK |
| `wamid` | TEXT | N | ID pesan Meta |
| `id_workspace` | BIGINT | N | workspace yang menanggung biaya (D5) |
| `id_cloud_number` | UUID | N | |
| `id_chat` | UUID | Y | |
| `send_source` | VARCHAR(20) | N | `CHAT_AGENT` \| `BOT` \| `FOLLOWUP` \| `CONFIRMATION` \| `TEMPLATE_MANUAL` \| `BLAST` |
| `template_category` | VARCHAR(20) | Y | kategori template saat kirim (untuk estimasi provisional) |
| `category` | VARCHAR(20) | Y | kategori dari Meta `pricing.category` |
| `pricing_type` | VARCHAR(20) | Y | `regular` \| `free_customer_service` \| `free_entry_point` |
| `pricing_model` | VARCHAR(10) | Y | `PMP` |
| `billable` | BOOLEAN | N | |
| `estimated_cost` | NUMERIC(14,2) | N | 0 bila tidak billable |
| `currency` | VARCHAR(3) | N | |
| `state` | VARCHAR(12) | N | `PROVISIONAL` \| `CONFIRMED` \| `VOID` |
| `period` | CHAR(7) | N | `YYYY-MM` (Asia/Jakarta) saat kirim |
| `occurred_at` | TIMESTAMPTZ | N | waktu kirim |
| `confirmed_at` | TIMESTAMPTZ | Y | |

Index:
- `uq_wcu_wamid` UNIQUE (`wamid`)
- `idx_wcu_budget` (`id_workspace`, `period`) INCLUDE (`estimated_cost`, `state`), untuk agregasi budget
- `idx_wcu_ws_time` (`id_workspace`, `occurred_at`), untuk laporan

Query budget (dipakai FR-47):
```sql
SELECT COALESCE(SUM(estimated_cost),0)
FROM whatsapp_cloud_usage
WHERE id_workspace = :ws AND period = :period AND state IN ('PROVISIONAL','CONFIRMED');
```

### 3.7 `whatsapp_cloud_rate`
| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `id` | BIGSERIAL | N | PK |
| `category` | VARCHAR(20) | N | `marketing` \| `utility` \| `authentication` \| `service` |
| `price` | NUMERIC(14,4) | N | per pesan |
| `currency` | VARCHAR(3) | N | |
| `effective_from` | DATE | N | |
| `created_by` | BIGINT | Y | |
| `created_at` | TIMESTAMPTZ | N | |

- `uq_wcr_cat_from` UNIQUE (`category`, `currency`, `effective_from`)
- Rate yang berlaku = baris dengan `effective_from <= tanggal kirim` terbaru per kategori.
- Kategori tanpa rate dianggap 0 dan ditampilkan sebagai peringatan "rate belum diatur" di dashboard.

### 3.8 `whatsapp_webhook_event` (dedupe)
| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `dedupe_key` | VARCHAR(200) | N | PK. `in:{wamid}` / `st:{wamid}:{status}` |
| `id_cloud_number` | UUID | Y | |
| `received_at` | TIMESTAMPTZ | N | default now() |

- `idx_wwe_received` (`received_at`), untuk job pembersih (hapus > 14 hari, batch 5.000).

### 3.9 `whatsapp_provider_audit`
| Kolom | Tipe | Null | Keterangan |
|---|---|---|---|
| `id` | BIGSERIAL | N | PK |
| `id_workspace` | BIGINT | Y | null untuk aksi global (rate card, default delay, nomor) |
| `action` | VARCHAR(40) | N | `PROVIDER_SWITCHED`, `CHANNEL_ASSIGNED`, `BUDGET_UPDATED`, `FOLLOWUP_DELAY_UPDATED`, `GLOBAL_DELAY_UPDATED`, `TEMPLATE_BINDING_UPDATED`, `CLOUD_NUMBER_CREATED/UPDATED/DELETED`, `RATE_UPDATED`, `BUDGET_ALERT` |
| `old_value` | JSONB | Y | |
| `new_value` | JSONB | Y | secret **tidak pernah** dicatat |
| `actor_id` | BIGINT | Y | `account.id` |
| `created_at` | TIMESTAMPTZ | N | |

- `idx_wpa_ws_time` (`id_workspace`, `created_at DESC`)

---

## 4. Perubahan Tabel Existing

| Tabel | Kolom baru | Tipe | Default / Null | Keterangan |
|---|---|---|---|---|
| `workspace` | `whatsapp_provider` | VARCHAR(20) | `'GOWA'` NOT NULL | provider aktif |
| `workspace` | `cloud_number_id` | UUID | null | FK `whatsapp_cloud_number.id` |
| `contact` | `bsuid` | TEXT | null | BSUID Meta |
| `contact` | `wa_username` | TEXT | null | |
| `conversation` | `last_inbound_at` | TIMESTAMPTZ | null | basis window 24 jam (kedua provider) |
| `conversation` | `fep_expires_at` | TIMESTAMPTZ | null | free entry point CTWA |
| `chat` | `channel_provider` | VARCHAR(20) | null | `GOWA`/`CLOUD_API`. Null = data lama (gowa) |
| `chat` | `send_source` | VARCHAR(20) | null | sumber pesan keluar |
| `chat` | `error_code` | VARCHAR(20) | null | |
| `chat` | `error_message` | TEXT | null | |
| `chat` | `status_updated_at` | TIMESTAMPTZ | null | |

Constraint/index tambahan:
- `ck_workspace_provider` CHECK (`whatsapp_provider IN ('GOWA','CLOUD_API')`)
- `uq_workspace_cloud_number` UNIQUE (`cloud_number_id`) WHERE `cloud_number_id IS NOT NULL`, karena satu nomor Cloud hanya untuk satu workspace
- `idx_contact_ws_bsuid` (`id_workspace`, `bsuid`) WHERE `bsuid IS NOT NULL`
- `idx_chat_message_id` sudah ada (non-unique) dan dipakai untuk update status. **Tidak** dijadikan unique karena data lama mungkin duplikat. Idempotensi ditangani `whatsapp_webhook_event`.
- `"order"` tidak berubah. Kode order (`order_code`) sudah ada. Tambah index kalau belum ada: `idx_order_code` (`order_code`), untuk pencocokan konfirmasi via kode (FR-37).

Nilai `chat.status` diperluas (kolom TEXT, tanpa migrasi): `SENT`, `DELIVERED`, `READ`, `PLAYED`, `FAILED`.

---

## 5. State Machine `order_followup_job.status`

```
            create (delay>0)
                 │
                 ▼
             PENDING ──(konfirmasi via chat)──────────► SKIPPED (CONFIRMED_VIA_CHAT)
               │  └──(event ubah nomor WA)────────────► CANCELLED (REPLACED) + job baru PENDING
               │  └──(order dihapus/dibatalkan)───────► SKIPPED (ORDER_INACTIVE)
               ▼ due_at (in-memory / poller, lock)
           PROCESSING
     ┌─────────┼───────────────┬───────────────────┬─────────────────────┐
     ▼         ▼               ▼                   ▼                     ▼
 SENT_FREE  SENT_TEMPLATE  BLOCKED_BUDGET     FAILED (TEMPLATE_NOT_SET /  PENDING (retry transient,
                              │               CHANNEL_DISCONNECTED /      attempt<3, due_at+backoff)
                              │               META_ERROR)
                              └──── resend manual ────┴──► PROCESSING
```
- Status terminal: `SENT_FREE`, `SENT_TEMPLATE`, `SKIPPED`, `CANCELLED`.
- `BLOCKED_BUDGET` dan `FAILED` hanya bisa keluar lewat resend manual (D8).

## 6. State `whatsapp_cloud_usage.state`
```
(kirim template diterima Meta) ──► PROVISIONAL ──(webhook pricing)──► CONFIRMED
                                       └──────(status failed tanpa pricing)──► VOID
(kirim non-template) ──(webhook pricing)──► CONFIRMED (insert langsung)
```

---

## 7. Seed & Konfigurasi

```sql
-- InitializerSeeder (pola sama dengan bot.reply.delay)
INSERT INTO app_config (config_name, config, deskripsi, created_at)
SELECT 'order.followup.delay.seconds', '5', 'Delay default follow-up order (detik)', now()
WHERE NOT EXISTS (SELECT 1 FROM app_config WHERE config_name = 'order.followup.delay.seconds');
```
Rate card **tidak** di-seed (harga diisi OWNER). Dashboard memberi peringatan kalau rate kosong.

---

## 8. Skrip Migrasi Manual

File: `docs/sql/whatsapp-cloud-module.sql`, dijalankan **setelah** deploy aplikasi pertama (Hibernate sudah membuat tabel/kolom). Isinya idempotent:

```sql
-- 1. Default & backfill provider
UPDATE workspace SET whatsapp_provider = 'GOWA' WHERE whatsapp_provider IS NULL;
ALTER TABLE workspace ALTER COLUMN whatsapp_provider SET DEFAULT 'GOWA';
ALTER TABLE workspace ALTER COLUMN whatsapp_provider SET NOT NULL;

-- 2. Partial unique index & check (Hibernate tidak membuat partial index)
CREATE UNIQUE INDEX IF NOT EXISTS uq_workspace_cloud_number ON workspace(cloud_number_id) WHERE cloud_number_id IS NOT NULL;
CREATE UNIQUE INDEX IF NOT EXISTS uq_wcn_phone_number_id ON whatsapp_cloud_number(phone_number_id) WHERE deleted_at IS NULL;
CREATE UNIQUE INDEX IF NOT EXISTS uq_wcn_nomor ON whatsapp_cloud_number(nomor_whatsapp) WHERE deleted_at IS NULL;
CREATE UNIQUE INDEX IF NOT EXISTS uq_ofj_order_pending ON order_followup_job(id_order) WHERE status IN ('PENDING','PROCESSING');
CREATE INDEX IF NOT EXISTS idx_ofj_pending_due ON order_followup_job(due_at) WHERE status = 'PENDING';
CREATE INDEX IF NOT EXISTS idx_contact_ws_bsuid ON contact(id_workspace, bsuid) WHERE bsuid IS NOT NULL;
CREATE INDEX IF NOT EXISTS idx_order_code ON "order"(order_code);
CREATE INDEX IF NOT EXISTS idx_wcu_budget ON whatsapp_cloud_usage(id_workspace, period) INCLUDE (estimated_cost, state);
-- (CHECK constraint: tambahkan dengan ALTER TABLE ... ADD CONSTRAINT ... NOT VALID; lalu VALIDATE)

-- 3. Backfill window 24 jam
UPDATE conversation c SET last_inbound_at = x.last_in
FROM (SELECT id_conversation, MAX(sent_at) AS last_in FROM chat WHERE pengirim = 'CUSTOMER' GROUP BY id_conversation) x
WHERE x.id_conversation = c.id AND c.last_inbound_at IS NULL;
```
Backfill `last_inbound_at` di produksi dijalankan per batch (mis. per 10.000 conversation) supaya tidak mengunci tabel lama.

---

## 9. Volume, Retensi, dan Housekeeping

| Tabel | Pertumbuhan | Retensi |
|---|---|---|
| `whatsapp_webhook_event` | ~2–4 baris per pesan Cloud | hapus > 14 hari (job harian) |
| `order_followup_job` | 1 per order checkout | permanen (audit), opsional arsip > 12 bulan |
| `whatsapp_cloud_usage` | 1 per pesan Cloud keluar | permanen (dasar penagihan workspace) |
| `whatsapp_meta_template` | puluhan per nomor | upsert, tanpa hapus fisik |
| `whatsapp_provider_audit` | rendah | permanen |

---

## 10. Pemetaan Entity JPA

| Entity | Tabel | Catatan |
|---|---|---|
| `WhatsappCloudNumber` | `whatsapp_cloud_number` | getter secret hanya dipakai `SecretCrypto` dan tidak diserialisasi (`@JsonIgnore`) |
| `WorkspaceWhatsappSetting` | `workspace_whatsapp_setting` | `@Id idWorkspace` |
| `WhatsappMetaTemplate` | `whatsapp_meta_template` | `components` via `@JdbcTypeCode(SqlTypes.JSON)` |
| `WhatsappTemplateBinding` | `whatsapp_template_binding` | `paramMapping` JSON |
| `OrderFollowupJob` | `order_followup_job` | repository dengan native query `FOR UPDATE SKIP LOCKED` |
| `WhatsappCloudUsage` | `whatsapp_cloud_usage` | |
| `WhatsappCloudRate` | `whatsapp_cloud_rate` | |
| `WhatsappWebhookEvent` | `whatsapp_webhook_event` | insert via native `INSERT … ON CONFLICT DO NOTHING` (return affected rows) |
| `WhatsappProviderAudit` | `whatsapp_provider_audit` | |
| `Workspace` (ubah) | `workspace` | + `whatsappProvider`, `cloudNumberId`, relasi LAZY `cloudNumber` |
| `Contact`, `Conversation`, `Chat` (ubah) | | kolom sesuai §4 |
