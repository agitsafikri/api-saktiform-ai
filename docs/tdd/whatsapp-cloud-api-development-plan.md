# Development Plan: WhatsApp Cloud API Module & Provider Switch

| Field | Value |
|---|---|
| PRD | [Backend](../prd/whatsapp-cloud-api-provider.md) · [Frontend](../prd/whatsapp-cloud-api-provider-frontend.md) |
| Database | [Database design](./whatsapp-cloud-api-database.md) |
| Review | [Integration review](../WhatsappCloudAPI/integration-review.md) |
| Last updated | 2026-11-26 |

---

## 1. Ringkasan Fase

| Fase | Nama | Tujuan | BE | FE | Rilis ke produksi? |
|---|---|---|---|---|---|
| **0** | Fondasi & perbaikan alur order | Refactor provider layer (tanpa ubah perilaku), follow-up delay configurable + batal via konfirmasi, pencocokan kode order, fix bug `getConfirmOrder` | 6–8 hari | 2–3 hari | ✅ Ya (berlaku untuk gowa, nilai langsung) |
| **1** | Modul Cloud API inti | Registrasi nomor, webhook per nomor, inbound/outbound chat & bot, dedupe, health check | 8–10 hari | 4–5 hari | ✅ Ya, di belakang feature flag (pilot internal) |
| **2** | Switch provider, window & template | Pengaturan WhatsApp workspace, switch, window 24 jam, sinkron & binding template, follow-up/konfirmasi via template, kirim template dari inbox, status centang | 7–9 hari | 6–8 hari | ✅ **Go-live Cloud** (bersama Fase 3) |
| **3** | Biaya & budget | Rate card, usage ledger, budget check, alert, kirim ulang follow-up, laporan & export | 5–7 hari | 5–6 hari | ✅ **Go-live Cloud** |
| **4** | Penyempurnaan UX | Read receipt & typing, webhook template/quality/account, reaction, housekeeping | 3–4 hari | 2 hari | ✅ |
| **5** | Blast Cloud API *(opsional, PRD terpisah)* | Blast via template marketing, throttle tier, opt-out | 6–8 hari | 4–5 hari | ✅ |

**Total sampai go-live Cloud (Fase 0–3):** BE ±26–34 hari, FE ±17–22 hari (FE bisa paralel mulai Fase 1). Belum termasuk QA end-to-end ±5 hari.

```
Minggu:   1    2    3    4    5    6    7    8
BE  F0 ████████
BE  F1          ██████████
BE  F2                    █████████
BE  F3                              ███████
FE  F0     ███
FE  F1             █████
FE  F2                      ████████
FE  F3                               ███████
QA                                  ██████████  (regresi gowa + E2E Cloud)
Go-live Cloud ─────────────────────────────────▲ (akhir minggu 8)
```

**Prinsip:**
- Setiap fase bisa dirilis dan di-rollback sendiri.
- Perubahan DB selalu additive.
- Modul Cloud tersembunyi di balik `whatsapp.cloud.enabled` sampai go-live.
- Workspace gowa tidak terdampak kecuali perbaikan alur order Fase 0, yang memang diinginkan.

---

## 2. Fase 0: Fondasi & Perbaikan Alur Order

**Tujuan:** menyiapkan arsitektur provider tanpa mengubah perilaku, dan mewujudkan perilaku follow-up yang diharapkan (D4, D7, D9, D10) untuk workspace gowa yang sudah berjalan.

### 2.0 Verifikasi awal (hari 1)
- [ ] Ambil contoh **pesan order aktual dari aplikasi checkout** (dengan kode order) dari chat produksi. Tetapkan regex `ORDER_PATTERN` + ekstraksi kode (FR-37) berdasarkan teks nyata.
- [ ] Cek apakah aplikasi checkout memakai `message` dari `POST /order/create` atau membentuk pesan sendiri. Tentukan apakah FR-38 (backend menghasilkan pesan berkode) perlu diubah di checkout.
- [ ] Cek jumlah pesan order produksi yang gagal cocok (log exception `IndexOutOfBounds` di `getConfirmOrder`) sebagai baseline.

### 2.1 Backend
| # | Pekerjaan | FR |
|---|---|---|
| B0-1 | Package `service/chat/provider/`: `WhatsappProvider`, `GowaProvider` (membungkus `WhatsappClientHelper`), `WhatsappProviderRouter` (sementara selalu GOWA), `SendResult`, `WhatsappMessagingService` | FR-16 |
| B0-2 | Refactor `ChatService.sendToProvider`, `OrderEventListener.autoFollowup`, `BlastSenderService.processJob` ke `WhatsappMessagingService`. `ChatSendContext`: `provider` + `channelId` | FR-16 |
| B0-3 | `InboundMessage` kanonik + `GowaWebhookAdapter`. `WhatsappMessageHandler` menerima `InboundMessage`. Isi `conversation.last_inbound_at` | FR-20, FR-20e |
| B0-4 | Entity & tabel: `order_followup_job`, `workspace_whatsapp_setting` (kolom delay saja dulu), kolom `conversation.last_inbound_at`, `chat.send_source`, `chat.channel_provider`. Seed `order.followup.delay.seconds=5` | DB §3.2, §3.5, §7 |
| B0-5 | `OrderFollowupService` + `OrderFollowupScheduler` (in-memory scheduler + recovery poller, `FOR UPDATE SKIP LOCKED`). `OrderEventListener` membuat job untuk `FOLLOWUP-*`, `CONFIRMATION-*` tetap langsung | FR-31, FR-32, FR-33 (cabang GOWA) |
| B0-6 | Endpoint `GET/PUT /master/followup-delay`, `GET /workspace/{id}/whatsapp-setting` (subset: followup), `PUT …/followup` | FR-30 |
| B0-7 | Fix `getConfirmOrder` (`Optional`, tanpa `.get(0)`), hapus cabang mati, pencocokan **kode order** + fallback nama/produk, index `order_code` | FR-36, FR-37 |
| B0-8 | Pembatalan job di `orderConfirmation` (`SKIPPED/CONFIRMED_VIA_CHAT`) | FR-34 |
| B0-9 | `confirmationMessage` + `OrderCreatedResponse.orderCode` (sesuai hasil verifikasi 2.0) | FR-38 |
| B0-10 | Status follow-up di detail order + `POST /order/{id}/followup/resend` (untuk `FAILED`) | FR-41, FR-42 |
| B0-11 | Role check OWNER untuk endpoint pengaturan baru | §5 |

### 2.2 Frontend
| # | Pekerjaan |
|---|---|
| F0-1 | Pengaturan → kartu/tab "Pengaturan Umum WhatsApp" (sementara di halaman WhatsApp Business): delay default global |
| F0-2 | Detail workspace → tab **WhatsApp** (versi awal): section **Follow-up Order** (ikut global / khusus) |
| F0-3 | Detail order → section **Follow-up WhatsApp** + tombol Kirim Ulang (status `FAILED`) |

### 2.3 Testing & Definition of Done
- Unit: `GowaProvider` memetakan respons gowa ke `SendResult` dengan benar. Ekstraksi kode order (format baru, lama, tanpa kode, kode di tengah kalimat). State machine job.
- Integration (Testcontainers PostgreSQL): job dibuat → terkirim di `due_at`. Konfirmasi sebelum due → `SKIPPED`. Restart → recovery poller. Dua instance → tidak dobel.
- Regresi manual gowa: chat agent (teks, multi-image, dokumen, reply), bot, blast, follow-up, konfirmasi.
- **DoD:** customer yang mengirim pesan order sebelum delay habis hanya menerima pesan konfirmasi. Pesan order yang tidak cocok mendapat balasan + eskalasi. Delay bisa diubah dari dashboard.

### 2.4 Rilis & Rollback
- Deploy aplikasi, lalu jalankan bagian skrip SQL yang relevan (index `order_code`, partial index job).
- Rollback: deploy versi sebelumnya. Tabel baru diabaikan. Job `PENDING` yang tertinggal tidak dikirim oleh versi lama, jadi jalankan skrip darurat "kirim langsung" atau set delay 0 sebelum rollback.

---

## 3. Fase 1: Modul Cloud API Inti

**Tujuan:** nomor Cloud bisa didaftarkan, menerima & membalas chat (agent dan bot) secara end-to-end di workspace pilot. Switch masih lewat SQL/endpoint internal; UI switch ada di Fase 2.

### 3.1 Backend
| # | Pekerjaan | FR |
|---|---|---|
| B1-1 | Entity/tabel `whatsapp_cloud_number`, `whatsapp_webhook_event`, `whatsapp_provider_audit`. Kolom `workspace.whatsapp_provider`, `workspace.cloud_number_id`, `contact.bsuid`, `contact.wa_username`, `chat.error_*` | DB §3.1, §3.8, §3.9, §4 |
| B1-2 | `SecretCrypto` (AES-256-GCM), config `whatsapp.cloud.*`, feature flag | NFR-3, NFR-11 |
| B1-3 | `CloudApiClient` (RestTemplate, timeout, parsing `GraphAPIError`, retry transient) | FR-27 |
| B1-4 | `WhatsappCloudNumberService` + controller: registrasi (validasi Meta), update, list/detail/available, hapus, health check + scheduler, setup webhook (`subscribed_apps` + `override_callback_uri`) | FR-1 … FR-7 |
| B1-5 | `WhatsappCloudWebhookController`: GET verify, POST + HMAC per nomor + `@Async`. `SecurityConfig` permitAll `/whatsapp-cloud/webhook/**` | FR-17, FR-18 |
| B1-6 | Dedupe + housekeeping job | FR-19 |
| B1-7 | `CloudWebhookAdapter` → `InboundMessage` (semua tipe §FR-20), kontak BSUID, unduh media (sha256), system events | FR-20 |
| B1-8 | `CloudApiProvider`: text, media (upload + **konversi JPEG**), reply, `recipient` BSUID | FR-22 |
| B1-9 | Router membaca `workspace.whatsapp_provider`. Pesan dari channel tidak aktif (FR-14) | FR-13, FR-14 |
| B1-10 | Update status pesan (monotonic) + event `MESSAGE_STATUS_UPDATED` | FR-21 |
| B1-11 | Blok blast untuk workspace Cloud | FR-53 |
| B1-12 | `whatsappProvider` di workspace list/detail & payload login `workspaces[]` | FR-15 |

### 3.2 Frontend
| # | Pekerjaan |
|---|---|
| F1-1 | Kartu Pengaturan **WhatsApp Cloud API** + rename kartu lama ke **WhatsApp Gateway** |
| F1-2 | `/pengaturan/whatsapp-cloud`: list, form tambah/edit (secret handling), detail (info + webhook card + copy), cek status, setup ulang webhook, hapus. Tab Pengaturan Umum (pindahan F0-1) |
| F1-3 | `whatsappCloudStore`, types, feature-flag handling |
| F1-4 | Inbox: `ProviderBadge`, `MessageStatusTicks` + handler `MESSAGE_STATUS_UPDATED`, label "via nomor lama" |
| F1-5 | Campaign: disable buat campaign untuk workspace Cloud |

### 3.3 Testing & DoD
- Unit: verifikasi HMAC (valid / invalid / body diubah), parser webhook (fixture JSON tiap tipe pesan dari dokumen referensi), konversi WebP → JPEG, klasifikasi error code.
- Integration: webhook dikirim 3x → 1 chat. Nomor tidak terpasang → diabaikan. `webhookKey` salah → 404.
- **Sandbox Meta:** nomor test Cloud, kirim/terima teks, gambar, dokumen, audio, dan reply. Bot membalas.
- **DoD:** workspace pilot (di-switch via SQL/endpoint internal) bisa melayani chat 2 arah + bot via Cloud selama 3 hari tanpa duplikat atau pesan hilang.

### 3.4 Rilis & Rollback
- Flag `whatsapp.cloud.enabled=true` hanya di environment staging/pilot.
- Rollback workspace pilot: set `whatsapp_provider='GOWA'`.

---

## 4. Fase 2: Switch Provider, Window & Template

**Tujuan:** OWNER bisa men-switch workspace dari dashboard. Aturan window 24 jam & template Meta berlaku penuh. Follow-up dan konfirmasi Cloud berjalan.

### 4.1 Backend
| # | Pekerjaan | FR |
|---|---|---|
| B2-1 | `GET /workspace/{id}/whatsapp-setting` lengkap, `PUT …/channel`, `PUT …/provider` + validasi blocker + audit + event `WHATSAPP_PROVIDER_CHANGED` | FR-9 … FR-13 |
| B2-2 | Entity/tabel `whatsapp_meta_template`, `whatsapp_template_binding`. `CloudTemplateService`: sinkron (paging, parse jumlah variabel), scheduler harian, endpoint list & sync | FR-24, FR-25 |
| B2-3 | Binding: `PUT …/template-bindings`, `GET …/template-variables`, validasi jumlah variabel & status. Event `WHATSAPP_TEMPLATE_BINDING_INVALID` | FR-40 |
| B2-4 | Window check (`windowOpen`), error `WINDOW_CLOSED`, detail percakapan + `windowOpen/windowExpiresAt`. Bot: window tertutup → escalate | FR-23 |
| B2-5 | `CloudApiProvider.sendTemplate` (render body untuk `Chat.pesan`). `POST /chat/send-template` | FR-26 |
| B2-6 | Follow-up & konfirmasi cabang CLOUD: window terbuka → teks, tertutup → template binding. `FAILED/TEMPLATE_NOT_SET`, `CHANNEL_DISCONNECTED` | FR-33, FR-35 |
| B2-7 | Topic WebSocket `/topic/workspace/{id}` + event `WHATSAPP_CHANNEL_STATUS` | §11 |

### 4.2 Frontend
| # | Pekerjaan |
|---|---|
| F2-1 | Tab **WhatsApp** workspace lengkap: section Koneksi & Provider (`ChannelCard`, `ModalSwitchProvider` + blockers), Follow-up (+ peringatan biaya delay pendek), Template Binding (`ModalTemplateBinding` dengan mapping & preview) |
| F2-2 | Detail nomor Cloud: daftar template + sinkron + preview |
| F2-3 | Inbox: `WindowIndicator` (countdown), composer terkunci, `ModalSendTemplate`, penanganan `WINDOW_CLOSED` |
| F2-4 | `useWebSocket.subscribeWorkspace` + `WorkspaceAlertBanner` (status nomor, provider changed, binding invalid) |
| F2-5 | `authStore.activeWorkspace.whatsappProvider` + update realtime |

### 4.3 Testing & DoD
- Integration: switch diblok tanpa binding. Switch sukses → pesan berikutnya lewat Cloud. Window tertutup → 409 tanpa panggilan Meta (mock). Template param mismatch → 400.
- E2E (sandbox Meta): order checkout → customer tidak chat → follow-up template UTILITY diterima. Customer mengirim pesan order berkode → konfirmasi (teks gratis), follow-up `SKIPPED`.
- **DoD:** OWNER bisa men-switch workspace dari dashboard tanpa bantuan developer. Agent bisa membalas di luar window lewat template.

---

## 5. Fase 3: Biaya & Budget (syarat go-live Cloud)

### 5.1 Backend
| # | Pekerjaan | FR |
|---|---|---|
| B3-1 | Entity/tabel `whatsapp_cloud_rate`, `whatsapp_cloud_usage`, kolom budget di `workspace_whatsapp_setting` | DB §3.2, §3.6, §3.7 |
| B3-2 | Rate card endpoint + resolusi rate berlaku | FR-43 |
| B3-3 | Usage provisional (saat kirim template) + konfirmasi dari `statuses[].pricing` + `VOID` | FR-44 |
| B3-4 | `CloudBudgetService`: lock baris setting, hitung `spent`, blokir `BUDGET_EXCEEDED`, override sementara. Dipasang di follow-up, konfirmasi fallback, dan `send-template` | FR-46, FR-47 |
| B3-5 | Alert `WARNING`/`EXCEEDED` sekali per periode + audit | FR-48 |
| B3-6 | `GET/PUT …/budget`, `GET /whatsapp-cloud/budgets`, `GET /whatsapp-cloud/usage` + export Excel | FR-45, FR-49 |
| B3-7 | Follow-up `BLOCKED_BUDGET` + resend (perluas B0-10) | FR-33, FR-42 |

### 5.2 Frontend
| # | Pekerjaan |
|---|---|
| F3-1 | Tab WhatsApp workspace → section **Batas Biaya** (`BudgetSettingCard`, `BudgetProgress`) |
| F3-2 | `/pengaturan/whatsapp-biaya`: Rekap Budget, Laporan Pemakaian (chart + export), Rate Card |
| F3-3 | `/biaya-whatsapp` read-only (OWNER/ADMIN) + menu sidebar kondisional |
| F3-4 | Banner `WHATSAPP_BUDGET_ALERT`. `BUDGET_EXCEEDED` di `ModalSendTemplate` & Kirim Ulang. Status `BLOCKED_BUDGET` di detail order |
| F3-5 | Estimasi biaya di `ModalSendTemplate` ("berbayar, estimasi Rp …") |

### 5.3 Testing & DoD
- Integration: konkurensi 10 job dengan sisa budget 3 → tepat 3 terkirim. Reset periode. `ALERT_ONLY` tetap kirim. Override sementara.
- Rekonsiliasi: bandingkan laporan usage 1 minggu pilot dengan Billing di WhatsApp Manager (jumlah pesan per kategori). Selisih jumlah pesan harus 0. Selisih biaya hanya karena rate card.
- **DoD:** go-live checklist §8 terpenuhi.

---

## 6. Fase 4: Penyempurnaan UX (pasca go-live)

| # | Pekerjaan |
|---|---|
| B4-1 | Read receipt saat agent membuka chat + typing indicator saat bot memproses (FR-28) |
| B4-2 | Webhook `message_template_status_update`, `phone_number_quality_update`, `account_update` → update realtime (tidak menunggu sinkron harian / health check) |
| B4-3 | Reaction masuk/keluar (opsional) |
| B4-4 | Retensi `whatsapp_webhook_event`, monitoring metrik (latensi webhook, job overdue, error code) |
| F4-1 | Tampilan reaction, polish UI, empty states |

---

## 7. Fase 5: Blast Cloud API (opsional, PRD terpisah)

Template MARKETING wajib, variabel dari kolom Excel, throttle sesuai `messaging_limit_tier` dan 80 msg/s, opt-out (131050), budget check per pesan (campaign di-pause saat `BUDGET_EXCEEDED`), dan status dari webhook. Dibuat PRD sendiri setelah Fase 3 stabil.

---

## 8. Go-live Checklist (akhir Fase 3)

**Meta / infrastruktur**
- [ ] `APP_PUBLIC_BASE_URL` HTTPS valid dan bisa diakses Meta. Path `/whatsapp-cloud/webhook/**` tidak diblok WAF/proxy (body raw tidak dimodifikasi).
- [ ] `WA_CLOUD_SECRET_KEY` (32 byte) di secret manager, dengan backup aman (kehilangan key = semua token harus diinput ulang).
- [ ] Untuk setiap nomor: token system user permanen dengan `whatsapp_business_messaging` + `whatsapp_business_management`. Nomor tidak sedang aktif di gowa/WA app.
- [ ] Template UTILITY follow-up & konfirmasi (COD/Transfer, bahasa `id`) **APPROVED** untuk setiap WABA.
- [ ] Rate card diisi sesuai harga Meta terkini untuk Indonesia.

**Aplikasi**
- [ ] Skrip `docs/sql/whatsapp-cloud-module.sql` sudah dijalankan. Backfill `last_inbound_at` selesai.
- [ ] Flag `whatsapp.cloud.enabled=true` di produksi.
- [ ] Budget tiap workspace Cloud sudah diatur (atau sengaja tanpa batas).
- [ ] Delay follow-up workspace Cloud sudah ditinjau (peringatan biaya delay 5 detik).
- [ ] Regresi gowa lulus. E2E Cloud lulus (AC PRD §13).
- [ ] Monitoring: alert log untuk `TOKEN_INVALID`, webhook 401 berulang, dan job follow-up overdue > 5 menit.

**Rollout**
1. Pilot 1 workspace internal selama 1 minggu (Fase 1–3 aktif). Rekonsiliasi biaya dengan Meta.
2. Workspace klien pertama: switch di jam sepi, pantau 48 jam.
3. Rollout bertahap ke workspace lain sesuai permintaan.

**Rollback per workspace:** switch kembali ke Gateway dari dashboard (nomor gowa harus tetap terpasang & CONNECTED). Follow-up yang terjadwal otomatis memakai provider aktif saat eksekusi.

---

## 9. Dependensi & Risiko Jadwal

| Item | Dampak | Mitigasi |
|---|---|---|
| Approval template oleh Meta (bisa 1–2 hari, bisa ditolak) | Fase 2 E2E tertunda | Ajukan template follow-up/konfirmasi **sekarang**, paralel dengan Fase 0 |
| Akses sandbox / nomor test Cloud | Testing Fase 1 | Siapkan nomor test di WABA yang sudah terverifikasi sebelum Fase 1 dimulai |
| Format pesan checkout belum terverifikasi | Pencocokan konfirmasi salah | Verifikasi di Fase 0 hari 1 (§2.0) |
| Frontend bergantung pada kontrak API | FE terblokir | Kontrak di PRD sudah final. BE menyediakan mock/Swagger di awal tiap fase |
| Tidak ada test suite di frontend | Regresi UI | Checklist QA manual per fase |

---

## 10. Pembagian Kerja yang Disarankan

| Peran | Fase 0 | Fase 1 | Fase 2 | Fase 3 |
|---|---|---|---|---|
| BE 1 | provider layer, refactor pemanggil | Cloud client, provider, inbound | switch, window, send-template | budget check, alert |
| BE 2 | follow-up job, konfirmasi via kode | nomor & webhook, dedupe, health | template sync & binding, follow-up Cloud | usage ledger, laporan, export |
| FE 1 | delay & status follow-up | modul nomor Cloud | tab WhatsApp workspace | budget & biaya |
| FE 2 | – | inbox badge & centang | inbox window & template, banner | banner budget, detail order |
| QA | regresi gowa | sandbox Cloud | E2E switch & template | konkurensi budget, rekonsiliasi |
