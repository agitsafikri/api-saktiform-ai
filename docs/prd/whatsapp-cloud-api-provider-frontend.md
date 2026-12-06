# PRD: WhatsApp Cloud API & Switch Provider (Frontend / Dashboard)

| Field | Value |
|---|---|
| Feature | Modul WhatsApp Cloud API, switch provider per workspace, follow-up delay, template Meta, biaya & budget |
| Dokumen terkait | [PRD Backend](./whatsapp-cloud-api-provider.md) · [Database design](../tdd/whatsapp-cloud-api-database.md) · [Development plan](../tdd/whatsapp-cloud-api-development-plan.md) · [FE Project Overview](../frontend/project-overview.md) · [FE Business Modules](../frontend/business-modules.md) · [FE Component Inventory](../frontend/component-inventory.md) |
| Stack | Vue 3 (`<script setup>`), TypeScript, Vite, Pinia, Axios (`apiConfig/method.ts`), STOMP/SockJS, SCSS |
| Status | Ready for Implementation (mengikuti fase backend) |
| Last updated | 2026-11-26 |
| Target pembaca | Frontend developer, QA, Product |

> Mengikuti konvensi dashboard yang ada: module-based (`src/modules/...`), Pinia store per modul, helper `getData/postData/putData`, komponen `common/` (`TableCustom`, `Modal`, `ConfirmModal`, `InputCustom`, `SelectCustom`, `SwitchButton`, `Badge`, `ChipCustom`, `TabsWrapper`, `DateRangePicker`), `useAlertStore` untuk toast, dan `useHeaderStore` untuk breadcrumb.

---

## 1. Latar Belakang & Tujuan

Backend menambahkan WhatsApp Cloud API sebagai **modul terpisah** dari WhatsApp Gateway (gowa). Dashboard harus memungkinkan:

1. **OWNER** mengelola nomor Cloud API (kredensial per nomor), rate card, dan default delay follow-up.
2. **OWNER** memasang nomor ke workspace, **switch provider** (Gateway ⇄ Cloud API), mengatur delay follow-up, binding template follow-up/konfirmasi, dan **budget** per workspace.
3. **Agent** (semua role) bekerja di inbox seperti biasa. Untuk workspace Cloud: indikator window 24 jam, kirim template, centang status, dan kirim ulang follow-up.
4. **OWNER/ADMIN** memantau pemakaian & biaya.

## 2. Scope

**In scope**
- Menu baru **Pengaturan → WhatsApp Cloud API** (list, tambah, edit, detail, template, cek status, setup webhook, hapus).
- Menu baru **Pengaturan → Biaya WhatsApp** (rate card, rekap budget semua workspace, laporan usage).
- Default delay follow-up global (di halaman Pengaturan WhatsApp Cloud API → tab "Pengaturan Umum").
- Tab baru **WhatsApp** di detail workspace (`/pengaturan/workspace/:id`): nomor, switch provider, follow-up, binding template, budget.
- Perubahan **Inbox** (`/chat/:id`): badge provider, window, composer terkunci, modal kirim template, centang status, badge "via nomor lama", error budget.
- Perubahan **Pesanan**: status follow-up + tombol kirim ulang.
- Banner global budget & status nomor (layout dashboard) lewat WebSocket `/topic/workspace/{id}`.
- Campaign: blok buat campaign untuk workspace Cloud.

**Out of scope**
- Membuat/mengedit template Meta (dilakukan di WhatsApp Manager).
- Blast via Cloud API (PRD terpisah).
- Perubahan menu WhatsApp Gateway (`/pengaturan/whatsapp-business`), kecuali label menu.

---

## 3. Navigasi & Hak Akses

| Route | Halaman | Role |
|---|---|---|
| `/pengaturan` | tambah 2 kartu: **WhatsApp Cloud API**, **Biaya WhatsApp**. Kartu lama "WhatsApp Business" diganti label **WhatsApp Gateway** | OWNER |
| `/pengaturan/whatsapp-cloud` | list nomor Cloud + tab Pengaturan Umum | OWNER |
| `/pengaturan/whatsapp-cloud/tambah` | form tambah nomor | OWNER |
| `/pengaturan/whatsapp-cloud/:id` | detail nomor (info, webhook, template) | OWNER |
| `/pengaturan/whatsapp-biaya` | tab: Rekap Budget · Laporan Pemakaian · Rate Card | OWNER |
| `/pengaturan/workspace/:id` | tambah tab **WhatsApp** | OWNER |
| `/biaya-whatsapp` | laporan pemakaian & budget **workspace aktif** (read-only), hanya tampil di sidebar kalau workspace aktif = Cloud | OWNER, ADMIN |
| `/chat/:id` | perubahan inbox | semua |
| `/pesanan` | perubahan detail order | semua |

Semua route memakai `<route>` meta `requiredAuth: 1`, `rolePermission`, dan `layout: dashboardLayout`. Sidebar `useSidebarStore.setMenus(role)` menambahkan menu `Biaya WhatsApp` untuk OWNER/ADMIN, dan menu ini disembunyikan kalau `activeWorkspace.whatsappProvider !== 'CLOUD_API'`.

Feature flag: kalau `GET /whatsapp-cloud` mengembalikan `404/403` karena flag backend mati, sembunyikan kartu & menu Cloud.

---

## 4. Arsitektur Frontend

```
src/modules/pengaturan/
├── whatsapp-cloud/
│   ├── components/   ListWhatsappCloud, FormWhatsappCloud, DetailWhatsappCloud, WebhookInfoCard,
│   │                 ListMetaTemplate, MetaTemplatePreview, GeneralWhatsappSetting
│   ├── stores/       whatsappCloudStore.ts
│   └── types.ts
├── whatsapp-biaya/
│   ├── components/   BudgetRecapTable, UsageReport, RateCardTable, ModalRateCard
│   └── stores/       whatsappBillingStore.ts
└── workspace-management/
    └── whatsapp/
        ├── components/  WorkspaceWhatsappTab, ChannelCard, ProviderSwitch, ModalSwitchProvider,
        │                FollowupSettingCard, TemplateBindingTable, ModalTemplateBinding,
        │                BudgetSettingCard, BudgetProgress
        └── stores/      workspaceWhatsappStore.ts
src/modules/chat/components/
        WindowIndicator, ModalSendTemplate, MessageStatusTicks, ProviderBadge (baru)
        ChatDetail (ubah), ChatList (ubah: badge "via nomor lama")
src/modules/pesanan/components/
        FollowupStatus (baru), detail/modal order (ubah)
src/components/dashboard/
        WorkspaceAlertBanner (baru, di dashboardLayout)
src/modules/chat/utils/useWebSocket.ts   (+ subscribeWorkspace(workspaceId, cb))
```

**Stores**
| Store | State utama | Actions |
|---|---|---|
| `whatsappCloudStore` | `list`, `pagination`, `detail`, `templates`, `globalDelay` | `fetchList`, `fetchDetail`, `create`, `update`, `remove`, `check`, `setupWebhook`, `fetchTemplates`, `syncTemplates`, `fetchAvailable`, `getGlobalDelay`, `setGlobalDelay` |
| `workspaceWhatsappStore` | `setting` (respons FR-9), `templates`, `variables`, `budget` | `fetchSetting`, `assignChannel`, `switchProvider`, `saveFollowup`, `saveBindings`, `fetchTemplates`, `fetchVariables`, `fetchBudget`, `saveBudget` |
| `whatsappBillingStore` | `rates`, `budgets`, `usage` | `fetchRates`, `saveRates`, `fetchBudgets`, `fetchUsage`, `exportUsage` |
| `authStore` (ubah) | `activeWorkspace.whatsappProvider` | diisi dari login/workspace list, di-update saat event `WHATSAPP_PROVIDER_CHANGED` |
| `chatStore` (ubah) | detail: `provider`, `windowOpen`, `windowExpiresAt`. Message: `status`, `errorCode`, `channelProvider`, `fromInactiveChannel` | `sendTemplate`, handler `MESSAGE_STATUS_UPDATED` |
| `pesananStore` (ubah) | detail: `followup` | `resendFollowup` |

---

## 5. Detail Layar

### 5.1 Pengaturan → WhatsApp Cloud API (`/pengaturan/whatsapp-cloud`)

`TabsWrapper` dengan 2 tab: **Daftar Nomor** dan **Pengaturan Umum**.

**Tab Daftar Nomor**: `TableCustom` dengan kolom:

| Kolom | Isi |
|---|---|
| Label | `label` |
| Nomor | `+62…` (formatter phone) + `displayName` di bawahnya |
| Status | `Badge`: CONNECTED (hijau) / DISCONNECTED (merah) + tooltip `statusReason` |
| Kualitas | `ChipCustom`: GREEN / YELLOW / RED / UNKNOWN |
| Webhook | ✓ Terverifikasi / ⚠ Belum terverifikasi |
| Workspace | nama workspace pemakai atau "–" |
| Aksi | Detail · Cek Status · Edit · Hapus |

- Tombol **+ Tambah Nomor** → `/pengaturan/whatsapp-cloud/tambah`.
- Search (debounce 400 ms) + pagination standar (`tableHelper`).
- **Cek Status** → `POST /whatsapp-cloud/{id}/check` → toast + refresh baris.
- **Hapus** → `ConfirmModal`. Error `CLOUD_NUMBER_IN_USE` → toast dengan nama workspace.

**Tab Pengaturan Umum** (`GeneralWhatsappSetting`):
- Input angka **Delay follow-up default (detik)**: 0–86400, default 5 (`GET/PUT /master/followup-delay`).
- Helper text: *"Berlaku untuk semua workspace yang tidak mengatur delay sendiri. Order yang sudah terjadwal tidak berubah."*
- Tombol Simpan → toast sukses.

### 5.2 Form Tambah / Edit Nomor Cloud (`FormWhatsappCloud`)

| Field | Komponen | Validasi | Catatan |
|---|---|---|---|
| Label | `InputCustom` | opsional, ≤100 | |
| Phone Number ID | `InputCustom` | wajib, numerik | tooltip "Dari WhatsApp Manager → Phone numbers" |
| WABA ID | `InputCustom` | wajib, numerik | |
| App ID | `InputCustom` | wajib, numerik | |
| App Secret | `InputCustom type=password` + toggle lihat | wajib saat tambah. Saat edit: kosong = tidak diubah | placeholder edit: "•••••• (biarkan kosong jika tidak diubah)" |
| Access Token | `TextAreaCustom` (masked) | wajib saat tambah. Saat edit: kosong = tidak diubah | saat edit tampil "Token saat ini berakhiran ••••{last4}" |

- Submit → `POST /whatsapp-cloud` / `PUT /whatsapp-cloud/{id}`. Tombol menampilkan loading "Memvalidasi ke Meta…" (bisa beberapa detik).
- Error dari backend (`CLOUD_TOKEN_INVALID`, `CLOUD_PHONE_NOT_FOUND`, `CLOUD_PERMISSION_DENIED`, `CLOUD_NUMBER_DUPLICATE`, `NUMBER_REGISTERED_AS_GATEWAY`) ditampilkan **di atas form** (inline alert), bukan hanya toast.
- Sukses → redirect ke detail nomor. Kalau `statusReason = WEBHOOK_NOT_CONFIGURED`, detail langsung menyorot kartu Webhook.
- Secret **tidak pernah** disimpan ke store persisten atau localStorage. Form direset saat unmount.

### 5.3 Detail Nomor Cloud (`/pengaturan/whatsapp-cloud/:id`)

Tiga kartu + satu tabel:
1. **Info Nomor**: label, nomor, display name, status + reason, kualitas, messaging tier, terakhir dicek, workspace pemakai. Tombol: Edit, Cek Status.
2. **Webhook** (`WebhookInfoCard`): status verifikasi, **Callback URL** dan **Verify Token** masing-masing dengan tombol *copy*, tombol **Setup Ulang Webhook** (`POST …/webhook/setup`). Instruksi singkat untuk setup manual kalau setup otomatis gagal.
3. **Template Meta** (`ListMetaTemplate`):
   - Tabel kolom Nama, Bahasa, Kategori (chip), Status (badge), Jumlah variabel (H/B/Btn), Kualitas, Terakhir sinkron.
   - Filter status (default APPROVED) & kategori, search nama.
   - Tombol **Sinkron Template** (`POST …/templates/sync`) → toast "Sinkronisasi dimulai", lalu refresh setelah 3 detik.
   - Klik baris → `MetaTemplatePreview` (modal) menampilkan header/body/footer/buttons dengan placeholder `{{1}}` disorot.
   - Info: *"Template dibuat dan diajukan di WhatsApp Manager. Setelah disetujui, klik Sinkron Template."*

### 5.4 Detail Workspace → Tab **WhatsApp** (`WorkspaceWhatsappTab`)

Data dari `GET /workspace/{id}/whatsapp-setting`. Tab terdiri dari 4 section.

**(A) Koneksi & Provider Aktif** (`ChannelCard` ×2 + `ProviderSwitch`)
```
┌───────── WhatsApp Gateway ─────────┐  ┌──────── WhatsApp Cloud API ────────┐
│ 0812-xxxx  ● CONNECTED             │  │ 0813-xxxx  ● CONNECTED  GREEN      │
│ [Ganti nomor ▼]                    │  │ [Ganti nomor ▼]                    │
│ ( ) Gunakan sebagai provider aktif │  │ (●) Provider aktif                 │
└────────────────────────────────────┘  └────────────────────────────────────┘
```
- Dropdown nomor: Gateway dari `GET /whatsapp/available`, Cloud dari `GET /whatsapp-cloud/available` (ditambah nomor yang sedang terpasang). Simpan → `PUT …/whatsapp-setting/channel`.
- Nomor provider aktif tidak bisa dilepas (opsi "Kosongkan" disabled + tooltip).
- Radio provider aktif → `ModalSwitchProvider` (konfirmasi):
  - *"Semua pesan keluar (agent, bot, follow-up) workspace **{nama}** akan dikirim dari **{nomor tujuan}** via **{provider}**. Pesan yang masuk ke nomor lama tetap tersimpan tetapi tidak dibalas bot."*
  - Kalau `canSwitchToCloud = false`: tombol konfirmasi disabled dan muncul daftar `switchBlockers` dalam bahasa manusia, dengan link ke section (C). Contoh: "Template follow-up Transfer belum diatur".
  - Sukses → toast, refresh setting, update `authStore` kalau workspace ini aktif.

**(B) Follow-up Order** (`FollowupSettingCard`)
- Radio: **Ikuti default global ({globalDefaultDelaySeconds} detik)** / **Atur khusus workspace** → input detik (0–86400).
- Teks efektif: "Follow-up dikirim **{effectiveDelaySeconds} detik** setelah order dibuat. Dibatalkan kalau customer mengirim pesan order lebih dulu (dibalas pesan konfirmasi)."
- **Peringatan biaya** (hanya kalau provider Cloud atau nomor Cloud terpasang, dan delay < 60 detik):
  ⚠ *"Delay pendek membuat hampir semua order menerima follow-up template berbayar sebelum customer sempat chat. Pertimbangkan 60–180 detik untuk menghemat biaya."*
- Simpan → `PUT …/whatsapp-setting/followup { delaySeconds | null }`.

**(C) Template Meta untuk Follow-up & Konfirmasi** (`TemplateBindingTable`, hanya aktif kalau nomor Cloud terpasang)

| Tujuan | Template | Kategori | Status | Variabel | Aksi |
|---|---|---|---|---|---|
| Follow-up COD | followup_cod (id) | UTILITY | APPROVED | 3/3 terpetakan | Atur |
| Follow-up Transfer | – | – | – | – | Atur |
| Konfirmasi COD | … | | | | |
| Konfirmasi Transfer | … | | | | |

- Status template selain APPROVED → badge merah + teks "Template tidak dapat dipakai".
- **Atur** → `ModalTemplateBinding`:
  1. `SelectCustom` template (dari `GET …/whatsapp-setting/templates`, hanya APPROVED). Opsi menampilkan nama, bahasa, dan kategori.
  2. Preview body dengan placeholder.
  3. Untuk setiap `{{n}}` per komponen (header/body/button): `SelectCustom` variabel order (dari `GET …/template-variables`, mis. `nama_customer`, `kode_order`, `nama_produk`, `harga_produk`). Label ramah: "Nama customer", "Kode order", ….
  4. Preview hasil dengan contoh data.
  5. Kategori MARKETING → peringatan "Biaya kategori Marketing lebih tinggi dari Utility".
  6. Validasi: semua placeholder wajib dipetakan.
  7. Simpan → `PUT …/template-bindings` (kirim seluruh daftar 4 purpose).
- Teks info: *"Dipakai saat follow-up/konfirmasi harus dikirim di luar sesi 24 jam (berbayar). Di dalam sesi, sistem memakai Template Chat biasa (gratis)."*

**(D) Batas Biaya** (`BudgetSettingCard` + `BudgetProgress`)
- `BudgetProgress`: bar `spent / monthlyLimit` dengan warna hijau (< threshold), kuning (≥ threshold), merah (≥100%). Teks: "Rp 412.000 dari Rp 500.000 (82%) · periode Nov 2026 · *estimasi*". Bagian provisional ditampilkan sebagai segmen arsir.
- Form:
  - `SwitchButton` **Aktifkan batas biaya** (off = `monthlyLimit null`)
  - Batas bulanan (Rp, input `delimiter`)
  - Ambang peringatan (%) 1–99
  - Saat batas tercapai: radio **Blokir pesan berbayar** / **Hanya beri peringatan**
  - **Izinkan melebihi batas sampai**: `DatePicker` + jam, opsional, dengan tombol "Hapus"
- Info: *"Chat biasa dan balasan bot dalam sesi 24 jam tetap terkirim walau batas tercapai. Yang diblokir hanya pesan template berbayar (follow-up, konfirmasi di luar sesi, template manual)."*
- Simpan → `PUT …/whatsapp-setting/budget`.
- Kalau rate card kosong → peringatan "Rate card belum diatur, estimasi biaya = 0" + link ke `/pengaturan/whatsapp-biaya`.

### 5.5 Pengaturan → Biaya WhatsApp (`/pengaturan/whatsapp-biaya`)

`TabsWrapper` dengan 3 tab:

1. **Rekap Budget** (`BudgetRecapTable`, `GET /whatsapp-cloud/budgets?period=`):
   - Kolom: Workspace, Provider, Batas, Terpakai, %, Level (badge), Aksi (Atur → tab WhatsApp workspace).
   - Filter periode (bulan).
   - Default urut % desc.
2. **Laporan Pemakaian** (`UsageReport`, `GET /whatsapp-cloud/usage`):
   - Filter: workspace (`SelectCustom`, opsi "Semua"), `DateRangePicker`, group by hari/bulan.
   - Kartu ringkas (`BaseHighlightCard`): Total pesan berbayar, Total gratis, Estimasi biaya.
   - Chart (`ChartComparison`/ApexCharts): biaya per periode, stacked per kategori.
   - Tabel per kategori dan per sumber (Follow-up, Konfirmasi, Template manual, Agent, Bot).
   - Tombol **Export Excel** (`downloadFile` → `/whatsapp-cloud/usage/export`).
   - Label "Estimasi berdasarkan rate card, bukan tagihan resmi Meta."
3. **Rate Card** (`RateCardTable` + `ModalRateCard`):
   - Kolom: Kategori, Harga per pesan, Mata uang, Berlaku mulai. Tambah/ubah lewat modal.
   - Kategori: Marketing, Utility, Authentication, Service.
   - Riwayat rate ditampilkan (rate yang berlaku saat ini ditandai).

Halaman `/biaya-whatsapp` (OWNER/ADMIN): versi read-only tab Laporan Pemakaian + `BudgetProgress`, untuk workspace aktif saja.

### 5.6 Inbox (`/chat`, `/chat/:id`)

**Header percakapan**
- `ProviderBadge`: "Gateway" (abu) / "Cloud API" (hijau) dari `conversationDetail.provider`.
- `WindowIndicator` (hanya Cloud):
  - Window terbuka: "Sesi aktif · sisa 5j 12m" (hitung mundur dari `windowExpiresAt`, update tiap menit).
  - Kurang dari 1 jam: warna kuning.
  - Window tertutup: badge merah "Sesi 24 jam berakhir".

**Composer**
- Gowa: tidak berubah.
- Cloud + window terbuka: seperti biasa, ditambah tombol ikon **Template** (opsional, membuka `ModalSendTemplate`).
- Cloud + window tertutup:
  - Input teks, lampiran, dan quick-chat **disabled**.
  - Overlay: *"Sesi 24 jam dengan customer sudah berakhir. Hanya pesan template yang disetujui Meta yang bisa dikirim."*
  - Tombol utama **Kirim Template**.
- Kalau `POST /chat/send-message` mengembalikan `WINDOW_CLOSED` (race), set `windowOpen=false`, tampilkan overlay, dan pertahankan teks draf.

**`ModalSendTemplate`**
1. Pilih template APPROVED (`GET /workspace/{id}/whatsapp-setting/templates`), dengan search.
2. Form isian untuk setiap `{{n}}` (`InputCustom`). Tombol "Isi dari order aktif" mengisi otomatis kalau conversation punya order aktif (memakai mapping nama variabel yang cocok, opsional).
3. Preview pesan final.
4. Info kategori + "Pesan ini **berbayar** (estimasi Rp {rate})".
5. Kirim → `POST /chat/send-template`.

Error yang ditangani: `BUDGET_EXCEEDED` (inline merah + info batas), `TEMPLATE_PARAM_MISMATCH`, `TEMPLATE_NOT_APPROVED`, `META_ERROR`.

**Bubble pesan keluar**
- `MessageStatusTicks` (hanya Cloud; untuk gowa tetap seperti sekarang):

| Status | Tampilan |
|---|---|
| `SENT` | ✓ abu |
| `DELIVERED` | ✓✓ abu |
| `READ` / `PLAYED` | ✓✓ biru |
| `FAILED` | ⚠ merah + tooltip `errorMessage (errorCode)` |

- Update realtime dari event `MESSAGE_STATUS_UPDATED` di `/topic/chatroom/{id}`. Status hanya boleh naik (abaikan event yang lebih rendah). `FAILED` selalu diterapkan.

**Bubble pesan masuk**: kalau `fromInactiveChannel = true`, tampilkan label kecil "via nomor lama ({provider})".

**ChatList**: percakapan dengan pesan terakhir dari channel tidak aktif menampilkan ikon kecil ⚠ (tooltip "Pesan masuk ke nomor lama").

### 5.7 Pesanan

Di modal/detail order, tambahkan section **Follow-up WhatsApp** (`FollowupStatus`):

| Status | Tampilan |
|---|---|
| `PENDING` | "Dijadwalkan · {dueAt relatif}" (abu) |
| `SENT_FREE` | "Terkirim (gratis) · {sentAt}" (hijau) |
| `SENT_TEMPLATE` | "Terkirim via template (berbayar) · {sentAt}" (hijau) |
| `SKIPPED` + `CONFIRMED_VIA_CHAT` | "Dibatalkan, customer sudah konfirmasi via chat" (biru) |
| `SKIPPED` + `ORDER_INACTIVE` / `CANCELLED` | "Dibatalkan" (abu) |
| `BLOCKED_BUDGET` | "Tidak terkirim, batas biaya tercapai" (merah) + tombol **Kirim Ulang** |
| `FAILED` | "Gagal: {reason}" (merah) + tombol **Kirim Ulang** |

- **Kirim Ulang** → `ConfirmModal` (Cloud: "Pesan template berbayar akan dikirim") → `POST /order/{id}/followup/resend`. Toast hasil. `BUDGET_EXCEEDED` → toast merah.
- Update realtime dari `ORDER_FOLLOWUP_UPDATED` kalau modal sedang terbuka.
- List order: tidak berubah (kolom tambahan opsional, tidak wajib).

### 5.8 Banner Global (`WorkspaceAlertBanner` di `dashboardLayout`)

Subscribe `/topic/workspace/{activeWorkspaceId}` saat login atau ganti workspace (re-subscribe), lewat `useWebSocket().subscribeWorkspace`.

| Event | Banner |
|---|---|
| `WHATSAPP_BUDGET_ALERT` WARNING | kuning: "Pemakaian WhatsApp sudah {pct}% dari batas bulan ini." Link "Lihat" (OWNER → tab WhatsApp, ADMIN → `/biaya-whatsapp`) |
| `WHATSAPP_BUDGET_ALERT` EXCEEDED | merah: "Batas biaya WhatsApp tercapai. Follow-up berbayar dihentikan." |
| `WHATSAPP_CHANNEL_STATUS` DISCONNECTED | merah: "Nomor WhatsApp workspace terputus ({reason}). Hubungi Owner." |
| `WHATSAPP_TEMPLATE_BINDING_INVALID` | kuning (OWNER): "Template {purpose} tidak lagi disetujui Meta." |
| `WHATSAPP_PROVIDER_CHANGED` | toast info + update `authStore.activeWorkspace.whatsappProvider`, lalu reload detail chat yang terbuka |

- Banner bisa ditutup (dismiss disimpan per sesi). Saat halaman dimuat, status awal diambil dari `GET /workspace/{id}/whatsapp-setting/budget` (OWNER/ADMIN).

### 5.9 Campaign

Kalau `activeWorkspace.whatsappProvider === 'CLOUD_API'`: tombol **Buat Campaign** disabled dengan tooltip "Blast untuk WhatsApp Cloud API belum tersedia". Error backend `BLAST_NOT_SUPPORTED_FOR_CLOUD` juga ditangani.

---

## 6. Kontrak API (mapping)

| Fitur FE | Method | Endpoint | Store |
|---|---|---|---|
| List nomor Cloud | GET | `/whatsapp-cloud?page&limit&search` | whatsappCloudStore |
| Detail | GET | `/whatsapp-cloud/{id}` | whatsappCloudStore |
| Tambah / Edit | POST / PUT | `/whatsapp-cloud`, `/whatsapp-cloud/{id}` | whatsappCloudStore |
| Hapus | POST | `/whatsapp-cloud/delete` | whatsappCloudStore |
| Cek status | POST | `/whatsapp-cloud/{id}/check` | whatsappCloudStore |
| Setup webhook | POST | `/whatsapp-cloud/{id}/webhook/setup` | whatsappCloudStore |
| Template nomor | GET / POST | `/whatsapp-cloud/{id}/templates`, `…/templates/sync` | whatsappCloudStore |
| Nomor tersedia | GET | `/whatsapp-cloud/available`, `/whatsapp/available` | whatsappCloudStore |
| Delay global | GET / PUT | `/master/followup-delay` | whatsappCloudStore |
| Setting workspace | GET | `/workspace/{id}/whatsapp-setting` | workspaceWhatsappStore |
| Pasang nomor | PUT | `/workspace/{id}/whatsapp-setting/channel` | workspaceWhatsappStore |
| Switch provider | PUT | `/workspace/{id}/whatsapp-setting/provider` | workspaceWhatsappStore |
| Delay workspace | PUT | `/workspace/{id}/whatsapp-setting/followup` | workspaceWhatsappStore |
| Binding template | PUT | `/workspace/{id}/whatsapp-setting/template-bindings` | workspaceWhatsappStore |
| Template workspace | GET | `/workspace/{id}/whatsapp-setting/templates` | workspaceWhatsappStore / chatStore |
| Variabel template | GET | `/workspace/{id}/whatsapp-setting/template-variables` | workspaceWhatsappStore |
| Budget | GET / PUT | `/workspace/{id}/whatsapp-setting/budget` | workspaceWhatsappStore |
| Rate card | GET / PUT | `/whatsapp-cloud/rates` | whatsappBillingStore |
| Rekap budget | GET | `/whatsapp-cloud/budgets?period=` | whatsappBillingStore |
| Laporan | GET | `/whatsapp-cloud/usage`, `/whatsapp-cloud/usage/export` | whatsappBillingStore |
| Kirim template | POST | `/chat/send-template` | chatStore |
| Kirim ulang follow-up | POST | `/order/{id}/followup/resend` | pesananStore |

Field baru di respons existing:
- conversation detail: `provider`, `windowOpen`, `windowExpiresAt`
- chat item: `status`, `errorCode`, `errorMessage`, `channelProvider`, `fromInactiveChannel`
- order detail: `followup`
- workspace list/detail & login `workspaces[]`: `whatsappProvider`

Payload lengkap ada di PRD backend §7.

---

## 7. Validasi & Error Handling

- Error bisnis dibaca dari `response.data.data.code` (fallback ke `message`). Pemetaan pesan ada di §11 (Enum).
- Form memakai `formHelper` untuk validasi client-side. Error server ditampilkan inline di form terkait (tambah nomor, binding, budget) dan sebagai toast di aksi tabel.
- Angka uang memakai `delimiter.ts` (format `Rp 1.234.567`).
- Input delay: bilangan bulat 0–86400.
- Input threshold: 1–99.

## 8. State Kosong / Loading / Error

| Tempat | Kosong | Loading | Error |
|---|---|---|---|
| List nomor Cloud | "Belum ada nomor WhatsApp Cloud API" + tombol Tambah | skeleton tabel | toast + tombol Coba lagi |
| Template Meta | "Belum ada template. Buat di WhatsApp Manager lalu klik Sinkron" | skeleton | toast |
| Tab WhatsApp workspace | kartu Cloud: "Belum ada nomor Cloud terpasang" | spinner per section | inline alert per section |
| Laporan pemakaian | "Belum ada pemakaian pada periode ini" | skeleton chart | toast |
| Modal kirim template | "Belum ada template disetujui" + info hubungi Owner | spinner | inline |

## 9. Non-Functional Requirement

- Secret (App Secret, Access Token) tidak disimpan di Pinia persisted atau localStorage, dan tidak di-log ke console.
- Countdown window dihitung client-side dari `windowExpiresAt`, tanpa polling. Re-fetch detail saat event `NEW_MESSAGE` dari customer.
- Subscription WebSocket workspace di-unsubscribe saat ganti workspace atau logout (menghindari duplikasi, lihat *Known Limitations* singleton STOMP).
- Semua teks UI dalam Bahasa Indonesia. Tanggal memakai `moment` locale `id`.

## 10. Acceptance Criteria

- FE-AC-1: OWNER menambah nomor Cloud dengan kredensial valid dan diarahkan ke detail berstatus CONNECTED + webhook terverifikasi. Kredensial salah menampilkan pesan inline yang spesifik.
- FE-AC-2: Callback URL & Verify Token bisa disalin dengan satu klik.
- FE-AC-3: Switch provider: modal konfirmasi tampil. Kalau binding belum lengkap, tombol disabled dengan daftar blocker. Setelah switch, badge provider di inbox berubah tanpa reload (event).
- FE-AC-4: Delay workspace "ikut global" menampilkan nilai global terkini. Delay < 60 detik pada workspace Cloud menampilkan peringatan biaya.
- FE-AC-5: Binding template: semua placeholder wajib dipetakan, preview menampilkan contoh hasil.
- FE-AC-6: Budget: progress bar sesuai level warna. Menyimpan "tanpa batas" mengirim `monthlyLimit: null`.
- FE-AC-7: Inbox Cloud dengan window tertutup: composer terkunci, Kirim Template berfungsi, `BUDGET_EXCEEDED` tampil inline.
- FE-AC-8: Centang berubah ✓ → ✓✓ → biru secara realtime, tidak pernah turun. FAILED menampilkan tooltip error.
- FE-AC-9: Detail order menampilkan status follow-up. Kirim Ulang hanya muncul untuk `BLOCKED_BUDGET`/`FAILED`.
- FE-AC-10: Banner budget/terputus muncul realtime untuk workspace aktif dan hilang saat ganti workspace.
- FE-AC-11: ADMIN tidak melihat menu Pengaturan, tetapi melihat `/biaya-whatsapp` (read-only) untuk workspace Cloud. CS tidak melihat keduanya.
- FE-AC-12: Workspace Gateway: inbox, pesanan, dan campaign tidak berubah perilakunya (regresi).

## 11. Enum Reference (label UI)

| Enum | Label |
|---|---|
| `GOWA` | WhatsApp Gateway |
| `CLOUD_API` | WhatsApp Cloud API |
| `FOLLOWUP-COD` / `FOLLOWUP-TRANSFER` | Follow-up COD / Follow-up Transfer |
| `CONFIRMATION-COD` / `CONFIRMATION-TRANSFER` | Konfirmasi COD / Konfirmasi Transfer |
| `TOKEN_INVALID` | Token tidak valid / kedaluwarsa |
| `PERMISSION` | Izin akses kurang |
| `RESTRICTED` | Akun dibatasi Meta |
| `WEBHOOK_NOT_CONFIGURED` | Webhook belum terpasang |
| `BLOCK_PAID` / `ALERT_ONLY` | Blokir pesan berbayar / Hanya peringatan |
| `marketing` / `utility` / `authentication` / `service` | Marketing / Utility / Autentikasi / Layanan |
| `CHAT_AGENT` / `BOT` / `FOLLOWUP` / `CONFIRMATION` / `TEMPLATE_MANUAL` / `BLAST` | Agent / Bot / Follow-up / Konfirmasi / Template manual / Blast |
| Error code | Pesan dari PRD backend §12 (pakai `message` backend; fallback ke tabel itu) |
