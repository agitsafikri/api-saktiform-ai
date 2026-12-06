# Dokumentasi Integrasi API WhatsApp: Everpro Chat Open API

> Sumber: https://developer.everpro.id/chat/ (Everpro Chat Open API v1.0.0, spesifikasi OpenAPI 3.0)
> Dirangkum: 1 Desember 2026

---

## Daftar Isi

1. [Ringkasan](#1-ringkasan)
2. [Konvensi Umum](#2-konvensi-umum)
3. [Auth](#3-auth)
4. [Device](#4-device)
5. [Division](#5-division)
6. [Template](#6-template)
7. [Message](#7-message)
8. [Flow (WhatsApp Flow)](#8-flow-whatsapp-flow)
9. [Room](#9-room)
10. [Callback / Webhook](#10-callback--webhook)
11. [Keamanan Callback (Signature & Enkripsi)](#11-keamanan-callback)
12. [Flow Token](#12-flow-token)
13. [Daftar Cepat Endpoint](#13-daftar-cepat-endpoint)

---

## 1. Ringkasan

Everpro Chat Open API adalah REST API publik dari Everpro untuk partner yang ingin menghubungkan sistemnya dengan Everpro Chat (WhatsApp Business). Dengan API ini partner bisa:

- mengambil token akses (`client_key` + `client_secret` diberikan oleh Everpro)
- melihat device (nomor WhatsApp pengirim), divisi, dan template pesan
- mengirim pesan template, pesan balasan (teks/media), dan pesan interaktif (button, CTA URL, WhatsApp Flow)
- sinkronisasi template dan WhatsApp Flow dari Meta
- melihat detail room dan meng-assign room ke divisi
- menerima event lewat callback (webhook) ke URL milik partner

**Alur dasar kirim pesan template:**

```
Partner                                   Everpro
  | -- POST /auth/v2/token ----------------> |   (dapat Bearer token, berlaku 24 jam)
  | -- GET  /chat/v1/device/list ----------> |   (opsional, kalau nomor device belum diketahui)
  | -- GET  /chat/v1/message/template -----> |   (opsional, kalau template_key belum diketahui)
  | -- POST /chat/v1/message/template/send > |   (kirim pesan, dapat message_status_id)
  | <-- callback broadcast_delivery_status - |   (status: success/delivered/read/failed...)
```

---

## 2. Konvensi Umum

### Base URL

| Lingkungan | URL |
|---|---|
| Sandbox | `https://client-api-sandbox.everpro.id` |
| Production | Tidak dicantumkan di dokumentasi publik; minta ke Everpro |

### Autentikasi

Semua endpoint kecuali `POST /auth/v2/token` membutuhkan header:

```
Authorization: Bearer <token>
Content-Type: application/json
```

### Batasan

- **Rate limit:** 1000 request per menit per alamat IP
- **Masa berlaku token:** 24 jam (`expires: 86400` detik). Simpan token lalu perbarui sebelum kedaluwarsa.
- **Sync Flow:** maksimal 1 kali setiap 30 menit per akun (cooldown dipakai bersama dengan dashboard)

### Idempotensi

Beberapa endpoint POST menerima header opsional `X-Request-Id` untuk pengecekan idempotensi, yaitu:
`/chat/v1/message/template/sync`, `/chat/v1/message/reply/send`, `/chat/v1/message/interactive/send`, `/chat/v1/room/{id}/assign`.
Gunakan ID unik (misalnya UUID) per operasi supaya retry tidak mengirim pesan dua kali.

### Format nomor & identitas pelanggan

- Nomor telepon: format `628XXXXXXXXXXX` (tanpa `+`, tanpa `0` di depan)
- `customer_bsuid`: ID pelanggan eksternal dari Meta Business Portfolio, format `{ISO_CODE}.{id}`, contoh `ID.123456`. Dipakai sebagai alternatif nomor telepon (saling eksklusif dengan `customer_phone_number`).

### Envelope respons standar

Sebagian besar endpoint membalas dengan struktur berikut:

```json
{
  "data": {},
  "message": "success create/get ...",
  "metadata": null,
  "request_id": "019564e5-8ab3-7bbe-98dc-164750ec045e",
  "status": "success",
  "status_code": 200,
  "timestamp": "2022-04-14T05:55:35.006Z"
}
```

| Field | Tipe | Keterangan |
|---|---|---|
| `data` | any | Isi respons, berbeda per endpoint, bisa `null` |
| `message` | string | Pesan tambahan terkait hasil pemanggilan |
| `metadata` | object/null | Info paginasi untuk endpoint list: `page`, `page_size`, `total_data`, `total_page` |
| `request_id` | string | ID unik request (UUID v7) dari Everpro; simpan untuk keperluan tracing/support |
| `status` | string | Status dalam teks (`success`, `bad request`, `unauthorized`, ...) |
| `status_code` | integer | Kode HTTP |
| `timestamp` | string | Waktu pemanggilan (UTC, ISO 8601) |

### Kode error umum

| Kode | Arti | Contoh `message` |
|---|---|---|
| `400` | Bad Request (validasi gagal, sesi 24 jam tidak aktif, dll.) | `x_field is mandatory` |
| `401` | Unauthorized (token salah/kedaluwarsa) | `invalid authorization` |
| `404` | Not Found (device/room/flow/data tidak ditemukan) | `x_data not found` |
| `422` | Unprocessable Entity (khusus interactive send: flow belum published) | `flow is not published` |
| `429` | Too Many Requests (khusus flow sync: masih cooldown) | lihat `data.retry_after_seconds` |
| `500` | Internal Server Error | `unknown method XMethod for service XService` |

Respons error memakai envelope yang sama dengan `data` biasanya `null`.

---

## 3. Auth

### 3.1 Generate Token v2

`POST /auth/v2/token` (tanpa token)

Mengambil access token. `client_key` dan `client_secret` didapat dari Everpro.

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `client_key` | string | Ya | Client key dari Everpro |
| `client_secret` | string | Ya | Client secret dari Everpro |

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/auth/v2/token \
  --header 'content-type: application/json' \
  --data '{"client_key":"<CLIENT_KEY>","client_secret":"<CLIENT_SECRET>"}'
```

**Response 200**

| Field | Tipe | Keterangan |
|---|---|---|
| `data.token` | string | Access token, wajib dikirim di setiap request API |
| `data.token_type` | string | `Bearer` |
| `data.expires` | integer | Masa berlaku token dalam detik (`86400`) |

```json
{
  "data": {
    "expires": 86400,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer"
  },
  "message": "success create/get ...",
  "metadata": null,
  "request_id": "019564e5-8ab3-7bbe-98dc-164750ec045e",
  "status": "success",
  "status_code": 200,
  "timestamp": "2022-04-14T05:55:35.006Z"
}
```

Error: `400`, `401`, `404`, `500`

---

## 4. Device

### 4.1 Get Device List

`GET /chat/v1/device/list` (butuh Bearer token)

Mengambil daftar device, yaitu nomor WhatsApp pengirim yang terhubung ke akun.

**Query parameter**

| Nama | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `phone_number` | string | | Filter berdasarkan nomor device |

```bash
curl --request GET \
  --url 'https://client-api-sandbox.everpro.id/chat/v1/device/list?phone_number=628100000000' \
  --header 'Authorization: Bearer <TOKEN>'
```

**Response 200: `data[]`**

| Field | Tipe | Keterangan |
|---|---|---|
| `device_key` | string | Key device, contoh `oyey0yyVR` |
| `device_name` | string | Nama device |
| `is_active` | boolean | Device aktif atau tidak |
| `phone_number` | string | Nomor device, contoh `628100000000` |
| `status` | string | Status device, contoh `otp_done` |

```json
{
  "data": [
    {
      "device_key": "oyey0yyVR",
      "device_name": "device 1",
      "is_active": true,
      "phone_number": "628100000000",
      "status": "otp_done"
    }
  ],
  "message": "success create/get ...",
  "metadata": { "page": 1, "page_size": 10, "total_data": 1, "total_page": 1 },
  "request_id": "019564e5-8ab3-7bbe-98dc-164750ec045e",
  "status": "success",
  "status_code": 200,
  "timestamp": "2022-04-14T05:55:35.006Z"
}
```

Error: `400`, `401`, `404`, `500`

---

## 5. Division

### 5.1 Get Division List

`GET /chat/v1/division` (butuh Bearer token)

Mengambil daftar divisi chat, bisa sekaligus dengan jumlah agen per divisi.

**Query parameter**

| Nama | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `search` | string | | Filter nama divisi |
| `page` | integer | | Halaman, harus > 0. Default `1` |
| `page_size` | integer | | Ukuran halaman, maks `50`. Default `10` |
| `show_total_agent` | boolean | | Sertakan jumlah agen per divisi. Default `false` |
| `is_default` | boolean | | Filter divisi default |

```bash
curl --request GET \
  --url 'https://client-api-sandbox.everpro.id/chat/v1/division?page=1&page_size=10&show_total_agent=true' \
  --header 'Authorization: Bearer <TOKEN>'
```

**Response 200: `data[]`**

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string | ID divisi (UUID), dipakai di Assign Room |
| `name` | string | Nama divisi |
| `is_default` | boolean | Divisi default atau bukan |
| `total_agent` | integer | Jumlah agen (jika `show_total_agent=true`) |

```json
{
  "data": [
    { "id": "019564e5-8ab3-7bbe-98dc-164750ec045e", "is_default": false, "name": "Sales", "total_agent": 3 }
  ],
  "metadata": { "page": 1, "page_size": 10, "total_data": 1, "total_page": 1 },
  "status": "success",
  "status_code": 200
}
```

Error: `400`, `401`, `404`, `500`

---

## 6. Template

### 6.1 Get Message Template

`GET /chat/v1/message/template` (butuh Bearer token)

Mengambil daftar template pesan WhatsApp.

**Query parameter**

| Nama | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `name` | string | | Nama template |
| `category` | string | | `MARKETING`, `UTILITY`, `AUTHENTICATION` |
| `status` | string | | `REJECTED`, `PENDING`, `APPROVED` |
| `template_key` | string | | Key template |
| `device_phone_number` | string | | Nomor device, contoh `628000000000` |
| `page` | integer | | Default `1` |
| `page_size` | integer | | Default `10` |
| `sort_by` | string | | Default `meta_created_at` |
| `sort_direction` | string | | `ASC` / `DESC` (default `DESC`) |

```bash
curl --request GET \
  --url 'https://client-api-sandbox.everpro.id/chat/v1/message/template?status=APPROVED&device_phone_number=628000000000' \
  --header 'Authorization: Bearer <TOKEN>'
```

**Response 200: `data[]`**

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string | ID template |
| `name` | string | Nama template |
| `category` | string | Kategori template |
| `meta_created_at`, `meta_updated_at` | string | Waktu dibuat/diubah di Meta |
| `meta_created_by_name`, `meta_updated_by_name` | string | Pembuat/pengubah |
| `devices[]` | array | Device yang memakai template (`device_key`, `device_name`, `is_active`, `phone_number`, `status`) |
| `details[]` | array | Detail per bahasa (lihat di bawah) |

**Struktur `details[]`**

| Field | Tipe | Keterangan |
|---|---|---|
| `key` | string | **`template_key`** yang dipakai saat kirim pesan |
| `language` | string | Bahasa template |
| `status` | string | Status persetujuan |
| `status_reason` | string | Alasan status (mis. alasan ditolak) |
| `message_send_ttl_seconds` | integer | TTL pengiriman pesan |
| `header` | object | `type`, `content`, `param_list[]`, `mapping_param` |
| `body` | object | `content`, `param_list[]`, `mapping_param` |
| `footer` | object | `content` |
| `buttons[]` | array | `index`, `type`, `text`, `value`, `button_icon`, `param_list[]`, `mapping_param`, `properties` (`button_icon`, `country_code_name`, `example[]`) |
| `cards[]` | array | Untuk template carousel: `index`, `header`, `body`, `buttons[]` (struktur sama seperti di atas) |

Error: `400`, `401`, `404`, `500`

### 6.2 Sync Message Template

`POST /chat/v1/message/template/sync` (butuh Bearer token)

Menyinkronkan template dari provider (Meta) ke Everpro.

**Header:** `X-Request-Id` (opsional, untuk idempotensi)

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `template_name` | string | Ya | Sinkronkan template yang namanya cocok. Minimal 3 karakter |

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/chat/v1/message/template/sync \
  --header 'Authorization: Bearer <TOKEN>' \
  --header 'X-Request-Id: <UUID>' \
  --header 'content-type: application/json' \
  --data '{"template_name":"order_confirmation"}'
```

**Response 200:** envelope standar dengan `data: null`.

Error: `400`, `401`, `500`

---

## 7. Message

### 7.1 Send Message with Template

`POST /chat/v1/message/template/send` (butuh Bearer token)

Mengirim pesan template dari device tertentu ke nomor pelanggan. Ini satu-satunya cara memulai percakapan di luar sesi 24 jam.

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `device_phone_number` | string | Ya | Nomor device pengirim, format `628XXXXXXXXXXX` |
| `template_key` | string | Ya | Key template (`details[].key` dari Get Message Template) |
| `customer_phone_number` | string | Salah satu* | Nomor penerima. Saling eksklusif dengan `customer_bsuid` |
| `customer_bsuid` | string | Salah satu* | BSUID penerima, contoh `ID.123456`. Saling eksklusif dengan `customer_phone_number` |
| `header_params` | object | | Parameter header template. Wajib jika header punya parameter. Contoh `{"1": "John Doe"}` |
| `body_params` | object | | Parameter body template. Wajib jika body punya parameter. Template **authentication**: key hanya `otp`, contoh `{"otp": "ABC123"}`. Template lain: key sesuai nomor parameter, contoh `{"1": "John Doe", "2": "Product A"}` |
| `button_params` | array | | Parameter tombol dinamis (mis. URL `https://everpro.id/service/{{1}}`) |
| `button_params[].index` | string | | Index tombol, contoh `"0"` |
| `button_params[].parameters[].type` | string | | Contoh `text` |
| `button_params[].parameters[].value` | string | | Nilai pengganti `{{1}}`, contoh `chat?filter=yes` |
| `card_params` | object | | Parameter kartu (template carousel), key = index kartu. Contoh `{"1": {"body_params": {"1": "Product A"}}}` |

\* Isi salah satu, `customer_phone_number` atau `customer_bsuid`.

**Contoh request**

```json
{
  "device_phone_number": "628100000000",
  "customer_phone_number": "6281300000000",
  "template_key": "aBC123xyz",
  "header_params": { "1": "John Doe" },
  "body_params": { "1": "John Doe", "2": "Product A" },
  "button_params": [
    { "index": "0", "parameters": [ { "type": "text", "value": "chat?filter=yes" } ] }
  ]
}
```

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/chat/v1/message/template/send \
  --header 'Authorization: Bearer <TOKEN>' \
  --header 'content-type: application/json' \
  --data '{"device_phone_number":"628100000000","customer_phone_number":"6281300000000","template_key":"aBC123xyz","body_params":{"1":"John Doe","2":"Product A"}}'
```

**Response 200**

| Field | Tipe | Keterangan |
|---|---|---|
| `message_status_id` | string | ID status pesan. Nilai yang sama muncul di callback `broadcast_delivery_status` |
| `status` | string | Status awal pengiriman |
| `reason` | object | `{ "string": "...", "valid": bool }`, berisi alasan jika ada |

```json
{
  "message_status_id": "56b3197c-acef-46f8-9367-79dee74c2a95",
  "reason": { "string": "", "valid": false },
  "status": "requesting"
}
```

> Catatan: menurut skema dokumentasi, respons endpoint ini ditampilkan tanpa envelope standar. Saat implementasi, cek juga kemungkinan field ini dibungkus di dalam `data`.

Error: `400`, `401`, `404`, `500`

### 7.2 Send Reply Message

`POST /chat/v1/message/reply/send` (butuh Bearer token)

Mengirim pesan balasan bebas (free-form) berupa teks atau media. Pelanggan harus punya **sesi 24 jam yang aktif**.

**Header:** `X-Request-Id` (opsional, untuk idempotensi)

**Cara menentukan tujuan** (pilih salah satu):
- `room_id`, **atau**
- `device_phone_number` + (`customer_phone_number` **atau** `customer_bsuid`)

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `type` | string | Ya | `text`, `audio`, `document`, `video`, `image` |
| `room_id` | string | Kondisional | Wajib jika device + customer tidak diisi |
| `device_phone_number` | string | Kondisional | Nomor device pengirim. Saling eksklusif dengan `room_id` |
| `customer_phone_number` | string | Kondisional | Nomor penerima. Saling eksklusif dengan `room_id` dan `customer_bsuid` |
| `customer_bsuid` | string | Kondisional | BSUID penerima. Saling eksklusif dengan `room_id` dan `customer_phone_number` |
| `quoted_message_id` | string | | ID pesan yang dibalas (quote) |
| `text.body` | string | Ya jika `type=text` | Isi teks |
| `image.url` | string | Ya jika `type=image` | Ekstensi: png, jpg, jpeg, gif, webp, heic. Maks **5 MB** |
| `image.caption`, `image.filename` | string | | Caption & nama file |
| `video.url` | string | Ya jika `type=video` | Ekstensi: mp4, mkv, mov, 3gp. Maks **16 MB** |
| `video.caption`, `video.filename` | string | | |
| `audio.url` | string | Ya jika `type=audio` | Ekstensi: mp3, m4a, ogg, aac, amr, opus. Maks **16 MB** |
| `audio.filename` | string | | |
| `document.url` | string | Ya jika `type=document` | Ekstensi: pdf, doc, docx, xls, xlsx, ppt, pptx, txt, json, csv. Maks **100 MB** |
| `document.caption`, `document.filename` | string | | |

**Contoh: teks via room_id**

```json
{
  "room_id": "05451321-18e1-4bfa-aa22-dfd0080cc120",
  "type": "text",
  "text": { "body": "Hello World" }
}
```

**Contoh: gambar via nomor**

```json
{
  "device_phone_number": "6281232323233",
  "customer_phone_number": "6281232323235",
  "type": "image",
  "image": { "url": "https://example.com/image.png", "caption": "Image caption", "filename": "image.png" }
}
```

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/chat/v1/message/reply/send \
  --header 'Authorization: Bearer <TOKEN>' \
  --header 'X-Request-Id: <UUID>' \
  --header 'content-type: application/json' \
  --data '{"room_id":"05451321-18e1-4bfa-aa22-dfd0080cc120","type":"text","text":{"body":"Hello World"}}'
```

**Response 200**

```json
{
  "created_at": "2026-08-10T08:51:22.000Z",
  "customer_conversation_id": "06a71a04-609a-7ede-8000-8423708109be",
  "message_id": "b1d8c9c6-3e2f-4d5a-8b7c-1a2b3c4d5e6f",
  "room_id": "5f391b94-108b-48f2-b145-9cdc23608aa4",
  "session_id": "06a7a7e6-806a-79ed-8000-e625a2fb291f",
  "status": "sending"
}
```

Error: `400` (termasuk sesi 24 jam tidak aktif), `401`, `404`, `500`

### 7.3 Send Interactive Message

`POST /chat/v1/message/interactive/send` (butuh Bearer token)

Mengirim pesan interaktif. Ini juga pesan free-form, jadi butuh **sesi 24 jam aktif**.

**Jenis tombol** (tidak boleh dicampur dalam satu pesan):

| Tipe | Jumlah tombol | Keterangan |
|---|---|---|
| `reply` | 1–10 | Tombol balasan cepat |
| `cta_url` | tepat 1 | Tombol link ke URL |
| `flow` | tepat 1 | Membuka WhatsApp Flow (form di dalam chat) |

**Header:** `X-Request-Id` (opsional)

**Tujuan:** `room_id` **atau** `device_phone_number` + (`customer_phone_number` / `customer_bsuid`), aturannya sama seperti Send Reply Message.

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `body.text` | string | Ya | Teks utama pesan |
| `buttons[]` | array | Ya | Daftar tombol |
| `buttons[].type` | string | Ya | `reply`, `cta_url`, `flow` |
| `buttons[].text` | string | Ya | Label tombol, maks **20 karakter**, unik dalam pesan. Untuk `cta_url` jadi label link; untuk `flow` jadi label call-to-action |
| `buttons[].id` | string | | ID tombol (unik dalam pesan); dikembalikan di callback saat pelanggan menekan tombol |
| `buttons[].url` | string | Ya untuk `cta_url` | URL tujuan |
| `buttons[].flow_id` | string | Ya untuk `flow` | Meta flow id dari `GET /chat/v1/flows`. Flow harus **published** dan milik WABA device pengirim |
| `buttons[].flow_action_payload.screen` | string | | ID screen awal flow, contoh `DATA_DIRI` |
| `buttons[].flow_action_payload.data` | object | | Data awal untuk screen tersebut |
| `header` | object | | Opsional. `header.type` menentukan isi yang dipakai |
| `header.type` | string | Ya jika header diisi | `text`, `image`, `video`, `document` |
| `header.text` | string | | Wajib jika `type=text` |
| `header.image.url` / `.caption` | string | | Wajib jika `type=image` (maks 5 MB) |
| `header.video.url` / `.caption` | string | | Wajib jika `type=video` (maks 16 MB) |
| `header.document.url` / `.caption` | string | | Wajib jika `type=document` (maks 100 MB) |
| `footer.text` | string | | Teks footer |
| `room_id`, `device_phone_number`, `customer_phone_number`, `customer_bsuid` | string | Kondisional | Lihat aturan tujuan di atas |

**Contoh: tombol reply**

```json
{
  "room_id": "05451321-18e1-4bfa-aa22-dfd0080cc120",
  "header": { "type": "text", "text": "Konfirmasi Pesanan" },
  "body": { "text": "Apakah pesanan Anda sudah sesuai?" },
  "footer": { "text": "Balas dengan tombol di bawah" },
  "buttons": [
    { "type": "reply", "id": "btn-yes", "text": "Ya" },
    { "type": "reply", "id": "btn-no", "text": "Tidak" }
  ]
}
```

**Contoh: CTA URL**

```json
{
  "device_phone_number": "6281232323233",
  "customer_phone_number": "6281232323235",
  "body": { "text": "Lacak pesanan Anda di sini" },
  "buttons": [
    { "type": "cta_url", "text": "Lacak Pesanan", "url": "https://everpro.id/order/123" }
  ]
}
```

**Contoh: WhatsApp Flow**

```json
{
  "room_id": "05451321-18e1-4bfa-aa22-dfd0080cc120",
  "body": { "text": "Silakan isi data diri Anda" },
  "buttons": [
    {
      "type": "flow",
      "text": "Isi Form",
      "flow_id": "1234567890123456",
      "flow_action_payload": { "screen": "DATA_DIRI", "data": {} }
    }
  ]
}
```

**Urutan pengecekan untuk pesan `flow`** (error pertama yang ditemukan dikembalikan):
1. Flow milik WABA device pengirim → jika tidak: `404` `flow not found for this WABA`
2. Flow sudah published → jika tidak: `422` `flow is not published`
3. Sesi 24 jam pelanggan aktif → jika tidak: `400` (error sesi yang sama dengan pesan interaktif lainnya)

**Response 200**

```json
{
  "created_at": "2026-08-10T08:51:22.000Z",
  "customer_conversation_id": "06a71a04-609a-7ede-8000-8423708109be",
  "flow_token": "eyJhbGciOiJIUzI1NiIsImtpZCI6ImNsaWVudCJ9.eyJvd25lcl9pZCI6Ii4uLiJ9.c2lnbmF0dXJl",
  "message_id": "b1d8c9c6-3e2f-4d5a-8b7c-1a2b3c4d5e6f",
  "room_id": "5f391b94-108b-48f2-b145-9cdc23608aa4",
  "session_id": "06a7a7e6-806a-79ed-8000-e625a2fb291f",
  "status": "sending"
}
```

`flow_token` hanya ada untuk pesan bertipe `flow` (lihat [bagian 12](#12-flow-token)).

Error: `400`, `401`, `404` (device/room/flow tidak ditemukan), `422` (flow belum published), `500`

---

## 8. Flow (WhatsApp Flow)

WhatsApp Flow adalah form yang terbuka di dalam chat pelanggan. Langkah mengirimnya:

1. `GET /chat/v1/flows` untuk melihat flow milik nomor WhatsApp. Hanya flow berstatus `published` yang bisa dikirim. Kalau daftar belum terbaru, panggil dulu `POST /chat/v1/flows/sync`.
2. `POST /chat/v1/message/interactive/send` dengan satu tombol bertipe `flow` dan `flow_id` dari langkah 1.
3. Jawaban pelanggan masuk lewat callback `inbound_message` dengan `reply_data.type = flow_result`.

### 8.1 Sync Flows

`POST /chat/v1/flows/sync` (butuh Bearer token)

Memulai sinkronisasi WhatsApp Flow dari nomor-nomor official akun. Sinkronisasi berjalan di background per WABA, jadi respons hanya memberi tahu proses apa yang dimulai, bukan hasilnya. Ambil hasilnya lewat Get Flow List. **Cooldown 30 menit** per akun (berbagi dengan dashboard).

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `is_all` | boolean | | `true` = sinkronkan semua nomor official; `device_phone_numbers` diabaikan |
| `device_phone_numbers` | array of string | Kondisional | Wajib jika `is_all=false`. Maks 100 nomor |

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/chat/v1/flows/sync \
  --header 'Authorization: Bearer <TOKEN>' \
  --header 'content-type: application/json' \
  --data '{"device_phone_numbers":["6281200000000"],"is_all":false}'
```

**Response 202 (Accepted) / 429 (cooldown): `data`**

| Field | Tipe | Keterangan |
|---|---|---|
| `status` | string | `accepted` (sync dimulai) atau `cooldown` (terlalu sering) |
| `retry_after_seconds` | integer | Detik yang harus ditunggu. `null` kecuali `status=cooldown` |
| `results[]` | array | Satu hasil per WABA |
| `results[].waba_id` | string | ID WABA di Meta |
| `results[].device_phone_numbers` | array | Nomor device milik WABA ini |
| `results[].status` | string | `in_progress` atau `failed` |
| `results[].error` | string | Alasan gagal (hanya jika `failed`), contoh `meta request failed` |
| `results[].started_at` | string | Waktu sync dimulai, `null` jika gagal |
| `results[].last_synced_at` | string | Terakhir kali flow WABA ini disinkronkan, `null` jika belum pernah |

```json
{
  "data": {
    "status": "accepted",
    "retry_after_seconds": null,
    "results": [
      {
        "waba_id": "1029384756",
        "device_phone_numbers": ["6281200000000"],
        "status": "in_progress",
        "error": null,
        "started_at": "2026-10-19T03:00:00.000Z",
        "last_synced_at": "2026-10-18T16:00:12.000Z"
      }
    ]
  },
  "status": "success",
  "status_code": 202
}
```

Error: `400`, `401`, `404`, `429`, `500`

### 8.2 Get Flow List

`GET /chat/v1/flows` (butuh Bearer token)

Mengambil daftar WhatsApp Flow milik sebuah device.

**Query parameter**

| Nama | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `device_phone_number` | string | **Ya** | Nomor device, contoh `628000000000` |
| `name` | string | | Filter nama flow |
| `status` | string | | `draft`, `published`, `throttled`, `blocked`, `deprecated` |
| `page` | integer | | > 0, default `1` |
| `page_size` | integer | | Default `10` |
| `sort_by` | string | | `id`, `name`, `status`, `last_synced_at`, `meta_created_at` |
| `sort_direction` | string | | `ASC` / `DESC` (default `DESC`) |

```bash
curl --request GET \
  --url 'https://client-api-sandbox.everpro.id/chat/v1/flows?device_phone_number=628000000000&status=published' \
  --header 'Authorization: Bearer <TOKEN>'
```

**Response 200: `data[]`**

| Field | Tipe | Keterangan |
|---|---|---|
| `flow_id` | string | Flow id di Meta (kosong jika lookup ke provider tidak tersedia) |
| `name` | string | Nama flow |
| `status` | string | `draft`, `published`, `throttled`, `blocked`, `deprecated` |
| `categories` | array of string | Kategori flow, contoh `SIGN_UP` |
| `last_synced_at` | string | Terakhir disinkronkan dari provider |

```json
{
  "data": [
    {
      "categories": ["SIGN_UP"],
      "flow_id": "1234567890123456",
      "last_synced_at": "2026-08-10T08:51:22.000Z",
      "name": "onboarding_flow",
      "status": "published"
    }
  ],
  "metadata": { "page": 1, "page_size": 10, "total_data": 1, "total_page": 1 },
  "status": "success",
  "status_code": 200
}
```

Error: `400`, `401`, `404`, `500`

---

## 9. Room

### 9.1 Get Room Detail

`GET /chat/v1/room/{id}` (butuh Bearer token)

Detail sebuah room chat, termasuk pelanggan pemilik room dan percakapan yang sedang terbuka.

**Path parameter:** `id` (wajib), yaitu Room ID

```bash
curl --request GET \
  --url https://client-api-sandbox.everpro.id/chat/v1/room/0697b2c3-4d5e-7f60-8000-1a2b3c4d5e6f \
  --header 'Authorization: Bearer <TOKEN>'
```

**Response 200: `data`**

| Field | Tipe | Keterangan |
|---|---|---|
| `room_id` | string | ID room |
| `device_phone_number` | string | Nomor device pemilik room |
| `customer_name` | string | Nama pelanggan |
| `customer_phone_number` | string | Nomor pelanggan (`null` jika hanya dikenal lewat BSUID) |
| `customer_bsuid` | string | BSUID pelanggan (`null` jika tidak ada) |
| `customer_conversation_id` | string | ID percakapan yang terbuka (`null` jika tidak ada) |
| `conversation_status` | string | Status percakapan, contoh `open` (`null` jika tidak ada) |
| `last_message_at` | string | Waktu pesan terakhir |

```json
{
  "data": {
    "room_id": "0697b2c3-4d5e-7f60-8000-1a2b3c4d5e6f",
    "device_phone_number": "6281200000000",
    "customer_name": "Budi Santoso",
    "customer_phone_number": "6281300000000",
    "customer_bsuid": "ID.1234567890",
    "customer_conversation_id": "0697b2c3-4d5e-7f60-8000-1a2b3c4d5e70",
    "conversation_status": "open",
    "last_message_at": "2026-10-14T03:04:58.000Z"
  },
  "status": "success",
  "status_code": 200
}
```

Error: `400`, `401`, `404`, `500`

### 9.2 Assign Room

`POST /chat/v1/room/{id}/assign` (butuh Bearer token)

Meng-assign room chat ke sebuah divisi.

**Path parameter:** `id` (wajib), yaitu Room ID
**Header:** `X-Request-Id` (opsional)

**Request body**

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `division_id` | string | Ya | ID divisi tujuan (dari Get Division List) |
| `reason` | string | | Alasan assignment, contoh `manual reassignment` |

```bash
curl --request POST \
  --url https://client-api-sandbox.everpro.id/chat/v1/room/0697b2c3-4d5e-7f60-8000-1a2b3c4d5e6f/assign \
  --header 'Authorization: Bearer <TOKEN>' \
  --header 'X-Request-Id: <UUID>' \
  --header 'content-type: application/json' \
  --data '{"division_id":"3d0a8c9e-4f1b-4a6c-9d2e-5f7b8a9c0d1e","reason":"manual reassignment"}'
```

**Response 200:** envelope standar dengan `data: null`.

Error: `400`, `401`, `404`, `500`

---

## 10. Callback / Webhook

URL callback diatur di **Everpro Chat Dashboard → halaman `API/App Integration`**. Everpro akan mengirim `HTTP POST` ke URL partner setiap kali event terjadi.

### Header yang dikirim Everpro (semua callback)

| Header | Keterangan |
|---|---|
| `x-everpro-signature` | HMAC SHA256 (hex) dari raw request body dengan callback key; lihat [bagian 11](#11-keamanan-callback) |
| `user-agent` | Selalu `everpro` |

### Struktur payload umum

```json
{
  "id": "<id event callback>",
  "user_id": "<everpro user id>",
  "timestamp": "<ISO 8601>",
  "event": "<nama event>",
  "data": { "...": "..." },
  "encrypted_data": "<AES-256-GCM, base64>"
}
```

- `data`: data plain. **Deprecated**, akan dihapus setelah masa transisi.
- `encrypted_data`: data terenkripsi; setelah didekripsi strukturnya sama dengan `data`.
- Event baru hanya mengirim `encrypted_data`. Event lama mengirim keduanya untuk sementara.

### Respons yang diharapkan

Endpoint partner **wajib membalas HTTP `200`**. Jika tidak, Everpro akan mengulang (retry) pengiriman callback. Karena itu handler sebaiknya idempoten (deduplikasi memakai `id` event).

### Daftar event

| `event` | `data.event_type` | Kapan dikirim |
|---|---|---|
| `broadcast_delivery_status` | | Status pesan template/broadcast berubah |
| `first_inbound_message` | | Pesan pertama dari pelanggan (customer-initiated) |
| `first_reply_by_agent` | | Agen membalas pertama kali di percakapan aktif |
| `conversation_closed` | | Percakapan ditutup |
| `inbound_message` | | Setiap pesan masuk dari pelanggan (termasuk jawaban WhatsApp Flow) |
| `agent_replies` | | Setiap balasan agen di percakapan aktif |
| `system_event` | `agent_assignment` | Assign/unassign/handover agen |
| `system_event` | `message_delivery_status` | Status pengiriman pesan keluar dari agen/owner berubah |

Field yang muncul di hampir semua event (`data.*`): `room_id`, `customer_conversation_id`, `customer_phone_number`, `customer_bsuid` (hanya ada jika pelanggan dikenali lewat BSUID), `device_phone_number`.

Nilai `actor_role` di semua event: `owner`, `supervisor`, `agent`.

Nilai `message_content_type`: `text`, `audio`, `document`, `video`, `image`, `sticker`, `button`, `location`, `interactive`, `contacts`.

### 10.1 `broadcast_delivery_status`

| Field `data` | Keterangan |
|---|---|
| `message_status_id` | Sama dengan `message_status_id` dari respons Send Message with Template |
| `broadcast_name` | Nama broadcast (bisa kosong) |
| `customer_phone_number`, `customer_bsuid`, `device_phone_number`, `customer_conversation_id` | Identitas |
| `status` | `requesting`, `processing`, `success`, `delivered`, `read`, `failed`, `canceled` |
| `message_created_at` | Waktu pesan dibuat |
| `message_status_updated_at` | Waktu status berubah |

```json
{
  "id": "5e1c69e4-8458-414d-8680-058fcad6a3cc",
  "user_id": "6aed6767-2b40-4526-bf8b-4221b9bd9b02",
  "timestamp": "2025-10-15T10:30:00.000Z",
  "event": "broadcast_delivery_status",
  "data": {
    "message_status_id": "56b3197c-acef-46f8-9367-79dee74c2a95",
    "broadcast_name": "",
    "customer_phone_number": "6281100000",
    "device_phone_number": "62811989719",
    "customer_conversation_id": "42c3197c-acef-46f8-9367-79dee74c2a95",
    "status": "delivered",
    "message_created_at": "2026-05-12T08:00:00.000Z",
    "message_status_updated_at": "2026-05-12T08:00:05.000Z"
  },
  "encrypted_data": "<...>"
}
```

### 10.2 `first_inbound_message`

| Field `data` | Keterangan |
|---|---|
| `room_id`, `customer_conversation_id`, `customer_phone_number`, `customer_bsuid`, `device_phone_number` | Identitas |
| `message_id` | ID pesan |
| `message_created_at` | Waktu pesan dibuat |

### 10.3 `first_reply_by_agent`

| Field `data` | Keterangan |
|---|---|
| Identitas (`room_id`, `customer_conversation_id`, dst.) | |
| `message_id` | ID pesan balasan |
| `actor_email`, `actor_name`, `actor_role` | Agen yang membalas |
| `replied_at` | Waktu balasan |

### 10.4 `conversation_closed`

| Field `data` | Keterangan |
|---|---|
| Identitas | |
| `notes` | Catatan penutupan, contoh `conversation done` |
| `closed_at` | Waktu ditutup |
| `actor_email`, `actor_name`, `actor_role` | Yang menutup percakapan |

### 10.5 `inbound_message`

Setiap pesan dari pelanggan. Event ini juga membawa **jawaban WhatsApp Flow**; tidak ada event terpisah untuk itu.

| Field `data` | Keterangan |
|---|---|
| Identitas | |
| `message_id`, `message_created_at` | |
| `quoted_message_id` | ID pesan yang di-quote pelanggan |
| `message_content_type` | Lihat daftar nilai di atas |
| `text_content` | Isi teks |
| `media_url`, `filename` | Untuk pesan media |
| `reply_data` | Ada jika pesan adalah respons atas pesan interaktif |
| `reply_data.type` | `button_reply`, `list_reply`, `flow_result` |
| `reply_data.id` | ID tombol/list yang dipilih. Untuk `flow_result`: Meta flow id (string kosong jika tidak cocok dengan flow yang dikirim Everpro) |
| `reply_data.title` | Teks tombol/list. Untuk `flow_result`: nama flow (atau kosong) |
| `reply_data.flow_result` | Hanya ada jika `type=flow_result` |
| `…flow_result.flow_id` / `flow_name` | `null` jika tidak bisa dicocokkan |
| `…flow_result.flow_token` | Sama dengan `flow_token` dari respons kirim flow |
| `…flow_result.submitted_at` | Waktu submit |
| `…flow_result.response` | Jawaban mentah dari Meta (`response_json` tanpa `flow_token`), key = nama field flow apa adanya (tidak diubah ke snake_case) |
| `…flow_result.screens[]` | Jawaban yang mudah dibaca per screen: `index`, `title`, `fields[]` (`index`, `label`, `value`) |

> **Perubahan penting:** dulu submission flow memakai `reply_data.type = nfm_reply` (dengan `id` dan `title` kosong). Sekarang menjadi `flow_result`. Jika kode Anda masih mengecek `nfm_reply`, ganti ke `flow_result`.

**Contoh jawaban flow:**

```json
{
  "id": "5e1c69e4-8458-414d-8680-058fcad6a3cc",
  "user_id": "6aed6767-2b40-4526-bf8b-4221b9bd9b02",
  "timestamp": "2025-10-15T10:30:00.000Z",
  "event": "inbound_message",
  "encrypted_data": "<...>",
  "data": {
    "room_id": "56b3197c-acef-46f8-9367-79dee74c2a95",
    "customer_conversation_id": "42c3197c-acef-46f8-9367-79dee74c2a95",
    "customer_phone_number": "6281100000",
    "device_phone_number": "62811989719",
    "message_id": "a236b376-8522-454f-ae30-039e36b21776",
    "message_created_at": "2026-05-12T08:00:00.000Z",
    "message_content_type": "interactive",
    "reply_data": {
      "type": "flow_result",
      "id": "1234567890123456",
      "title": "Pendaftaran Pasien",
      "flow_result": {
        "flow_id": "1234567890123456",
        "flow_name": "Pendaftaran Pasien",
        "flow_token": "eyJhbGciOiJIUzI1NiIsImtpZCI6ImNsaWVudCJ9...",
        "submitted_at": "2026-10-14T03:04:58.000Z",
        "response": { "nama_lengkap": "Budi Santoso", "poli": "umum" },
        "screens": [
          {
            "index": 0,
            "title": "Data Diri",
            "fields": [ { "index": 0, "label": "Nama lengkap", "value": "Budi Santoso" } ]
          }
        ]
      }
    }
  }
}
```

### 10.6 `agent_replies`

| Field `data` | Keterangan |
|---|---|
| Identitas | |
| `actor_email`, `actor_name`, `actor_role` | Agen pengirim |
| `message_id`, `replied_at`, `quoted_message_id` | |
| `message_content_type`, `text_content`, `media_url`, `filename` | Isi pesan |
| `template_key` | Jika pesan memakai template |
| `status` | `sending`, `sent`, `delivered`, `read`, `failed` |
| `reason` | Alasan gagal, contoh `insufficient credit` |

### 10.7 `system_event` / `agent_assignment`

| Field `data` | Keterangan |
|---|---|
| Identitas | |
| `event_type` | `agent_assignment` |
| `actor_email`, `actor_name`, `actor_role` | Yang memicu assignment |
| `previous_agent_email`, `previous_agent_name` | Agen sebelumnya |
| `new_agent_email`, `new_agent_name` | Agen baru |
| `division_name` | Divisi agen yang sekarang di-assign |

### 10.8 `system_event` / `message_delivery_status`

Dikirim di bawah event `system_event`; bedakan dengan `data.event_type = message_delivery_status`.

- **Pesan yang dicakup:** semua pesan keluar (termasuk template) yang dikirim oleh `agent`, `supervisor`, atau `owner`. Pesan dari pelanggan, AI agent, bot, dan sistem **tidak** memicu callback ini.
- **Status:** `delivered`, `read`, `failed`, `dropped_by_meta` (Everpro mengirim subset yang dikonfigurasi). Callback ini tidak hanya untuk pesan gagal, jadi selalu baca `status` dulu.
- Pesan template **juga** tetap memicu `broadcast_delivery_status`. Jika berlangganan keduanya, Anda menerima dua callback.

| Field `data` | Keterangan |
|---|---|
| Identitas | |
| `event_type` | `message_delivery_status` |
| `actor_email`, `actor_name`, `actor_role` | Pengirim pesan (bisa kosong jika detail aktor tidak ditemukan) |
| `message_id`, `quoted_message_id` | |
| `meta_created_at` | Waktu pesan dibuat |
| `meta_updated_at` | Waktu status berubah (sama dengan `meta_created_at` jika tidak diketahui) |
| `message_content_type`, `text_content`, `media_url`, `filename`, `template_key` | Isi pesan |
| `status` | `delivered`, `read`, `failed`, `dropped_by_meta` (TTL di Meta habis sebelum terkirim) |
| `reason` | Alasan `failed`/`dropped_by_meta`, dalam bahasa default Everpro |

---

## 11. Keamanan Callback

### 11.1 Validasi signature

Rumus: `x-everpro-signature = hex( HMAC_SHA256(raw_request_body, callback_key) )`

`callback_key` ada di dashboard halaman `API/App Integration` setelah URL callback diatur. Validasi signature **sebelum** memproses payload, dan tolak request jika tidak cocok. Hitung dari raw body persis seperti yang diterima, bukan dari JSON yang sudah di-parse ulang.

**Go**

```go
func ValidateSignature(payload []byte, secretKey, receivedSignature string) bool {
    h := hmac.New(sha256.New, []byte(secretKey))
    h.Write(payload)
    expected := hex.EncodeToString(h.Sum(nil))
    return hmac.Equal([]byte(expected), []byte(receivedSignature))
}

func callbackHandler(w http.ResponseWriter, r *http.Request) {
    body, err := io.ReadAll(r.Body)
    if err != nil {
        http.Error(w, "invalid request body", http.StatusBadRequest)
        return
    }
    if !ValidateSignature(body, callbackKey, r.Header.Get("x-everpro-signature")) {
        http.Error(w, "invalid signature", http.StatusUnauthorized)
        return
    }
    // proses event...
    w.WriteHeader(http.StatusOK)
}
```

**Node.js (Express)**

```js
const crypto = require('crypto');

app.post('/everpro/callback', express.raw({ type: 'application/json' }), (req, res) => {
  const expected = crypto.createHmac('sha256', CALLBACK_KEY).update(req.body).digest('hex');
  const received = req.get('x-everpro-signature') || '';
  const ok = expected.length === received.length &&
             crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(received));
  if (!ok) return res.status(401).send('invalid signature');

  const payload = JSON.parse(req.body.toString('utf8'));
  // proses payload.event ...
  res.sendStatus(200);
});
```

### 11.2 Dekripsi `encrypted_data` (AES-256-GCM)

- Kunci AES = `SHA256(encryption_key)` (32 byte). `encryption_key` ada di dashboard `API/App Integration`.
- `encrypted_data` = base64 standar dari `nonce || ciphertext || tag` (nonce 12 byte, tag GCM 16 byte di akhir).
- Hasil dekripsi adalah JSON dengan struktur sama seperti `data` pada event terkait.

**Go**

```go
func DecryptAES256GCM(encryptedData, encryptionKey string) ([]byte, error) {
    key := sha256.Sum256([]byte(encryptionKey))
    block, err := aes.NewCipher(key[:])
    if err != nil { return nil, err }
    gcm, err := cipher.NewGCM(block)
    if err != nil { return nil, err }
    data, err := base64.StdEncoding.DecodeString(encryptedData)
    if err != nil { return nil, err }
    ns := gcm.NonceSize()
    if len(data) < ns { return nil, errors.New("ciphertext too short") }
    nonce, ct := data[:ns], data[ns:]
    return gcm.Open(nil, nonce, ct, nil)
}
```

**Node.js** (padanan dari contoh Go di atas)

```js
function decryptAES256GCM(encryptedData, encryptionKey) {
  const key = crypto.createHash('sha256').update(encryptionKey).digest();
  const buf = Buffer.from(encryptedData, 'base64');
  const nonce = buf.subarray(0, 12);
  const tag = buf.subarray(buf.length - 16);
  const ct = buf.subarray(12, buf.length - 16);
  const decipher = crypto.createDecipheriv('aes-256-gcm', key, nonce);
  decipher.setAuthTag(tag);
  return JSON.parse(Buffer.concat([decipher.update(ct), decipher.final()]).toString('utf8'));
}
```

---

## 12. Flow Token

Setiap flow yang dikirim Everpro membawa `flow_token`, yang dikembalikan di respons Send Interactive Message dan di callback `inbound_message` (`reply_data.flow_result.flow_token`). Token dibuat oleh Everpro (partner tidak bisa mengaturnya) dan diteruskan Meta tanpa diubah.

- Format: **JWT HS256**, hanya berisi ID (tanpa nomor telepon), dan selalu baru di setiap pengiriman.
- Jika flow Anda punya **data endpoint**, Meta mengirim `flow_token` ke endpoint itu di setiap request. Pakai claim-nya untuk tahu room dan pengiriman mana yang dimaksud; pakai `GET /chat/v1/room/{id}` untuk mengetahui pelanggannya.

**Claims**

| Claim | Keterangan |
|---|---|
| `owner_id` | Everpro user id Anda |
| `room_id` | Room pelanggan (sama dengan `room_id` di respons kirim & callback) |
| `meta_flow_id` | Meta flow id (`flow_id` dari `GET /chat/v1/flows`) |
| `jti` | ID unik pengiriman ini |
| `iat` | Waktu token dibuat (Unix detik) |

```json
{
  "owner_id": "0697a9f0-3c11-7d2e-8000-5b6c7d8e9f01",
  "room_id": "0697b2c3-4d5e-7f60-8000-1a2b3c4d5e6f",
  "meta_flow_id": "1234567890123456",
  "jti": "0697c1d2-7f00-7abc-8000-1b2c3d4e5f60",
  "iat": 1792040700
}
```

**Header `kid`: kunci yang dipakai untuk menandatangani**

| `kid` | Ditandatangani dengan | Bisa diverifikasi partner? |
|---|---|---|
| `client` | Callback key Anda (dari `API/App Integration`), dipakai jika Anda punya callback key | **Ya**, verifikasi dengan callback key |
| kode merchant Anda | Kunci internal Everpro, dipakai jika tidak ada callback key atau flow dibuat di Everpro Chat | **Tidak**, claim bisa dibaca tetapi signature tidak bisa dicek |

Token ditandatangani dengan callback key yang berlaku saat dikirim. Jika callback key diganti, token baru memakai key baru, sedangkan token lama tetap memakai key lama.

**Verifikasi (Go)**

```go
func VerifyFlowToken(token, callbackKey string) (map[string]interface{}, error) {
    parts := strings.Split(token, ".")
    if len(parts) != 3 { return nil, errors.New("invalid token") }

    hb, err := base64.RawURLEncoding.DecodeString(parts[0])
    if err != nil { return nil, err }
    var header struct{ Alg, Kid string }
    if err := json.Unmarshal(hb, &header); err != nil { return nil, err }
    if header.Alg != "HS256" || header.Kid != "client" {
        return nil, errors.New("token is not signed with the callback key")
    }

    mac := hmac.New(sha256.New, []byte(callbackKey))
    mac.Write([]byte(parts[0] + "." + parts[1]))
    sig, err := base64.RawURLEncoding.DecodeString(parts[2])
    if err != nil { return nil, err }
    if !hmac.Equal(sig, mac.Sum(nil)) { return nil, errors.New("invalid signature") }

    cb, err := base64.RawURLEncoding.DecodeString(parts[1])
    if err != nil { return nil, err }
    var claims map[string]interface{}
    if err := json.Unmarshal(cb, &claims); err != nil { return nil, err }
    return claims, nil
}
```

---

## 13. Daftar Cepat Endpoint

### API (Partner → Everpro)

| # | Method | Path | Fungsi | Auth | Idempotency header |
|---|---|---|---|---|---|
| 1 | POST | `/auth/v2/token` | Ambil access token | – | – |
| 2 | GET | `/chat/v1/device/list` | Daftar device | Bearer | – |
| 3 | GET | `/chat/v1/division` | Daftar divisi | Bearer | – |
| 4 | GET | `/chat/v1/message/template` | Daftar template | Bearer | – |
| 5 | POST | `/chat/v1/message/template/sync` | Sync template dari Meta | Bearer | `X-Request-Id` |
| 6 | POST | `/chat/v1/message/template/send` | Kirim pesan template | Bearer | – |
| 7 | POST | `/chat/v1/message/reply/send` | Kirim balasan teks/media | Bearer | `X-Request-Id` |
| 8 | POST | `/chat/v1/message/interactive/send` | Kirim pesan interaktif (reply/cta_url/flow) | Bearer | `X-Request-Id` |
| 9 | POST | `/chat/v1/flows/sync` | Sync WhatsApp Flow (cooldown 30 menit) | Bearer | – |
| 10 | GET | `/chat/v1/flows` | Daftar WhatsApp Flow | Bearer | – |
| 11 | GET | `/chat/v1/room/{id}` | Detail room | Bearer | – |
| 12 | POST | `/chat/v1/room/{id}/assign` | Assign room ke divisi | Bearer | `X-Request-Id` |

### Callback (Everpro → Partner)

| # | `event` | `data.event_type` | Pemicu |
|---|---|---|---|
| 1 | `broadcast_delivery_status` | – | Status pesan template berubah |
| 2 | `first_inbound_message` | – | Pesan pertama pelanggan |
| 3 | `first_reply_by_agent` | – | Balasan pertama agen |
| 4 | `conversation_closed` | – | Percakapan ditutup |
| 5 | `inbound_message` | – | Pesan masuk (termasuk jawaban Flow) |
| 6 | `agent_replies` | – | Balasan agen |
| 7 | `system_event` | `agent_assignment` | Assign/handover agen |
| 8 | `system_event` | `message_delivery_status` | Status pesan keluar agen/owner |

### Catatan implementasi

- Cache token dan perbarui sebelum 24 jam habis; jika mendapat `401`, ambil token baru lalu ulangi request sekali.
- Pesan free-form (reply & interactive) hanya bisa dikirim dalam sesi 24 jam. Di luar itu, gunakan pesan template.
- Simpan `message_status_id` (template) atau `message_id` (reply/interactive) untuk dicocokkan dengan callback status.
- Kirim `X-Request-Id` yang sama saat retry agar tidak terjadi pengiriman ganda.
- Handler callback: validasi signature → dekripsi `encrypted_data` → simpan/antrekan → balas `200` secepatnya. Proses berat sebaiknya dilakukan secara asinkron.
- Mulai sekarang gunakan `encrypted_data`, karena field `data` plain akan dihapus.
