# Review Teknis: Integrasi WhatsApp via Everpro Chat Open API (Provider Ketiga per Workspace)

| Field | Value |
|---|---|
| Topik | Kelayakan integrasi Everpro Chat Open API berdampingan dengan gateway gowa (dan rencana Cloud API) |
| Requirement | Everpro **tidak menggantikan** gowa. Setiap workspace bisa **switch** gowa ⇄ Everpro |
| Status | Analisis. **Belum ada perubahan kode** |
| Referensi | `docs/EverproIntegration/everpro-chat-api.md`, `docs/EverproIntegration/[UG] Open API.pdf`, `docs/prd/whatsapp-cloud-api-provider.md`, `docs/WhatsappCloudAPI/integration-review.md` |
| Tanggal | 2026-12-01 |

> Nomor baris mengacu pada working tree per 2026-12-01.

---

## 1. Kesimpulan

**Feasible.** Everpro bisa ditambahkan sebagai provider ketiga yang dipilih per workspace, tanpa mengubah perilaku workspace gowa.

Hal yang paling menentukan desain:

1. **Everpro adalah lapisan di atas WhatsApp Business Platform (Meta) resmi**, bukan gateway seperti gowa. Semua aturan Cloud API berlaku: sesi 24 jam, pesan di luar sesi wajib template yang disetujui Meta, template berbayar (dipotong dari WhatsApp Credit Everpro). Secara perilaku, Everpro jauh lebih mirip **Cloud API** daripada gowa.
2. **Kode saat ini terkunci ke gowa.** `WhatsappClientHelper` dipanggil langsung dari `ChatService`, `OrderEventListener`, dan `BlastSenderService`. Webhook hanya memahami `WebhookEnvelopeV2`. Belum ada abstraksi provider (dicek: tidak ada `WhatsappProvider`/`whatsapp_provider` di `src`).
3. **Sebagian besar desain di PRD Cloud API bisa dipakai ulang**: abstraksi provider (FR-16), `InboundMessage` (FR-20), window 24 jam (FR-23), binding template (FR-40), follow-up job tertunda (FR-30–FR-35), dan pesan dari channel tidak aktif (FR-14). Everpro cukup menjadi implementasi `WhatsappProvider` ketiga.

**Rekomendasi:** jangan membangun Everpro sebagai jalur terpisah. Bangun Fase 0 (abstraksi provider) satu kali, lalu tambahkan `EverproProvider` di atasnya. Kalau rencana Cloud API langsung ke Meta dibatalkan, Everpro bisa menggantikan posisinya di roadmap yang sama dengan perubahan kecil.

---

## 2. Kondisi Kode Saat Ini (titik yang terdampak)

| Area | Lokasi | Kopling ke gowa |
|---|---|---|
| Kirim pesan agent & bot | `service/chat/ChatService.java:167-185` (`sendToProvider`) | Memanggil `client.sendMessage/sendImage/...` dengan `deviceId`. Sukses dicek dengan `"SUCCESS".equals(response.getCode())` (`:112`) |
| Konteks kirim | `service/chat/ChatMessagePersister.java:48-58` → `ChatSendContext` | `deviceId = workspace.getWaba().getId()` |
| Bot | `service/chat/bot/BotService.java:53-123` | Lewat `chatService.messageHandler`, jadi otomatis ikut provider kalau `ChatService` sudah diabstraksi |
| Follow-up / konfirmasi order | `service/order/OrderEventListener.java:75-79` | `workspace.getWaba()` + `client.sendMessage` langsung |
| Blast | `service/blast/BlastSenderService.java:37-42` | `client.sendImage/sendMessage` langsung, teks bebas |
| Webhook masuk | `controller/WhatsappController.java:30` → `WhatsappService.processWebhook2` → `WhatsappMessageHandler.handleMessagePayload` | DTO `WebhookEnvelopeV2`. Tenant dicari via nomor device (`WhatsappMessageHandler.java:59`) lalu `findByWabaId` |
| Media masuk | `WhatsappMessageHandler.saveMedia` | URL dibentuk dari `whatsapp.multidevice.api.url + path`. Penyimpanan ke MinIO via `MediaHelper.saveMediaFromUrl` (`util/MediaHelper.java:83`) bisa dipakai ulang |
| Status blast | `controller/BlastWebhookController.java` → `BlastStatusService.applyDeliveryStatus(messageId, status, ts)` (`:70`) | Bisa dipakai ulang untuk status template Everpro |
| Workspace | `entity/Workspace.java` | Hanya `waba_id` (FK ke `whatsapp_business_api`) |
| Security | `configuration/SecurityConfig.java:41-60` | Perlu `permitAll` untuk path webhook Everpro |

---

## 3. Pemetaan Kemampuan gowa → Everpro

| Kebutuhan platform | gowa (sekarang) | Everpro | Catatan |
|---|---|---|---|
| Registrasi nomor | `POST /devices` + pair code | **Tidak ada API.** Nomor didaftarkan di dashboard Everpro. API hanya `GET /chat/v1/device/list` | Modul kita cukup menyimpan kredensial akun lalu memilih device dari list |
| Auth | Basic auth global + `X-Device-Id` | `client_key` + `client_secret` → Bearer token 24 jam | Token di-cache per akun Everpro, refresh sebelum habis, retry sekali saat `401` |
| Kirim teks | `/send/message` | `POST /chat/v1/message/reply/send` `type=text` | **Hanya dalam sesi 24 jam** |
| Kirim gambar/video/audio/dokumen | multipart dengan URL | `reply/send` dengan `url` | Bentuknya mirip gowa (kirim URL MinIO). Batas: image 5 MB, video/audio 16 MB, dokumen 100 MB. WebP termasuk ekstensi yang diterima (perlu diuji, lihat §8) |
| Reply/quote | `reply_message_id` | `quoted_message_id` | ID memakai `message_id` Everpro |
| Kirim di luar sesi 24 jam | Bebas | **Wajib** `POST /chat/v1/message/template/send` dengan `template_key` | Berbayar (WhatsApp Credit) |
| Pesan masuk | webhook `WebhookEnvelopeV2` | callback `inbound_message` | Payload terenkripsi AES-256-GCM, signature HMAC |
| Media masuk | path di server gowa | `media_url` + `filename` di callback | Bisa langsung ke `MediaHelper.saveMediaFromUrl`. Masa berlaku/akses URL belum jelas |
| Nama kontak | `fromName` di payload | **Tidak ada di `inbound_message`.** Ada di `GET /chat/v1/room/{id}` (`customer_name`) | Panggil room detail sekali saat kontak baru dibuat |
| Status terkirim/dibaca | Tidak andal | Template: `broadcast_delivery_status`. Pesan agent/owner: `system_event/message_delivery_status` | Pesan yang dikirim lewat API (`reply/send`) **belum pasti** mendapat callback status (lihat §8) |
| Read receipt / typing | – | Tidak ada di API | No-op, sama seperti gowa |
| Tombol interaktif / WhatsApp Flow | – | Ada (`interactive/send`) | Peluang fitur tambahan, di luar scope awal |
| Blast | Teks bebas + gambar | Template saja (sesuai fungsi utama Open API di user guide) | Blast gowa tidak bisa dipakai apa adanya |
| Edit/hapus/reaksi | Ada event (sebagian diabaikan) | Tidak ada | Tidak masalah, di kode sekarang juga diabaikan |

---

## 4. Desain yang Diusulkan

### 4.1 Model data

Satu akun Everpro bisa punya banyak device (nomor). Callback URL, `callback_key`, dan `encryption_key` diatur **per akun** di dashboard Everpro. Karena itu dibutuhkan dua level entitas:

```
everpro_account (1) ──< everpro_device (N) ──(0..1)── workspace
```

| Tabel | Jenis | Isi utama |
|---|---|---|
| `everpro_account` | baru | `label`, `base_url` (sandbox/prod), `client_key`, `client_secret` (enkripsi), `callback_key` (enkripsi), `encryption_key` (enkripsi), `webhook_key` (acak, untuk URL), `status`, `last_token_at` |
| `everpro_device` | baru | `id_account`, `device_key`, `phone_number` (`628…`), `device_name`, `is_active`, `status`, `last_synced_at` |
| `everpro_template` | baru | Cache hasil `GET /chat/v1/message/template`: `template_key`, `name`, `language`, `category`, `status`, jumlah parameter header/body/button, `id_device` |
| `workspace` | ubah | + `whatsapp_provider` (`GOWA` \| `CLOUD_API` \| `EVERPRO`, default `GOWA`), + `everpro_device_id` (unik) |
| `conversation` | ubah | + `last_inbound_at` (window 24 jam), + `external_room_id` (room Everpro) |
| `contact` | ubah | + `bsuid` (Everpro juga mengirim `customer_bsuid`) |
| `chat` | ubah | + `channel_provider`, `error_code`, `error_message` |
| `whatsapp_webhook_event` | baru/bersama | Dedupe callback memakai `id` event Everpro |

Kolom `workspace`, `conversation`, `contact`, `chat`, dan tabel dedupe **sama** dengan yang direncanakan di `docs/tdd/whatsapp-cloud-api-database.md`. Kalau dikerjakan bersamaan, cukup tambah nilai enum `EVERPRO` dan kolom `everpro_device_id`.

> Alternatif yang lebih generik: tabel `workspace_whatsapp_channel (id_workspace, provider, channel_id)` menggantikan kolom per provider (`waba_id`, `cloud_number_id`, `everpro_device_id`). Lebih rapi untuk provider ke-4 dan seterusnya, tetapi mengubah banyak query yang memakai `waba_id`. Untuk tiga provider, kolom per provider masih wajar.

### 4.2 Arsitektur

```
Dashboard ──► workspace.whatsapp_provider ─┬─ GOWA      → waba_id           → WhatsappBusinessApi (tidak berubah)
                                           ├─ CLOUD_API → cloud_number_id   → WhatsappCloudNumber (rencana PRD Cloud)
                                           └─ EVERPRO   → everpro_device_id → EverproDevice → EverproAccount

Outbound:  ChatService / Bot / FollowupJob / Template manual
             → WhatsappMessagingService (window check, template fallback)
             → WhatsappProviderRouter.forWorkspace(id)
                 ├─ GowaProvider     → WhatsappClientHelper (existing)
                 ├─ CloudApiProvider → CloudApiClient
                 └─ EverproProvider  → EverproClient (token cache per akun)

Inbound:   POST /whatsapp/webhook                      → GowaWebhookAdapter    ─┐
           POST /whatsapp-everpro/webhook/{webhookKey} → EverproWebhookAdapter ─┴► InboundMessage → WhatsappMessageHandler
                                                                                    → Contact/Conversation/Chat → Bot / WebSocket
```

Package (mengikuti layering yang ada):

```
controller/          EverproAccountController, EverproWebhookController
entity/              EverproAccount, EverproDevice, EverproTemplate
model/everpro/       DTO request/response Everpro, envelope, callback event
service/everpro/     EverproClient, EverproTokenManager, EverproAccountService,
                     EverproWebhookService, EverproCallbackCrypto, EverproTemplateService
service/chat/provider/  WhatsappProvider, GowaProvider, EverproProvider, WhatsappProviderRouter,
                        WhatsappMessagingService, InboundMessage, SendResult
```

### 4.3 Kemampuan provider, bukan pengecekan nama provider

Aturan window dan template sebaiknya tidak ditulis sebagai `if (provider == CLOUD_API)`, karena Everpro butuh aturan yang sama. Usulan di interface:

```java
interface WhatsappProvider {
    ProviderType type();
    boolean requiresSessionWindow();   // GOWA=false, CLOUD_API=true, EVERPRO=true
    SendResult sendText(SendTarget t, String text, String quotedMessageId);
    SendResult sendMedia(SendTarget t, ChatType type, String url, String caption, String filename);
    SendResult sendTemplate(SendTarget t, TemplateRef tpl, TemplateParams params);
    ChannelHealth checkHealth(Long workspaceId);
}
```

`WhatsappMessagingService` memakai `requiresSessionWindow()` untuk window check (FR-23 PRD Cloud) dan fallback template (FR-33/FR-35). Dengan begitu alur follow-up/konfirmasi yang sudah dirancang untuk Cloud langsung berlaku untuk Everpro.

### 4.4 Outbound

- **Teks/media dalam sesi:** `reply/send` dengan `device_phone_number` + `customer_phone_number` (atau `customer_bsuid`). `room_id` dipakai kalau sudah tersimpan di conversation.
- **Idempotensi:** `X-Request-Id` = id `Chat` yang dibuat sebelum kirim. Retry memakai id yang sama sehingga tidak terkirim dua kali.
- **Simpan** `message_id` Everpro ke `chat.message_id`, dan `room_id` ke `conversation.external_room_id`.
- **Template:** `template/send` dengan `body_params` berbentuk map `{"1": "...", "2": "..."}` (beda dari Cloud API yang berbentuk array). Simpan `message_status_id` ke `chat.message_id` agar cocok dengan `broadcast_delivery_status`.
- **Error:** `400` sesi tidak aktif → `WINDOW_CLOSED`. `401` → ambil token baru, ulangi sekali. `404` device → channel `DISCONNECTED`. `429`/`5xx` → retry backoff. Respons `template/send` mungkin tidak memakai envelope standar, jadi parser harus menerima kedua bentuk.
- **Rate limit 1000 request/menit per IP** berlaku untuk **seluruh** server kita, bukan per workspace. Untuk chat biasa cukup, tetapi blast Everpro nanti butuh throttle global.

### 4.5 Inbound (callback)

Callback URL di-set **manual** oleh owner di dashboard Everpro (tidak ada API). Sistem menampilkan URL `{app.public-base-url}/whatsapp-everpro/webhook/{webhookKey}` di detail akun untuk disalin.

Urutan pemrosesan:

1. Controller menerima **raw body** (`byte[]`/`String`), bukan DTO. Signature dihitung dari body mentah.
2. Cari akun dari `webhookKey` (`404` kalau tidak ada).
3. Validasi `x-everpro-signature` = `hex(HMAC_SHA256(raw_body, callback_key))`, constant-time. Gagal → `401`.
4. Dedupe dengan `id` event. Duplikat → langsung `200`.
5. Balas `200` secepatnya. Proses `@Async`.
6. Dekripsi `encrypted_data` (AES-256-GCM, key = `SHA256(encryption_key)`, nonce 12 byte di depan, tag 16 byte di belakang). Fallback ke `data` plain selama masa transisi.
7. Tenant: `device_phone_number` → `everpro_device` (di akun ini) → workspace dengan `everpro_device_id` tersebut. Tidak ada → log dan abaikan.

Pemetaan event:

| Event | Aksi |
|---|---|
| `inbound_message` | → `InboundMessage` → `WhatsappMessageHandler` (alur kontak/conversation/chat/bot yang sama dengan gowa). Update `conversation.last_inbound_at` |
| `broadcast_delivery_status` | Update `chat.status` via `message_status_id` (monoton: SENT < DELIVERED < READ, FAILED menang). Kalau milik blast, teruskan ke `BlastStatusService.applyDeliveryStatus` |
| `system_event` / `message_delivery_status` | Update `chat.status` via `message_id` |
| `agent_replies` | Pesan yang dikirim agent dari **dashboard Everpro**. Simpan sebagai `Chat` keluar kalau `message_id` belum ada, supaya histori di platform kita lengkap. **Wajib dedupe by `message_id`**, karena pesan yang kita kirim lewat API kemungkinan juga muncul di event ini |
| `first_inbound_message`, `first_reply_by_agent`, `conversation_closed`, `system_event/agent_assignment` | Abaikan di fase awal (cukup dinonaktifkan di toggle dashboard Everpro) |

Pemetaan `message_content_type` → `ChatType`:

| Everpro | ChatType | Catatan |
|---|---|---|
| `text` | TEXT | `text_content` |
| `image`, `sticker` | IMAGE | unduh `media_url` ke MinIO |
| `video` | VIDEO | |
| `audio` | AUDIO | |
| `document` | DOCUMENT | simpan `filename` |
| `button`, `interactive` | TEXT | `reply_data.title`, atau ringkasan `flow_result` |
| `location`, `contacts` | TEXT | teks ringkas |

Kontak baru: nama diambil dari `GET /chat/v1/room/{room_id}` (`customer_name`). Kalau gagal, pakai nomor seperti perilaku sekarang.

### 4.6 Switch provider

Sama dengan FR-10–FR-14 PRD Cloud, dengan nilai `EVERPRO`:

- Workspace boleh memasang nomor gowa dan device Everpro bersamaan. Switch hanya mengganti `whatsapp_provider`.
- Validasi sebelum switch ke `EVERPRO`: device terpasang, `is_active = true`, token akun valid, dan binding template follow-up/konfirmasi (`FOLLOWUP-COD`, `FOLLOWUP-TRANSFER`, `CONFIRMATION-COD`, `CONFIRMATION-TRANSFER`) mengarah ke template `APPROVED`.
- Pesan yang masuk ke channel tidak aktif tetap disimpan dengan penanda, tetapi bot tidak membalas.
- **Nomor yang sama tidak bisa aktif di gowa dan Everpro sekaligus.** Nomor yang dipakai di WhatsApp Business Platform tidak bisa login di WhatsApp Web/gowa. Migrasi nomor = lepas dari gowa, daftarkan di Everpro (proses di sisi Everpro/Meta), lalu switch. Kalau memakai nomor baru, customer lama harus diberi tahu nomor baru.

---

## 5. Dampak Bisnis yang Perlu Disadari

1. **Follow-up order jadi berbayar.** Di gowa, follow-up dikirim sebagai teks bebas ke nomor customer yang belum pernah chat. Di Everpro, customer baru belum punya sesi 24 jam, jadi follow-up **harus** template Meta dan memotong WhatsApp Credit. Ini sama persis dengan risiko di PRD Cloud (§14). Delay follow-up (FR-30) dan pembatalan saat customer konfirmasi via chat (FR-34) mengurangi jumlah template berbayar.
2. **Agent tidak bisa membalas chat lama (> 24 jam) dengan teks bebas.** Harus ada fitur "kirim template dari inbox" (FR-26 PRD Cloud) untuk workspace Everpro.
3. **Blast gowa tidak bisa dipindah apa adanya.** Blast Everpro harus berbasis template (MARKETING) dengan parameter. Perlu PRD terpisah, sama seperti Fase 5 Cloud.
4. **Dua inbox.** Everpro punya dashboard chat sendiri (room, divisi, agent, kemungkinan AI agent). Kalau auto-reply/AI agent Everpro aktif, customer bisa menerima balasan ganda dari bot kita dan bot Everpro. Untuk workspace Everpro, auto-reply di sisi Everpro harus dimatikan, dan agent sebaiknya bekerja di satu inbox saja (inbox platform kita).
5. **Biaya ada di Everpro (prepaid credit).** Saldo kredit membatasi biaya secara alami, tetapi kredit **per akun Everpro**. Kalau satu akun dipakai banyak workspace, pemakaian per workspace harus dicatat di sisi kita (jumlah template terkirim per workspace × tarif). Callback Everpro tidak membawa info `pricing` seperti webhook Meta, jadi ledger budget di PRD Cloud (FR-43–FR-50) hanya bisa berupa estimasi berbasis hitungan template.

---

## 6. Perbandingan Singkat: Everpro vs Cloud API Langsung

| Aspek | Cloud API langsung (rencana PRD) | Everpro |
|---|---|---|
| Onboarding nomor & verifikasi Meta | Kita kelola sendiri | Dikelola Everpro |
| Kredensial | Per nomor (token, app secret) | Per akun (client key/secret, callback key, encryption key) |
| Setup webhook | Otomatis via Graph API | Manual di dashboard Everpro |
| Media keluar | Upload ke Meta lalu kirim `id`, konversi WebP → JPEG | Kirim URL (mirip gowa) |
| Media masuk | Download via media id + token | `media_url` langsung |
| Status & pricing | Lengkap di webhook (`statuses`, `pricing`) | Status template ada, status pesan API belum pasti, tanpa pricing |
| Penagihan | Meta (kartu/kredit line) | WhatsApp Credit Everpro |
| Dependensi tambahan | – | Uptime & perubahan API Everpro, whitelist akun |
| Fitur tambahan | – | Dashboard agent, divisi, WhatsApp Flow |

Kalau klien sudah memakai Everpro (nomor dan kredit sudah ada di sana), Everpro lebih cepat jalan. Cloud API langsung memberi kontrol dan data biaya yang lebih lengkap.

---

## 7. Rencana Bertahap & Estimasi (Backend)

| Fase | Isi | Estimasi BE |
|---|---|---|
| **0. Fondasi provider** (dipakai bersama dengan Cloud API) | `WhatsappProvider` + `GowaProvider` (membungkus `WhatsappClientHelper` tanpa ubah perilaku), `WhatsappProviderRouter`, `WhatsappMessagingService`, `InboundMessage` + refactor `WhatsappMessageHandler`, kolom `workspace.whatsapp_provider`, `SendResult`. Regresi gowa | 5–7 hari (sudah termasuk di Fase 0 rencana Cloud) |
| **1. Everpro inti** | `everpro_account`/`everpro_device`, `EverproClient` + token cache, CRUD akun + sync device, webhook (raw body, HMAC, AES-GCM, dedupe), `inbound_message` → inbox + bot, `reply/send` teks & media, switch via endpoint internal. Pilot 1 workspace | 6–8 hari |
| **2. Window & template** | `last_inbound_at`, `WINDOW_CLOSED`, sync template Everpro, binding template, follow-up/konfirmasi via template, kirim template dari inbox, status via callback, validasi & UI switch | 5–7 hari (lebih cepat kalau Fase 2 Cloud sudah ada; logikanya dipakai bersama) |
| **3. Pencatatan pemakaian** | Hitung template per workspace, laporan sederhana, peringatan saat `insufficient credit` | 2–3 hari |
| **4. Blast Everpro** (opsional) | Blast berbasis template, throttle global 1000 req/menit, status dari `broadcast_delivery_status` | PRD terpisah |

Total sampai Everpro bisa dipakai produksi (Fase 0–2): **±16–22 hari BE** kalau dikerjakan sendiri, atau **±11–15 hari** tambahan kalau Fase 0–2 Cloud API sudah selesai. Frontend: menu akun Everpro, pemilihan device di workspace, pilihan provider, banner window tertutup dan kirim template (sebagian besar sama dengan PRD frontend Cloud).

---

## 8. Pertanyaan Terbuka (perlu dijawab sebelum PRD final)

**Ke stakeholder:**

| # | Pertanyaan | Dampak |
|---|---|---|
| Q1 | Satu akun Everpro milik platform untuk semua workspace, atau tiap klien punya akun Everpro sendiri? | Menentukan siapa yang mengisi kredensial dan apakah perlu pencatatan biaya per workspace. Desain §4.1 mendukung keduanya |
| Q2 | Apakah Everpro mendampingi Cloud API langsung (tiga provider), atau menggantikan rencana Cloud API? | Lingkup Fase 0–2 dan apakah tabel Cloud tetap dibuat |
| Q3 | Apakah agent tetap bekerja di inbox platform, atau sebagian di dashboard Everpro? | Perlu tidaknya sinkron `agent_replies` dan `conversation_closed` |
| Q4 | Apakah follow-up order berbayar (template) untuk workspace Everpro bisa diterima? | Lihat §5 poin 1 |

**Ke Everpro (teknis):**

| # | Pertanyaan |
|---|---|
| E1 | Base URL production dan akses sandbox. Apakah akun kita sudah di-whitelist untuk API / App Integration? |
| E2 | Pesan yang dikirim lewat `reply/send` dan `interactive/send` (dari API) apakah memicu callback status (`message_delivery_status`)? Dokumen hanya menyebut pesan dari agent/supervisor/owner |
| E3 | Apakah pesan yang dikirim lewat API juga muncul di callback `agent_replies`? (risiko duplikat chat, perlu dedupe) |
| E4 | `media_url` di callback: publik atau butuh token? Berapa lama berlaku? |
| E5 | Apakah gambar WebP dan URL `http://` (MinIO saat ini `http://103.13.206.34:9000`) diterima dan diteruskan dengan benar ke Meta? Meta sendiri tidak menerima WebP sebagai image |
| E6 | Apakah respons `template/send` dibungkus envelope standar atau tidak? |
| E7 | Bisakah auto-reply / AI agent Everpro dimatikan per device? |
| E8 | Apakah template terikat ke device tertentu atau berlaku untuk semua device dalam akun? |
| E9 | Format pesan error saat sesi 24 jam tidak aktif (untuk dipetakan ke `WINDOW_CLOSED`) dan saat kredit habis |

---

## 9. Risiko

| Risiko | Mitigasi |
|---|---|
| Refactor provider merusak alur gowa | Fase 0 tanpa perubahan perilaku, `GowaProvider` hanya membungkus kode lama, regresi chat/bot/follow-up/blast |
| Callback diulang Everpro → chat/bot ganda | Dedupe `id` event + cek `message_id` sebelum insert chat |
| Kunci callback/enkripsi bocor | Simpan terenkripsi (pola `SecretCrypto` di PRD Cloud), tidak pernah dikembalikan di response/log |
| Field `data` plain dihapus Everpro | Implementasi dekripsi `encrypted_data` dari awal |
| Token kedaluwarsa saat traffic | Refresh proaktif (mis. 1 jam sebelum habis) + retry sekali saat `401`, dengan lock per akun agar tidak banyak request token bersamaan |
| Rate limit dibagi semua workspace | Throttle global di `EverproClient`, terutama untuk blast |
| Balasan ganda dari bot Everpro dan bot kita | Matikan auto-reply Everpro (E7), dokumentasikan di SOP onboarding |
| Kredit Everpro habis | Tangkap `reason = insufficient credit`, tandai follow-up `FAILED` dan bisa dikirim ulang (FR-42), kirim notifikasi ke workspace |
| Ketergantungan pada API pihak ketiga yang masih berubah (mis. `nfm_reply` → `flow_result`) | Parser toleran terhadap field yang tidak dikenal, log payload yang gagal dipetakan |
