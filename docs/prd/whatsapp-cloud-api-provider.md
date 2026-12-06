# PRD: WhatsApp Cloud API Module & Switch Provider per Workspace (Backend)

| Field | Value |
|---|---|
| Feature name | WhatsApp Cloud API Module + Workspace Provider Switch (Gateway gowa ⇄ Cloud API) |
| Status | **Final, Ready for Implementation** (semua open question terjawab, lihat §2.2) |
| Scope | Backend (Spring Boot) |
| Dokumen terkait | [Review teknis](../WhatsappCloudAPI/integration-review.md) · [Database design](../tdd/whatsapp-cloud-api-database.md) · [Development plan](../tdd/whatsapp-cloud-api-development-plan.md) · [PRD Frontend](./whatsapp-cloud-api-provider-frontend.md) · [Referensi Cloud API](../WhatsappCloudAPI/whatsapp-chat-integration.md) |
| Last updated | 2026-11-26 |
| Target pembaca | Backend developer, QA, Product |

> Nomor baris mengacu pada working tree per 2026-11-26.

---

## Daftar Isi
1. [Background](#1-background)
2. [Keputusan](#2-keputusan)
3. [Goals & Non-Goals](#3-goals--non-goals)
4. [Konsep & Arsitektur](#4-konsep--arsitektur)
5. [Role & Hak Akses](#5-role--hak-akses)
6. [User Stories](#6-user-stories)
7. [Functional Requirements](#7-functional-requirements)
8. [Non-Functional Requirements](#8-non-functional-requirements)
9. [Data Model (ringkas)](#9-data-model-ringkas)
10. [API Summary](#10-api-summary)
11. [WebSocket Events](#11-websocket-events)
12. [Error Codes](#12-error-codes)
13. [Acceptance Criteria](#13-acceptance-criteria)
14. [Risiko](#14-risiko)

---

## 1. Background

Semua komunikasi WhatsApp saat ini berjalan melalui **gowa** (gateway open-source yang meniru WhatsApp Web). Gowa murah dan mudah, tetapi tidak resmi: risiko blokir, sesi bisa logout sendiri, dan tidak ada status delivered/read yang andal. Akun **WhatsApp Cloud API (Meta) sudah terverifikasi dan siap dipakai**. Platform harus mendukung keduanya, dan setiap workspace bisa **di-switch dari dashboard**.

Masalah di kode saat ini:
- Pengiriman dan penerimaan terkunci ke gowa. `WhatsappClientHelper` dipanggil langsung dari `ChatService:167-185`, `OrderEventListener:59-79`, dan `BlastSenderService:29-56`. Webhook hanya memahami `WebhookEnvelopeV2`.
- Follow-up order dikirim **langsung** saat checkout (`OrderOrchestrationService:92-98`), tanpa delay dan tanpa dibatalkan oleh konfirmasi order via chat. Customer bisa menerima follow-up **dan** konfirmasi.
- `OrderService.getConfirmOrder:756` memakai `.get(0)`. Kalau tidak ada order yang cocok, terjadi exception dan alur eskalasi "pesanan akan diproses" tidak pernah jalan.
- Pencocokan konfirmasi order memakai **nama penerima + nama produk + 20 menit**, bukan kode order.

## 2. Keputusan

### 2.1 Keputusan stakeholder
| # | Keputusan |
|---|---|
| D1 | Dashboard bisa **switch** gowa ⇄ Cloud API per workspace. **Cloud API adalah modul terpisah** (entitas, API, dan menu sendiri) |
| D2 | Akun Cloud API sudah terverifikasi. **Tanpa Embedded Signup** |
| D3 | Nomor didaftarkan oleh admin platform (role `OWNER`). **Kredensial Cloud API diisi di dashboard per nomor** |
| D4 | Follow-up order punya **delay** setelah order dibuat |
| D5 | **Biaya Cloud API ditanggung per workspace** |
| D6 | **Batas biaya (budget) per workspace** |
| D7 | Kalau customer lebih dulu mengirim **pesan order yang cocok** (fungsi konfirmasi order yang sudah ada), yang dikirim adalah **pesan CONFIRMATION**, dan **follow-up dibatalkan** |
| D8 | Follow-up yang terblokir budget **dikirim ulang manual**, tanpa antrian otomatis |
| D9 | Delay follow-up **configurable**, dengan default **5 detik** |
| D10 | **Kode order sudah ada di pesan order** dari checkout. Pencocokan konfirmasi memakai kode order |

### 2.2 Status open question
Semua pertanyaan dari draft sebelumnya sudah terjawab. Item berikut ditetapkan dengan rekomendasi dan tidak memblokir implementasi:

| # | Topik | Ketetapan |
|---|---|---|
| R1 | Pesan masuk ke nomor yang **tidak aktif** setelah switch | Disimpan dan ditampilkan dengan badge. Bot tidak membalas (FR-14) |
| R2 | Switch ke Cloud tanpa binding template follow-up | **Diblok** (FR-12) |
| R3 | Migrasi nomor yang sama dari gowa ke Cloud | Hapus dari Gateway, daftarkan di Cloud, lalu switch. Tanpa alur khusus |
| R4 | Blast untuk workspace Cloud | Diblok sampai fase Blast Cloud (FR-53) |
| R5 | Format kode order di pesan checkout | Backend mengekstrak kode dari **mana pun di dalam pesan** (FR-37) dan juga menghasilkan pesan berkode sendiri (FR-38). **Verifikasi format aktual pesan checkout di Fase 0** (Development plan §Fase 0) |

---

## 3. Goals & Non-Goals

### Goals
- **G-1:** Admin platform dapat mendaftarkan dan mengelola nomor Cloud API beserta kredensialnya, di modul terpisah dari gowa.
- **G-2:** Workspace bisa memasang nomor gowa dan/atau nomor Cloud, lalu **switch** provider aktif tanpa kehilangan histori.
- **G-3:** Fitur inti identik di kedua provider: inbox 2 arah (teks, gambar, video, dokumen, audio, reply), bot AI, follow-up/konfirmasi order, dan realtime.
- **G-4:** Follow-up order dijadwalkan dengan **delay yang dapat dikonfigurasi** dan dibatalkan kalau order dikonfirmasi lewat chat (berlaku di kedua provider).
- **G-5:** Pemakaian berbayar Cloud API tercatat, dilaporkan, dan **dibatasi budget per workspace**.
- **G-6:** Perilaku workspace gowa tidak berubah, kecuali perbaikan alur follow-up/konfirmasi (G-4) dan bug `getConfirmOrder`.

### Non-Goals
- Embedded Signup / Tech Provider.
- Membuat/mengedit template Meta dari dashboard. Template dibuat di WhatsApp Manager dan sistem hanya menyinkronkan.
- Blast via Cloud API (fase terpisah, lihat development plan).
- Penagihan (invoice/payment) ke workspace. Sistem hanya mencatat, melaporkan, dan membatasi.
- Calling, Groups, Flows, katalog, dan coexistence dengan WhatsApp Business app.
- Lebih dari satu nomor aktif per workspace.

---

## 4. Konsep & Arsitektur

| Istilah | Definisi |
|---|---|
| **Gateway number** | Nomor gowa. Entitas lama `WhatsappBusinessApi`, tidak diubah |
| **Cloud number** | Nomor Cloud API. Entitas baru `WhatsappCloudNumber`, dengan kredensial per nomor |
| **Provider aktif** | `workspace.whatsapp_provider` = `GOWA` \| `CLOUD_API`. Menentukan channel semua pesan keluar |
| **CSW (window)** | 24 jam sejak pesan terakhir customer. Di dalam window: semua tipe pesan (gratis). Di luar window: hanya template APPROVED (berbayar) |
| **Template Meta** | Template yang disetujui Meta. Berbeda dari `ChatTemplate` internal |
| **Template binding** | Pemetaan tujuan (`FOLLOWUP-COD`, ...) ke template Meta + mapping variabel, per workspace |
| **Follow-up job** | Jadwal pengiriman follow-up order, tersimpan di DB |
| **Usage** | Catatan per pesan Cloud API keluar (kategori, billable, estimasi biaya) |
| **Budget** | Batas estimasi biaya bulanan per workspace |

```
Dashboard ──► Workspace.whatsapp_provider ─┬─ GOWA      → waba_id         → WhatsappBusinessApi (modul lama)
                                           └─ CLOUD_API → cloud_number_id → WhatsappCloudNumber (modul baru)

Outbound:  ChatService / Bot / FollowupJob / Template manual
             → WhatsappMessagingService (window check, budget check, usage)
             → WhatsappProviderRouter.forWorkspace(id)
                 ├─ GowaProvider     → WhatsappClientHelper (existing)
                 └─ CloudApiProvider → CloudApiClient (Graph API, token per nomor)

Inbound:   POST /whatsapp/webhook                 → GowaWebhookAdapter  ─┐
           GET|POST /whatsapp-cloud/webhook/{key} → CloudWebhookAdapter ─┴► InboundMessage → WhatsappMessageHandler
                                                                             → Contact/Conversation/Chat → Bot / WebSocket
```

Struktur package (mengikuti layering yang ada):
```
controller/   WhatsappCloudController, WhatsappCloudWebhookController, WorkspaceWhatsappSettingController
entity/       WhatsappCloudNumber, WhatsappMetaTemplate, WhatsappTemplateBinding, WorkspaceWhatsappSetting,
              OrderFollowupJob, WhatsappCloudUsage, WhatsappCloudRate, WhatsappWebhookEvent
model/whatsappcloud/   DTO request/response + model webhook Meta
service/whatsappcloud/ CloudApiClient, WhatsappCloudNumberService, CloudWebhookService, CloudTemplateService,
                       CloudUsageService, CloudBudgetService, SecretCrypto
service/chat/provider/ WhatsappProvider, GowaProvider, CloudApiProvider, WhatsappProviderRouter,
                       WhatsappMessagingService, InboundMessage, SendResult
service/order/         OrderFollowupService, OrderFollowupScheduler (baru), OrderEventListener (diubah)
```

---

## 5. Role & Hak Akses

Di dashboard, menu **Pengaturan** hanya bisa diakses `OWNER`, sehingga "admin platform" = role `OWNER`.

| Aksi | OWNER | ADMIN | CUSTOMER_SERVICE |
|---|:-:|:-:|:-:|
| Kelola nomor Cloud (daftar/ubah/hapus/cek/setup webhook/sinkron template) | ✅ | – | – |
| Kelola rate card & default delay global | ✅ | – | – |
| Pasang nomor ke workspace, switch provider | ✅ | – | – |
| Atur delay follow-up workspace, binding template, budget workspace | ✅ | – | – |
| Lihat status budget & laporan usage workspace aktif | ✅ | ✅ | – |
| Kirim template dari inbox | ✅ | ✅ | ✅ |
| Kirim ulang follow-up dari detail order | ✅ | ✅ | ✅ |

Backend wajib menegakkan role ini, bukan hanya frontend.

---

## 6. User Stories

| ID | Sebagai | Saya ingin | Agar |
|---|---|---|---|
| US-1 | Owner | menambah nomor Cloud dengan mengisi Phone Number ID, WABA ID, App ID, App Secret, dan Access Token | nomor resmi bisa dipakai |
| US-2 | Owner | sistem memvalidasi kredensial dan memasang webhook otomatis | tidak perlu setup manual di Meta |
| US-3 | Owner | melihat status nomor (connected, quality, token valid, webhook terverifikasi) | tahu kalau ada masalah |
| US-4 | Owner | memasang nomor Gateway & Cloud ke workspace dan switch provider aktif | bisa pindah provider kapan saja |
| US-5 | Owner | mengatur delay follow-up (global & per workspace) dan memetakan template Meta untuk follow-up/konfirmasi | follow-up tepat waktu dan tetap terkirim di luar window |
| US-6 | Owner | mengatur budget bulanan per workspace dan melihat pemakaian | biaya terkendali dan bisa dibebankan |
| US-7 | Agent | membalas chat dengan cara yang sama apa pun providernya | tidak perlu belajar ulang |
| US-8 | Agent (Cloud) | diberi tahu saat window tertutup dan bisa mengirim template | pesan tidak gagal diam-diam |
| US-9 | Agent (Cloud) | melihat status ✓ / ✓✓ / ✓✓ biru / gagal | tahu pesan dibaca |
| US-10 | Agent | mengirim ulang follow-up yang gagal/terblokir | order tetap ter-follow-up |
| US-11 | Customer | menerima satu pesan yang relevan (konfirmasi **atau** follow-up) | tidak dibanjiri pesan |

---

## 7. Functional Requirements

### 7.1 Modul Cloud: Manajemen Nomor

**FR-1: Entitas terpisah.** Nomor Cloud disimpan di `whatsapp_cloud_number`. `WhatsappBusinessApi` (gowa) tidak diubah.

**FR-2: Registrasi.** `POST /whatsapp-cloud` (OWNER):
```json
{ "label": "CS Toko A", "phoneNumberId": "1234567890", "wabaId": "9876543210",
  "appId": "111222333", "appSecret": "abc...", "accessToken": "EAAG..." }
```
1. Validasi kredensial: `GET /{phoneNumberId}?fields=display_phone_number,verified_name,status,quality_rating,name_status,messaging_limit_tier`. Kalau gagal, tolak dengan error spesifik (`CLOUD_TOKEN_INVALID`, `CLOUD_PHONE_NOT_FOUND`, `CLOUD_PERMISSION_DENIED`).
2. Normalisasi `display_phone_number` ke `62...`. Tolak kalau `phoneNumberId` atau nomornya sudah terdaftar aktif di Cloud (`CLOUD_NUMBER_DUPLICATE`), atau nomornya masih terdaftar sebagai Gateway (`NUMBER_REGISTERED_AS_GATEWAY`).
3. Generate `webhookKey` (32 hex acak) dan `verifyToken` (acak). Enkripsi `appSecret` dan `accessToken` (NFR-3).
4. Setup webhook (FR-4).
5. `status = CONNECTED` jika Meta `CONNECTED` dan webhook sukses. Selain itu `DISCONNECTED` + `statusReason`.
6. Sinkronisasi template async (FR-24).

Response tidak pernah memuat `appSecret`/`accessToken`, hanya `accessTokenLast4`.

**FR-3: Update.** `PUT /whatsapp-cloud/{id}`: ubah label/kredensial (field kosong = tidak diubah). Kalau kredensial berubah, validasi ulang (FR-2 langkah 1) dan jalankan FR-4.

**FR-4: Setup webhook per nomor.**
1. `POST /{wabaId}/subscribed_apps`.
2. `POST /{phoneNumberId}` dengan `{ "webhook_configuration": { "override_callback_uri": "{app.public-base-url}/whatsapp-cloud/webhook/{webhookKey}", "verify_token": "{verifyToken}" } }`.
3. Kalau gagal, nomor tetap tersimpan dengan `statusReason = WEBHOOK_NOT_CONFIGURED`. Detail nomor menampilkan Callback URL + Verify Token untuk diisi manual.
4. Ulang via `POST /whatsapp-cloud/{id}/webhook/setup`.
5. `webhook_verified_at` diisi saat GET verifikasi Meta sukses (FR-17).

**FR-5: List / detail / available.**
- `GET /whatsapp-cloud?page&limit&search`
- `GET /whatsapp-cloud/{id}` (dengan Callback URL & Verify Token)
- `GET /whatsapp-cloud/available` (nomor `CONNECTED` yang belum dipakai workspace)

**FR-6: Hapus.** `POST /whatsapp-cloud/delete { id }`. Ditolak kalau dipakai workspace (`CLOUD_NUMBER_IN_USE`, dengan nama workspace). Kalau tidak: soft delete, hapus kredensial terenkripsi, dan `DELETE /{wabaId}/subscribed_apps` (best effort).

**FR-7: Health check.** `POST /whatsapp-cloud/{id}/check` dan scheduler (cron dikonfigurasi, default tiap 15 menit) menjalankan `GET /{phoneNumberId}` untuk meng-update status, quality, tier, dan `last_health_check_at`. Error 190 → `DISCONNECTED/TOKEN_INVALID`. Error 10/200 → `DISCONNECTED/PERMISSION`. Perubahan status → event `WHATSAPP_CHANNEL_STATUS` (§11).

### 7.2 Workspace: Pemasangan, Switch, dan Pengaturan

**FR-8: Kolom workspace.** `workspace.whatsapp_provider` (default `GOWA`) dan `workspace.cloud_number_id` (unik antar workspace). `waba_id` tetap.

**FR-9: Pengaturan WhatsApp workspace.** `GET /workspace/{id}/whatsapp-setting`:
```json
{ "provider": "GOWA",
  "gateway": { "wabaId": "uuid", "nomor": "62812...", "status": "CONNECTED" },
  "cloud":   { "cloudNumberId": "uuid", "nomor": "62813...", "displayName": "Toko A", "status": "CONNECTED", "qualityRating": "GREEN" },
  "followup": { "delaySeconds": null, "effectiveDelaySeconds": 5, "globalDefaultDelaySeconds": 5 },
  "templateBindings": [ { "purpose": "FOLLOWUP-COD", "metaTemplateId": "uuid", "templateName": "followup_cod",
                          "language": "id", "category": "UTILITY", "templateStatus": "APPROVED",
                          "paramMapping": { "body": ["nama_customer","kode_order","harga_produk"] } } ],
  "budget": { "period": "2026-11", "monthlyLimit": 500000, "spent": 412000, "pct": 82.4, "level": "WARNING" },
  "canSwitchToCloud": false,
  "switchBlockers": ["FOLLOWUP_TEMPLATE_NOT_SET:FOLLOWUP-TRANSFER"] }
```

**FR-10: Pasang nomor.** `PUT /workspace/{id}/whatsapp-setting/channel { "wabaId": "uuid|null", "cloudNumberId": "uuid|null" }` (OWNER).
- Nomor harus `CONNECTED` dan belum dipakai workspace lain.
- Nomor milik provider yang **aktif** tidak boleh dilepas (`ACTIVE_CHANNEL_CANNOT_BE_REMOVED`).
- Form workspace lama (`wabaId` di `upsertWorkspace`) tetap berfungsi.

**FR-11: Switch provider.** `PUT /workspace/{id}/whatsapp-setting/provider { "provider": "CLOUD_API" | "GOWA" }` (OWNER).

**FR-12: Validasi switch.**
- Nomor tujuan terpasang dan `CONNECTED` (`TARGET_CHANNEL_NOT_READY`).
- Ke `CLOUD_API`: binding `FOLLOWUP-COD`, `FOLLOWUP-TRANSFER`, `CONFIRMATION-COD`, dan `CONFIRMATION-TRANSFER` ada dan templatenya `APPROVED`. Kalau tidak, `400 SWITCH_BLOCKED` + `switchBlockers`.

**FR-13: Efek switch.**
- Semua pesan keluar berikutnya (agent, bot, follow-up yang dieksekusi setelah switch) memakai provider baru.
- Event `WHATSAPP_PROVIDER_CHANGED`, plus audit log (siapa, kapan, dari → ke).
- Campaign blast gowa `RUNNING` tetap berjalan di nomor gowa-nya.

**FR-14: Pesan masuk dari channel tidak aktif.** Tetap disimpan ke conversation yang sama dengan `chat.channel_provider` = channel asal, ditandai `fromInactiveChannel=true` di payload chat. Bot **tidak** membalas, dan pencocokan konfirmasi order **tidak** dijalankan. `conversation.status` diperlakukan seperti pesan masuk biasa (masuk antrian agent).

**FR-15: Info provider.** Detail/list workspace dan detail percakapan menyertakan `whatsappProvider`.

### 7.3 Provider Layer

**FR-16: Abstraksi.**
- Interface `WhatsappProvider` (`sendText`, `sendMedia`, `sendTemplate`, `markRead`, `checkHealth`) dengan implementasi `GowaProvider` (membungkus `WhatsappClientHelper` tanpa mengubah perilaku) dan `CloudApiProvider`.
- `WhatsappProviderRouter.forWorkspace(workspaceId)` memilih provider.
- Semua pemanggil langsung `WhatsappClientHelper.sendXxx` (`ChatService`, `OrderEventListener`, `BlastSenderService`) dipindah ke `WhatsappMessagingService`.
- `ChatSendContext.deviceId` diganti `provider` + `channelId`.
- Hasil kirim memakai `SendResult { success, messageId, errorCode, errorMessage, retryable, windowClosed, budgetExceeded }`.

### 7.4 Webhook Cloud API

**FR-17: Verifikasi.** `GET /whatsapp-cloud/webhook/{webhookKey}`. Kalau `hub.verify_token` cocok dengan token nomor, balas `200` + `hub.challenge` (text/plain) dan set `webhook_verified_at`. Selain itu `403`.

**FR-18: Terima event.** `POST /whatsapp-cloud/webhook/{webhookKey}`:
1. Cari nomor via `webhookKey` (`404` kalau tidak ada).
2. Validasi `X-Hub-Signature-256` = HMAC-SHA256(**appSecret nomor**, **raw body**), constant-time (`401` kalau gagal).
3. Balas `200` < 1 detik, proses `@Async`.
4. Iterasi semua `entry[].changes[]`. Pastikan `metadata.phone_number_id` = nomor ini.
5. Tenant = workspace dengan `cloud_number_id` = nomor ini. Kalau tidak ada, log lalu abaikan.

`SecurityConfig`: tambah `permitAll` untuk `/whatsapp-cloud/webhook/**` (pola `/whatsapp/*/webhook` yang ada **tidak** mencakup path ini).

**FR-19: Idempotensi.** Insert `dedupe_key` ke `whatsapp_webhook_event` (`in:{wamid}`, `st:{wamid}:{status}`). Kalau konflik, lewati. Retensi 14 hari (job pembersih harian).

**FR-20: Pemetaan pesan masuk** ke `InboundMessage`, lalu diproses oleh `WhatsappMessageHandler` yang direfactor (dipakai bersama gowa).

| Cloud `type` | `ChatType` | Catatan |
|---|---|---|
| `text` | TEXT | `text.body` |
| `image`, `sticker` | IMAGE | unduh media + caption |
| `video` | VIDEO | |
| `audio` | AUDIO | |
| `document` | DOCUMENT | simpan `filename` |
| `button` | TEXT | `button.text` |
| `interactive` | TEXT | `button_reply.title` / `list_reply.title` |
| `location`, `contacts` | TEXT | teks ringkas |
| `reaction` | – | diabaikan (fase UX) |
| `system` | – | update kontak (FR-20c) |
| lainnya | TEXT | "[Pesan tidak didukung]" |

- **FR-20a: Kontak.** Upsert berdasarkan `(id_workspace, bsuid)`. Fallback ke nomor (`wa_id`, `PhoneNumberUtil`), lalu isi `bsuid`. Nama dari `profile.name`.
- **FR-20b: Media.** `GET /{media_id}` → `url` (berlaku 5 menit) → unduh dengan Bearer, verifikasi `sha256`, simpan ke MinIO via `MediaHelper`. Kalau gagal, simpan teks "[Media gagal diunduh]".
- **FR-20c: System.** `user_changed_user_id` → ganti `bsuid`. `user_changed_number` → update `phone_number`.
- **FR-20d: Reply.** `context.id` → `findByWhatsappMessageId`.
- **FR-20e: Window.** Setiap pesan customer (kedua provider) meng-update `conversation.last_inbound_at`. Kalau ada `referral`, `fep_expires_at = ts + 72 jam`.
- Event `ChatAsyncEvent` / `IncomingChatEvent` dipublikasikan sama persis seperti sekarang, dengan pengecualian FR-14.

**FR-21: Status pesan.** `statuses[]` → update `chat.status` secara monotonic (`SENT < DELIVERED < READ < PLAYED`, `FAILED` menang) lewat `chat.message_id`, plus simpan error. Publikasikan event `MESSAGE_STATUS_UPDATED`. Field `pricing` diteruskan ke FR-44.

### 7.5 Outbound Cloud API

**FR-22: Pesan bebas (dalam window).**
- Text ≤4096 karakter, `preview_url: true`.
- Image: **konversi ke JPEG** kalau bukan JPEG/PNG (gambar MinIO berformat WebP dari `StorageService.uploadConverted`), ≤5 MB.
- Video MP4 ≤16 MB, Audio ≤16 MB, Document ≤100 MB (dengan `filename`). Semua media di-**upload** (`POST /{phoneNumberId}/media`) lalu dikirim dengan `id`. Caption ≤1024.
- Reply → `context.message_id`.
- `to = +62…` dari `contact.phoneNumber`. Kalau kosong, `recipient = contact.bsuid`.
- `biz_opaque_callback_data` = id chat. Simpan wamid → `chat.message_id`, status `SENT`.

**FR-23: Window check.** Sebelum kirim non-template di workspace `CLOUD_API`: `windowOpen = now < last_inbound_at + 24h || now < fep_expires_at`. Kalau tertutup, `409 WINDOW_CLOSED` tanpa memanggil Meta. Meta 131047 diperlakukan sama. Bot yang menghadapi window tertutup tidak mengirim dan meng-escalate.

**FR-24: Sinkronisasi template Meta.** `GET /{wabaId}/message_templates?fields=id,name,language,category,status,components,parameter_format,quality_score,rejected_reason&limit=100`. Ikuti paging sampai habis, upsert ke `whatsapp_meta_template`, dan tandai yang hilang `DELETED`. Pemicu:
- setelah registrasi,
- `POST /whatsapp-cloud/{id}/templates/sync`,
- scheduler harian.

Kalau binding menunjuk template yang kini bukan `APPROVED`, kirim event `WHATSAPP_TEMPLATE_BINDING_INVALID` ke workspace.

**FR-25: List template.** `GET /whatsapp-cloud/{id}/templates?status=&category=&search=` membaca dari DB, dengan jumlah variabel per komponen (HEADER/BODY/BUTTON URL) hasil parse `components`. `GET /workspace/{id}/whatsapp-setting/templates` = template milik nomor Cloud workspace (untuk inbox & binding, bisa diakses semua role workspace).

**FR-26: Kirim template dari inbox.** `POST /chat/send-template { conversationId, metaTemplateId, parameters: { header?: [...], body: [...], buttons?: [...] } }`.
- Hanya untuk workspace `CLOUD_API`.
- Jumlah parameter divalidasi (`TEMPLATE_PARAM_MISMATCH`).
- Melewati budget check (FR-47).
- Chat disimpan `type=TEXT`, `pesan` = hasil render body, `send_source=TEMPLATE_MANUAL`.

**FR-27: Error handling Meta** (berdasarkan `error.code`):

| Code | Tindakan |
|---|---|
| 131047 | `WINDOW_CLOSED` |
| 130429, 131056, 131000, 131016, 1, 2, HTTP 5xx, `is_transient` | retry backoff 1/4/16 detik, maksimal 3 kali |
| 0, 190 | nomor → `DISCONNECTED/TOKEN_INVALID` + event |
| 10, 200, 368, 131031 | nomor → `DISCONNECTED/PERMISSION` atau `RESTRICTED` + event |
| 131026, 131050, 131062, 132xxx | gagal permanen, simpan `error_code`, tidak retry |

Pesan ke agent: "Gagal mengirim: {error_title} ({code})". Log mencatat `fbtrace_id`.

### 7.6 Read Receipt & Typing

**FR-28:** Saat agent membuka percakapan Cloud, kirim `status: read` untuk pesan masuk terakhir (fire-and-forget). Saat bot mulai memproses balasan, kirim `read` + `typing_indicator`. Gowa: no-op.

### 7.7 Follow-up Order (kedua provider)

#### 7.7.1 Mekanisme existing (hasil verifikasi kode)
1. Checkout mengembalikan nomor WA workspace + pesan prefilled (`MessageConstructorHelper.confirmationMessage:133-140`). Customer mengirimnya lewat `wa.me`.
2. `BotOrchestratorService.onIncomingChat:31-35`: kalau `BotService.isOrderMessage` (regex `ORDER_PATTERN`, `BotService:29-31`) cocok, dipanggil `sendConfirmationMessage`. Ini terjadi **sebelum** `shouldBotReply`.
3. `OrderService.getConfirmOrder:744-759` → `searchOrderForConfirmation` (`OrderRepository:409-418`): nama penerima sama, nama produk `ILIKE`, workspace sama, dibuat ≤20 menit.
4. Kalau cocok, `OrderOrchestrationService.orderConfirmation:209-230` menautkan order ke conversation/contact dan publish `OrderCreatedEvent("CONFIRMATION-*")`. `OrderEventListener.autoFollowup` lalu mengirim teks `ChatTemplate` CONFIRMATION.
5. Follow-up `FOLLOWUP-*` dipublikasikan langsung saat checkout (`OrderOrchestrationService:92-98`), tanpa delay dan tanpa dibatalkan langkah 4.

**FR-30: Delay configurable (D9).**
- **Default global** di `AppConfig` dengan key `order.followup.delay.seconds`, di-seed `5` oleh `InitializerSeeder` (pola sama dengan `bot.reply.delay`). Bisa diubah OWNER: `GET/PUT /master/followup-delay { "delaySeconds": 5 }`.
- **Override per workspace**: `workspace_whatsapp_setting.followup_delay_seconds` (nullable = ikut global). `PUT /workspace/{id}/whatsapp-setting/followup { "delaySeconds": 30 | null }`.
- Validasi 0–86400 detik. `0` = kirim segera (tanpa kesempatan batal).
- Nilai efektif dibaca **saat order dibuat** dan disimpan di job (`due_at`). Mengubah delay tidak menggeser job yang sudah terjadwal.

**FR-31: Penjadwalan.** Untuk `OrderCreatedEvent` tipe `FOLLOWUP-*` (checkout `:92-98` dan ubah nomor WA `:198-204`), listener tidak langsung mengirim. Listener membuat `order_followup_job` (`PENDING`, `due_at = order.createdAt + delayEfektif`; untuk event ubah nomor: `now + delayEfektif`). Job `PENDING` lama milik order yang sama di-`CANCELLED`.

`CONFIRMATION-*` tetap dikirim langsung (FR-35).

**FR-32: Eksekusi presisi.**
1. **In-memory:** setelah commit, task didaftarkan ke `ScheduledExecutorService` tepat di `due_at` (pola `BotDelayManager`).
2. **Recovery poller:** `@Scheduled` tiap 30 detik mengambil job `PENDING` dengan `due_at <= now - 10s` (terlewat karena restart).

Keduanya mengunci job (`FOR UPDATE SKIP LOCKED`), cek ulang `PENDING`, set `PROCESSING`, lalu kirim. Aman untuk multi-instance.

**FR-33: Aksi saat eksekusi** (provider aktif dibaca saat eksekusi):

| Provider | Kondisi | Aksi | Status |
|---|---|---|---|
| GOWA | – | teks `ChatTemplate` FOLLOWUP-* (perilaku sekarang) | `SENT_FREE` |
| CLOUD_API | window terbuka | teks `ChatTemplate` (gratis) | `SENT_FREE` |
| CLOUD_API | window tertutup, binding ada, budget cukup | template Meta binding, variabel dari `buildOrderParams` | `SENT_TEMPLATE` |
| CLOUD_API | binding tidak ada / template tidak APPROVED | tidak kirim + `OrderHistory` | `FAILED` (`TEMPLATE_NOT_SET`) |
| CLOUD_API | budget habis | tidak kirim + `OrderHistory` | `BLOCKED_BUDGET` |
| semua | order sudah dihapus/dibatalkan | tidak kirim | `SKIPPED` (`ORDER_INACTIVE`) |
| semua | channel `DISCONNECTED` | tidak kirim + `OrderHistory` | `FAILED` (`CHANNEL_DISCONNECTED`) |

- Error transient: `attempt+1`, `due_at` dimundurkan (backoff), maksimal 3 kali, lalu `FAILED`.
- Setelah terkirim, sisa logika `autoFollowup` tetap berjalan: conversation dibuat/ditautkan, `Chat` (`pengirim=BOT`, `send_source=FOLLOWUP`), `activeOrderId`, dan event WebSocket.

**FR-34: Batal karena konfirmasi via chat (D7).** Di `orderConfirmation`, setelah order X cocok dan **sebelum** publish `CONFIRMATION-*`, job `FOLLOWUP-*` `PENDING` milik order X → `SKIPPED` (`CONFIRMED_VIA_CHAT`) dalam transaksi yang sama (lock baris job).
- Kalau job sudah `PROCESSING`/`SENT_*`, konfirmasi tetap dikirim (perilaku sekarang).
- Pesan customer yang tidak cocok dengan order **tidak** membatalkan follow-up.

**FR-35: Konfirmasi.** `CONFIRMATION-*` dikirim langsung lewat provider aktif:
- **GOWA:** teks `ChatTemplate`.
- **CLOUD_API:** window pasti terbuka karena customer baru saja chat, jadi teks `ChatTemplate` (gratis). Kalau ternyata tertutup, pakai binding `CONFIRMATION-*` (cek budget).

**FR-36: Perbaikan `getConfirmOrder`.**
- `searchOrderForConfirmation` dipanggil dengan hasil kosong yang aman (`Optional`), tanpa `.get(0)`.
- Kalau tidak ditemukan, cabang eskalasi + balasan "Baik kak, pesanan kakak akan saya proses ya…" di `BotService.sendConfirmationMessage` benar-benar berjalan.
- Hapus cabang mati `orderInfo == null`.

**FR-37: Pencocokan via kode order (D10).**
1. `isOrderMessage` tetap memakai pola kalimat yang ada, tetapi pola diperluas agar kode order di posisi mana pun tidak merusak ekstraksi nama produk/nama customer.
2. Kode order diekstrak dari pesan dengan pola kode yang berlaku (`\b\d{9}\b`, format `YYMM` + 5 digit dari `generateOrderCode`, serta format lama `ORD-\d{6}-\d{5}`). Pola disimpan sebagai konstanta tunggal.
3. **Prioritas pencocokan:**
   - (a) **kode order** + workspace + order dibuat ≤ 24 jam + belum ditautkan ke conversation lain.
   - (b) **fallback** nama penerima + nama produk + ≤20 menit (perilaku sekarang, untuk pesan tanpa kode).
4. Kode yang ditemukan tetapi tidak cocok dengan order mana pun menjadi "tidak ditemukan" (eskalasi FR-36), tidak fallback ke nama.

**FR-38: Pesan checkout dari backend.** `MessageConstructorHelper.confirmationMessage` ditambah parameter kode order:
`Halo, saya sudah melakukan pemesanan {nama_produk} dengan kode order {kode_order}, atas nama {nama_customer}. Mohon segera diproses ya 🙏🏻`
`OrderCreatedResponse` ditambah field `orderCode`. Aplikasi checkout boleh memakai pesan dari backend atau membentuk sendiri, karena FR-37 menangani keduanya. Format akhir disesuaikan dengan pesan checkout yang sudah berjalan (verifikasi di Fase 0).

**FR-39: Variabel template.** `buildOrderParams` sudah menyediakan `kode_order` (`MessageConstructorHelper:200`) dan dipakai untuk mapping template Meta.

**FR-40: Binding template.** `PUT /workspace/{id}/whatsapp-setting/template-bindings` (OWNER):
```json
[ { "purpose": "FOLLOWUP-COD", "metaTemplateId": "uuid",
    "paramMapping": { "header": [], "body": ["nama_customer","kode_order","harga_produk"], "buttons": [] } } ]
```
- `purpose` ∈ `FOLLOWUP-COD`, `FOLLOWUP-TRANSFER`, `CONFIRMATION-COD`, `CONFIRMATION-TRANSFER`.
- Template harus milik nomor Cloud workspace dan `APPROVED`. Kategori `MARKETING` diberi peringatan.
- Key mapping ∈ key `buildOrderParams`. `GET /workspace/{id}/whatsapp-setting/template-variables` mengembalikan daftarnya.
- Jumlah variabel per komponen harus sama.

**FR-41: Visibilitas.** Detail order (`GET` detail order yang ada) menambahkan:
```json
"followup": { "status": "PENDING|SENT_FREE|SENT_TEMPLATE|SKIPPED|CANCELLED|BLOCKED_BUDGET|FAILED",
              "reason": "CONFIRMED_VIA_CHAT", "dueAt": "...", "sentAt": "...", "provider": "CLOUD_API",
              "canResend": false }
```

**FR-42: Kirim ulang manual (D8).** `POST /order/{id}/followup/resend` (semua role workspace), hanya untuk status `BLOCKED_BUDGET` atau `FAILED`. Logika FR-33 dijalankan seketika (termasuk window & budget check). Job yang sama di-update (`attempt+1`), dicatat di `OrderHistory` ("Follow-up dikirim ulang oleh {username}"). Kalau budget masih habis, `BUDGET_EXCEEDED`. Tidak ada antrian otomatis.

### 7.8 Biaya & Budget

**FR-43: Rate card.** `GET/PUT /whatsapp-cloud/rates` (OWNER). Setiap entri berisi `category` (`marketing`/`utility`/`authentication`/`service`), `price`, `currency`, dan `effectiveFrom`. Dipakai untuk estimasi.

**FR-44: Pencatatan usage (2 tahap).**
1. **Provisional:** setiap template Cloud yang diterima Meta langsung dicatat (`state=PROVISIONAL`, `billable=true`, `estimated_cost` = rate kategori template).
2. **Konfirmasi:** webhook status pertama yang membawa `pricing` meng-update baris (atau insert untuk non-template) menjadi `CONFIRMED`, dengan `billable`/`category` dari Meta dan biaya dihitung ulang (`billable=false` → 0). Pesan `failed` tanpa pricing → `VOID`.

Setiap baris unik per `wamid` dan berisi `id_workspace` (workspace pemilik conversation saat kirim), `id_cloud_number`, `id_chat`, `send_source`, dan `period` (`YYYY-MM`, Asia/Jakarta).

**FR-45: Laporan.** `GET /whatsapp-cloud/usage?workspaceId=&from=&to=&groupBy=day|month` (OWNER semua workspace, ADMIN workspace aktif): ringkasan per kategori (billable, free, estimatedCost), per sumber, time series, dan status budget. Export: `GET /whatsapp-cloud/usage/export` (Apache POI).

**FR-46: Konfigurasi budget.** `PUT /workspace/{id}/whatsapp-setting/budget` (OWNER):
```json
{ "monthlyLimit": 500000, "currency": "IDR", "warningThresholdPct": 80, "action": "BLOCK_PAID", "allowOverrunUntil": null }
```
- `monthlyLimit` null = tanpa batas.
- Periode bulan kalender (Asia/Jakarta).
- `action` ∈ `BLOCK_PAID` | `ALERT_ONLY`.
- `allowOverrunUntil` = pengecualian sementara.
- Currency harus sama dengan rate card.

**FR-47: Budget check sebelum kirim berbayar** (template di luar window: follow-up, konfirmasi fallback, template manual, blast nanti):
1. Kunci baris budget workspace (`FOR UPDATE`).
2. `spent = SUM(estimated_cost)` periode berjalan, state `PROVISIONAL` + `CONFIRMED`.
3. Kalau `spent + rate[kategori] > monthlyLimit`, `action=BLOCK_PAID`, dan tidak ada override aktif: tolak `BUDGET_EXCEEDED`.
4. Kalau lolos, kirim lalu catat `PROVISIONAL` dalam transaksi yang sama.

**Pesan gratis (dalam window) tidak pernah diblokir.**

**FR-48: Notifikasi budget.** Event `WHATSAPP_BUDGET_ALERT` (`WARNING` saat ≥ threshold, `EXCEEDED` saat ≥100%), masing-masing sekali per periode (`last_alert_*`), plus audit log.

**FR-49: Status budget.** `GET /workspace/{id}/whatsapp-setting/budget` → `{ period, monthlyLimit, currency, spent, provisional, remaining, pct, level, action, allowOverrunUntil }`. Rekap admin: `GET /whatsapp-cloud/budgets?period=`.

**FR-50: Label estimasi.** Semua angka biaya adalah **estimasi** dari rate card, bukan tagihan Meta. Respons menyertakan `"estimated": true`.

### 7.9 Blast

**FR-53:** Membuat campaign untuk workspace `CLOUD_API` ditolak dengan `BLAST_NOT_SUPPORTED_FOR_CLOUD`. Campaign gowa tidak berubah.

---

## 8. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-1 | Webhook Cloud membalas `200` < 1 detik (p99) |
| NFR-2 | Tidak ada chat duplikat atau balasan bot ganda akibat retry webhook |
| NFR-3 | `app_secret` & `access_token` dienkripsi AES-256-GCM (key env `WA_CLOUD_SECRET_KEY`). Tidak pernah muncul di response atau log |
| NFR-4 | Signature webhook wajib divalidasi, tanpa bypass di production |
| NFR-5 | Versi Graph API dikonfigurasi (default `v26.0`) |
| NFR-6 | Regresi: semua alur gowa (chat, bot, blast) tetap jalan. Test existing lulus |
| NFR-7 | Timeout Graph: connect 5 s, read 30 s, upload 60 s |
| NFR-8 | Follow-up job tahan restart dan multi-instance. Akurasi eksekusi ±2 detik dari `due_at` saat normal |
| NFR-9 | Budget check aman dari race (tidak melewati limit lebih dari 0 pesan saat konkuren) |
| NFR-10 | Log Graph mencatat `code`, `fbtrace_id`, `cloudNumberId`. Nomor customer dimasking |
| NFR-11 | Feature flag `whatsapp.cloud.enabled` (default `false` sampai go-live) untuk menyembunyikan modul Cloud |

### Konfigurasi baru (`application.properties`)
```properties
whatsapp.cloud.enabled=${WA_CLOUD_ENABLED:false}
app.public-base-url=${APP_PUBLIC_BASE_URL:}
whatsapp.cloud.graph-base-url=${WA_CLOUD_GRAPH_URL:https://graph.facebook.com}
whatsapp.cloud.graph-version=${WA_CLOUD_GRAPH_VERSION:v26.0}
whatsapp.cloud.secret-key=${WA_CLOUD_SECRET_KEY:}
whatsapp.cloud.health-check.cron=${WA_CLOUD_HEALTH_CRON:0 */15 * * * *}
whatsapp.cloud.template-sync.cron=${WA_CLOUD_TEMPLATE_CRON:0 0 2 * * *}
order.followup.recovery-poll-ms=${ORDER_FOLLOWUP_POLL_MS:30000}
```
`AppConfig` (seed): `order.followup.delay.seconds = 5`.

---

## 9. Data Model (ringkas)

Detail DDL, index, constraint, migrasi, dan retensi ada di **[Database design](../tdd/whatsapp-cloud-api-database.md)**.

| Tabel | Jenis | Isi |
|---|---|---|
| `whatsapp_cloud_number` | baru | nomor Cloud + kredensial terenkripsi + status |
| `workspace` | ubah | + `whatsapp_provider`, `cloud_number_id` |
| `workspace_whatsapp_setting` | baru | delay follow-up override, budget, status alert |
| `whatsapp_meta_template` | baru | cache template Meta per nomor |
| `whatsapp_template_binding` | baru | purpose → template + mapping variabel per workspace |
| `order_followup_job` | baru | jadwal & status follow-up |
| `whatsapp_cloud_usage` | baru | ledger pemakaian/biaya |
| `whatsapp_cloud_rate` | baru | rate card |
| `whatsapp_webhook_event` | baru | dedupe webhook |
| `whatsapp_provider_audit` | baru | log switch provider & perubahan pengaturan |
| `contact` | ubah | + `bsuid`, `wa_username` |
| `conversation` | ubah | + `last_inbound_at`, `fep_expires_at` |
| `chat` | ubah | + `channel_provider`, `send_source`, `error_code`, `error_message`, `status_updated_at` |
| `app_config` | seed | `order.followup.delay.seconds` |

---

## 10. API Summary

| Method | Path | Role | FR |
|---|---|---|---|
| GET | `/whatsapp-cloud/webhook/{key}` | public | FR-17 |
| POST | `/whatsapp-cloud/webhook/{key}` | public + HMAC | FR-18 |
| GET | `/whatsapp-cloud` | OWNER | FR-5 |
| GET | `/whatsapp-cloud/{id}` | OWNER | FR-5 |
| GET | `/whatsapp-cloud/available` | OWNER | FR-5 |
| POST | `/whatsapp-cloud` | OWNER | FR-2 |
| PUT | `/whatsapp-cloud/{id}` | OWNER | FR-3 |
| POST | `/whatsapp-cloud/{id}/webhook/setup` | OWNER | FR-4 |
| POST | `/whatsapp-cloud/{id}/check` | OWNER | FR-7 |
| POST | `/whatsapp-cloud/delete` | OWNER | FR-6 |
| GET | `/whatsapp-cloud/{id}/templates` | OWNER | FR-25 |
| POST | `/whatsapp-cloud/{id}/templates/sync` | OWNER | FR-24 |
| GET/PUT | `/whatsapp-cloud/rates` | OWNER | FR-43 |
| GET | `/whatsapp-cloud/usage` | OWNER/ADMIN | FR-45 |
| GET | `/whatsapp-cloud/usage/export` | OWNER/ADMIN | FR-45 |
| GET | `/whatsapp-cloud/budgets` | OWNER | FR-49 |
| GET/PUT | `/master/followup-delay` | OWNER | FR-30 |
| GET | `/workspace/{id}/whatsapp-setting` | OWNER/ADMIN | FR-9 |
| PUT | `/workspace/{id}/whatsapp-setting/channel` | OWNER | FR-10 |
| PUT | `/workspace/{id}/whatsapp-setting/provider` | OWNER | FR-11 |
| PUT | `/workspace/{id}/whatsapp-setting/followup` | OWNER | FR-30 |
| PUT | `/workspace/{id}/whatsapp-setting/template-bindings` | OWNER | FR-40 |
| GET | `/workspace/{id}/whatsapp-setting/templates` | semua role workspace | FR-25 |
| GET | `/workspace/{id}/whatsapp-setting/template-variables` | OWNER | FR-40 |
| GET | `/workspace/{id}/whatsapp-setting/budget` | OWNER/ADMIN | FR-49 |
| PUT | `/workspace/{id}/whatsapp-setting/budget` | OWNER | FR-46 |
| POST | `/chat/send-template` | semua role | FR-26 |
| POST | `/order/{id}/followup/resend` | semua role | FR-42 |
| *(ubah)* | `POST /chat/send-message` | – | + `WINDOW_CLOSED` (FR-23) |
| *(ubah)* | conversation detail | – | + `provider`, `windowOpen`, `windowExpiresAt` (FR-23) |
| *(ubah)* | chat list item | – | + `status`, `errorCode`, `channelProvider`, `fromInactiveChannel` |
| *(ubah)* | order detail | – | + `followup` (FR-41) |
| *(ubah)* | `POST /order/create` response | – | + `orderCode` (FR-38) |
| *(ubah)* | workspace detail/list | – | + `whatsappProvider` (FR-15) |
| *(ubah)* | `POST /campaign` (blast) | – | + `BLAST_NOT_SUPPORTED_FOR_CLOUD` (FR-53) |

Semua endpoint memakai `RestResponse<T>`. Error bisnis dikembalikan sebagai `success=false`, `message` (Bahasa Indonesia), dan `data.code` (§12).

---

## 11. WebSocket Events

| Topic | `type` | Payload `data` |
|---|---|---|
| `/topic/chatroom/{conversationId}` | `MESSAGE_STATUS_UPDATED` | `{ chatId, status, errorCode, errorMessage }` |
| `/topic/workspace/{workspaceId}` | `WHATSAPP_PROVIDER_CHANGED` | `{ from, to, changedBy, changedAt }` |
| `/topic/workspace/{workspaceId}` | `WHATSAPP_CHANNEL_STATUS` | `{ provider, channelId, status, statusReason }` |
| `/topic/workspace/{workspaceId}` | `WHATSAPP_BUDGET_ALERT` | `{ level, spent, limit, pct, period }` |
| `/topic/workspace/{workspaceId}` | `WHATSAPP_TEMPLATE_BINDING_INVALID` | `{ purpose, templateName, templateStatus }` |
| `/topic/workspace/{workspaceId}` | `ORDER_FOLLOWUP_UPDATED` | `{ orderId, status, reason }` |

Topic `/topic/workspace/{id}` baru. Frontend men-subscribe-nya di layout dashboard.

---

## 12. Error Codes

| `data.code` | HTTP | Pesan |
|---|---|---|
| `CLOUD_TOKEN_INVALID` | 400 | Access token tidak valid atau kedaluwarsa |
| `CLOUD_PHONE_NOT_FOUND` | 400 | Phone Number ID tidak ditemukan |
| `CLOUD_PERMISSION_DENIED` | 400 | Token tidak punya akses ke nomor/WABA ini |
| `CLOUD_NUMBER_DUPLICATE` | 409 | Nomor sudah terdaftar |
| `NUMBER_REGISTERED_AS_GATEWAY` | 409 | Nomor masih terdaftar di WhatsApp Gateway, hapus dahulu |
| `CLOUD_NUMBER_IN_USE` | 409 | Nomor sedang digunakan oleh workspace {nama} |
| `ACTIVE_CHANNEL_CANNOT_BE_REMOVED` | 409 | Nomor provider aktif tidak bisa dilepas |
| `TARGET_CHANNEL_NOT_READY` | 400 | Nomor tujuan belum terpasang atau terputus |
| `SWITCH_BLOCKED` | 400 | Lengkapi pengaturan template sebelum beralih ke Cloud API |
| `WINDOW_CLOSED` | 409 | Sesi 24 jam sudah berakhir, gunakan template |
| `BUDGET_EXCEEDED` | 409 | Batas biaya WhatsApp workspace bulan ini sudah tercapai |
| `TEMPLATE_PARAM_MISMATCH` | 400 | Jumlah variabel template tidak sesuai |
| `TEMPLATE_NOT_APPROVED` | 400 | Template belum disetujui Meta |
| `FOLLOWUP_NOT_RESENDABLE` | 409 | Follow-up tidak dapat dikirim ulang pada status ini |
| `BLAST_NOT_SUPPORTED_FOR_CLOUD` | 400 | Blast untuk WhatsApp Cloud API belum tersedia |
| `CHANNEL_DISCONNECTED` | 409 | Nomor WhatsApp workspace terputus |
| `META_ERROR` | 502 | Gagal mengirim: {error_title} ({code}) |

---

## 13. Acceptance Criteria

**Nomor & switch**
- AC-1: Kredensial valid → `CONNECTED`, webhook terverifikasi otomatis, template tersinkron. Kredensial salah → error spesifik, tidak tersimpan.
- AC-2: Workspace A (gowa) & B (Cloud) berjalan bersamaan. Pesan masuk tampil di inbox yang benar.
- AC-3: Switch gowa → Cloud: balasan agent/bot berikutnya keluar via Cloud, histori utuh. Switch ditolak kalau binding belum lengkap.
- AC-4: Pesan ke nomor gowa setelah switch → tersimpan dengan badge, bot tidak membalas.

**Webhook**
- AC-5: Webhook yang sama dikirim 3x → 1 `Chat`, 1 balasan bot.
- AC-6: Signature dengan App Secret nomor lain → `401`.

**Follow-up & konfirmasi (kedua provider)**
- AC-7: Delay workspace 60 detik. Customer mengirim pesan order berkode dalam 20 detik → CONFIRMATION terkirim, follow-up `SKIPPED/CONFIRMED_VIA_CHAT`, customer hanya menerima 1 pesan.
- AC-8: Customer tidak chat → follow-up terkirim pada `due_at` ±2 detik. Cloud: template UTILITY (`SENT_TEMPLATE`). Gowa: teks.
- AC-9: Customer mengirim pesan biasa sebelum `due_at` → follow-up tetap terkirim. Cloud: teks gratis (`SENT_FREE`).
- AC-10: Pesan order dengan kode yang tidak ada → balasan "pesanan akan diproses" + escalate, tanpa exception.
- AC-11: Pesan order tanpa kode (format lama) → tetap dicocokkan via nama + produk.
- AC-12: Default global diubah dari 5 ke 10 detik → order baru memakai 10 detik. Workspace dengan override tetap memakai override-nya.
- AC-13: Restart saat job `PENDING` → terkirim oleh recovery poller, tanpa duplikat.

**Window & template**
- AC-14: Kirim teks > 24 jam setelah pesan terakhir customer → `WINDOW_CLOSED`, Meta tidak dipanggil. Kirim template → terkirim.
- AC-15: Gambar WebP terkirim via Cloud sebagai JPEG.
- AC-16: Status `read` → centang biru realtime. Status tidak pernah turun.

**Biaya & budget**
- AC-17: Limit Rp 10.000, rate UTILITY Rp 400 → template ke-26 diblokir (`BLOCKED_BUDGET` / `BUDGET_EXCEEDED`), sementara chat teks dalam window tetap terkirim.
- AC-18: 10 follow-up jatuh tempo bersamaan dengan sisa budget 3 pesan → tepat 3 terkirim.
- AC-19: Alert 80% dan 100% masing-masing sekali per bulan. Tanggal 1 bulan berikutnya pemakaian kembali 0.
- AC-20: Follow-up `BLOCKED_BUDGET` dikirim ulang setelah limit dinaikkan → terkirim, tercatat di `OrderHistory`.
- AC-21: Laporan usage = jumlah baris `CONFIRMED billable=true` × rate.

**Keamanan & regresi**
- AC-22: Token dicabut → nomor `DISCONNECTED/TOKEN_INVALID`, event diterima dashboard.
- AC-23: Semua alur gowa existing lulus regresi.

---

## 14. Risiko

| Risiko | Mitigasi |
|---|---|
| Delay 5 detik membuat hampir semua order Cloud menerima follow-up template berbayar sebelum customer sempat chat | Delay configurable per workspace (FR-30). Dashboard menampilkan perkiraan biaya dan rekomendasi delay lebih panjang untuk Cloud (PRD frontend) |
| Format pesan checkout berbeda dari asumsi | Ekstraksi kode di posisi mana pun (FR-37). Verifikasi di Fase 0 |
| Template binding tidak lagi APPROVED | Sinkron harian + event `WHATSAPP_TEMPLATE_BINDING_INVALID`. Follow-up `FAILED/TEMPLATE_NOT_SET` bisa dikirim ulang |
| Estimasi biaya ≠ tagihan Meta | Label "estimasi". Rate card dengan `effective_from` |
| Retry webhook Meta menyebabkan duplikat | Dedupe (FR-19) |
| Regresi gowa saat refactor | Fase 0 refactor tanpa perubahan perilaku + regresi |
