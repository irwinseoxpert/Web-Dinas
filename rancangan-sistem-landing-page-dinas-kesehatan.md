# Rancangan Sistem Website Landing Page Dinas Kesehatan

**Teknologi** · React, TypeScript, Vite, Supabase, dan cPanel  
**Tanggal** · 5 Desember 2026  
**Status** · Rancangan untuk implementasi

## 1. Tujuan dan ruang lingkup

Situs menjadi pintu masuk informasi resmi Dinas Kesehatan bagi warga. Dari satu halaman, warga dapat menemukan layanan, melihat pengumuman, mencari fasilitas kesehatan, membuka dokumen publik, dan menghubungi kanal resmi. Petugas dapat menyiapkan, meninjau, dan menerbitkan konten melalui panel admin. Perubahan konten dinamis tampil setelah halaman publik mengambil ulang data dari Supabase, tanpa build ulang.

Versi pertama diasumsikan untuk **satu Dinas Kesehatan kabupaten atau kota** dengan satu identitas visual dan satu domain resmi. Nama wilayah, logo, domain, nomor kontak, dan tautan layanan menunggu data instansi. Pendaftaran pasien, konsultasi medis, rekam medis, formulir pengaduan, dan unggahan dari warga berada di luar ruang lingkup. Situs mengarahkan warga ke kanal resmi yang sudah ditetapkan instansi.

## 2. Struktur halaman publik

| Bagian | Isi minimum | Tindakan warga |
| --- | --- | --- |
| Header | Logo, nama Dinas Kesehatan, navigasi, dan tombol menu ponsel | Pindah ke bagian yang dibutuhkan |
| Hero | H1 “Dinas Kesehatan [Nama Daerah]”, pengantar singkat, CTA **Lihat Layanan** | Buka daftar layanan |
| Informasi penting | Pengumuman aktif dengan tanggal terbit, ringkasan, dan masa berlaku jika ada | Baca rincian atau buka rujukan resmi |
| Layanan kesehatan | Nama layanan, ringkasan, persyaratan singkat, jam layanan bila relevan, dan kanal tujuan | Baca persyaratan atau buka layanan resmi |
| Fasilitas kesehatan | Daftar Puskesmas atau fasilitas yang diverifikasi, pencarian nama, filter kecamatan, alamat, dan kontak resmi | Hubungi fasilitas atau buka petunjuk arah |
| Dokumen publik | Judul, kategori, tanggal atau versi dokumen, dan tautan resmi | Buka atau unduh dokumen |
| Profil dan kontak | Profil ringkas, alamat kantor, jam pelayanan, telepon, email, serta kanal pengaduan resmi | Hubungi Dinas Kesehatan |

**Navigasi publik** memakai tautan bagian seperti `/#layanan`, `/#pengumuman`, `/#fasilitas`, `/#dokumen`, dan `/#kontak`. Rincian pendek dapat menggunakan elemen `details` dengan ID tetap untuk tautan langsung. MVP tidak memerlukan halaman berita per artikel.

**Layar kecil** memakai satu kolom, navigasi yang bisa dioperasikan dengan keyboard, dan CTA dengan label yang jelas. Logo, warna, dan foto mengikuti materi resmi yang disetujui instansi. Peta dibuka melalui tautan petunjuk arah agar halaman utama tetap ringan.

## 3. Arsitektur dan konfigurasi

```mermaid
flowchart TD
    C["cPanel · file hasil build"] --> P["Landing page publik"]
    C --> A["Panel admin"]
    P -->|"Baca konten terbit"| D["Supabase Postgres"]
    A -->|"Login dan MFA"| U["Supabase Auth"]
    A -->|"JWT petugas · RPC editorial"| D
    U -->|"Identitas sesi"| D
```

| Komponen | Tanggung jawab |
| --- | --- |
| React + TypeScript | Antarmuka warga, panel admin, formulir editorial, dan status pemuatan |
| Vite | Build dua entri HTML, `index.html` dan `admin/index.html`, ke folder `dist/` |
| cPanel | Menyajikan HTML, CSS, JavaScript, dan aset statis melalui HTTPS |
| Supabase Postgres | Menyimpan draf, revisi, hasil publikasi, peran petugas, dan log aktivitas |
| Supabase Auth | Undangan akun petugas, login, pemulihan akun, dan MFA |
| Supabase Data API dan RPC | Menyediakan pembacaan publik dan operasi editorial dengan aturan akses di database |

Frontend mengakses Supabase lewat HTTPS dengan `@supabase/supabase-js`. Simpan migrasi di `supabase/migrations/`, kode antarmuka publik di `src/public-site/`, kode admin di `src/admin/`, serta klien dan tipe data bersama di `src/lib/`. cPanel hanya memerlukan hosting statis. Node.js digunakan di komputer pengembangan atau CI saat membuat build. Panel admin adalah entri terpisah di `/admin/`, dengan navigasi internal berbasis tab untuk MVP. Konfigurasi multi-entry Vite menyertakan kedua file HTML agar refresh `/admin/` dilayani langsung melalui `admin/index.html`.

```dotenv
VITE_SUPABASE_URL=https://PROJECT_REF.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sb_publishable_CONTOH
```

Variabel berawalan `VITE_` masuk ke bundel saat build. Gunakan hanya URL proyek dan publishable key di frontend. Simpan secret key, `service_role`, serta kredensial database di lingkungan backend atau administrasi yang berwenang. Gunakan proyek Supabase dan konfigurasi terpisah untuk staging dan produksi. [Build Vite](https://vite.dev/guide/build.html) · [Variabel Vite](https://vite.dev/guide/env-and-mode.html) · [Kunci Supabase](https://supabase.com/docs/guides/getting-started/api-keys)

## 4. Model data Supabase

| Tabel | Kolom inti | Kegunaan |
| --- | --- | --- |
| `private.staff_members` | `user_id uuid PK → auth.users.id`, `role`, `is_active boolean` | Sumber peran Editor dan Admin serta status akun editorial |
| `private.content_items` | `id uuid PK`, `kind`, `slug`, `created_by uuid`, `created_at timestamptz` | Identitas permanen tiap konten. Kombinasi `kind` dan `slug` unik |
| `private.content_revisions` | `id uuid PK`, `item_id FK`, `revision_no integer`, `state`, `title`, `summary`, `payload jsonb`, `sort_order integer`, `expires_at timestamptz NULL`, `review_note text NULL`, `author_id uuid`, `updated_at timestamptz` | Riwayat draf dan publikasi. Kombinasi `item_id` dan `revision_no` unik |
| `public.published_content` | `item_id uuid PK`, `revision_id uuid UNIQUE`, `kind`, `slug`, `title`, `summary`, `payload jsonb`, `sort_order integer`, `published_at timestamptz`, `expires_at timestamptz NULL` | Salinan konten terbit dengan field publik yang sudah divalidasi |
| `private.audit_logs` | `id bigint PK`, `actor_id uuid`, `item_id uuid`, `revision_id uuid`, `action`, `created_at timestamptz` | Jejak pengajuan, pengembalian, penerbitan, dan pencabutan publikasi |

Tipe `kind` dibatasi pada `service`, `announcement`, `facility`, dan `document`. `state` revisi dibatasi pada `draft`, `in_review`, `published`, dan `archived`. Simpan waktu dengan `timestamptz` dan tampilkan dalam zona waktu wilayah instansi. Gunakan indeks dari constraint unik `content_revisions(item_id, revision_no)` untuk penelusuran riwayat per item, serta tambahkan indeks `published_content(kind, sort_order, published_at DESC)` untuk daftar publik. Gunakan foreign key yang mengikat revisi ke item pemiliknya dan batas maksimal satu salinan publik per item. Pertahankan slug untuk tautan yang sudah dibagikan.

| Jenis | Isi payload publik |
| --- | --- |
| `service` | `requirements` sebagai daftar teks, `office_hours`, `cta_label`, `official_url` opsional |
| `announcement` | `body` sebagai teks, `priority`, dan `source_url` opsional. Masa berlaku disimpan di kolom `expires_at` |
| `facility` | `facility_type`, `district`, `address`, `phone`, dan `maps_url` opsional |
| `document` | `category`, `document_date`, `version_label` opsional, dan `official_url` |

Validasi tipe, field wajib, panjang teks, dan URL HTTPS berdasarkan jenis konten saat draf disimpan dan saat diterbitkan. Bentuk payload publik dari field yang diizinkan. Simpan catatan peninjauan di area privat. Render isi sebagai teks menggunakan komponen React. Versi pertama memakai tautan dokumen resmi yang telah tersedia. Jika dokumen perlu diunggah pada tahap berikutnya, gunakan bucket privat untuk draf dan bucket publik khusus berkas yang telah disetujui. Akses unduhan melalui URL publik berlaku bagi siapa pun yang memiliki URL. [Kontrol akses Supabase Storage](https://supabase.com/docs/guides/storage/security/access-control)

## 5. Peran, alur editorial, dan akses data

| Aksi | Warga | Editor | Admin |
| --- | --- | --- | --- |
| Membaca konten terbit dan masih berlaku | Ya | Ya | Ya |
| Membuat draf dan menyunting draf sendiri | — | Ya | Ya |
| Mengajukan draf untuk ditinjau | — | Draf sendiri | Ya |
| Meninjau, mengembalikan, menerbitkan, dan mencabut publikasi | — | — | Ya |
| Meninjau riwayat editorial seluruh konten | — | — | Ya |
| Mengatur akun dan peran petugas | — | — | Admin teknis melalui administrasi Supabase |

1. Petugas login di `/admin/` dengan akun undangan dan menyelesaikan MFA. Pendaftaran akun mandiri dinonaktifkan. URL login dan pemulihan akun dibatasi ke alamat staging atau produksi yang disetujui. Konfirmasi email menggunakan kanal email resmi instansi. [Konfigurasi Supabase Auth](https://supabase.com/docs/guides/auth/general-configuration)
2. Editor membuat draf dan mengajukannya. Admin dapat menerbitkan revisi yang berstatus `in_review` atau mengembalikannya menjadi draf dengan catatan. Membuka revisi baru menjaga versi yang sedang tayang tetap tersedia selama penyuntingan.
3. Operasi terbit memvalidasi revisi, memperbarui status, mengganti salinan publik, dan menulis log dalam satu transaksi. Pencabutan menghapus salinan publik dan mengarsipkan revisi terkait. Pengumuman dengan `expires_at <= now()` otomatis hilang dari pembacaan publik melalui RLS.
4. Gunakan nomor revisi dan `updated_at` yang diharapkan untuk mencegah simpan saling timpa. Publikasi memeriksa ID revisi yang sedang tayang sebelum menggantinya, termasuk kondisi pertama kali terbit. Bila terjadi konflik, panel meminta petugas memuat versi terbaru. Permintaan ulang untuk revisi yang sudah tayang mengembalikan hasil yang sama tanpa log publikasi ganda.

| Jalur akses | Kontrak implementasi |
| --- | --- |
| Pembacaan publik | `select` pada `published_content`. Beri `anon` dan `authenticated` hak SELECT dengan RLS yang membatasi `published_at <= now()` dan masa berlaku. Tampilkan pengumuman terbaru lebih dulu setelah prioritas yang sesuai |
| Penulisan data publik | INSERT, UPDATE, dan DELETE langsung tidak diberikan kepada role browser. Perubahan melewati operasi editorial yang diotorisasi |
| RPC editorial | Contoh kontrak `list_revisions`, `create_draft`, `save_draft`, `submit_revision`, `return_revision`, `publish_revision`, dan `unpublish_item`. Beri EXECUTE hanya kepada `authenticated` dan cabut grant default dari `PUBLIC`. Verifikasi `auth.uid()`, keanggotaan aktif, peran, tingkat MFA `aal2`, kepemilikan draf, dan transisi sesuai aksi pada database |
| Tabel privat | Keluarkan schema `private` dari Data API dan cabut akses langsung browser. Jika memakai `SECURITY DEFINER`, gunakan owner dengan hak minimum, tetapkan `search_path` secara eksplisit, dan tulis nama objek dengan schema lengkap |

Gunakan publishable key untuk kedua entri. Pada panel admin, JWT sesi Supabase membawa identitas petugas. Menyembunyikan menu admin di UI membantu pengalaman pengguna. Otorisasi tetap ditentukan oleh database. [Pengamanan Data API](https://supabase.com/docs/guides/api/securing-your-api) · [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)

## 6. Perilaku halaman, aksesibilitas, dan SEO

- **Layanan saat Supabase terganggu.** Sertakan nama instansi, navigasi, alamat, dan kontak resmi utama di HTML awal. Tempatkan bagian ini di luar titik mount React untuk modul dinamis agar tetap terbaca saat JavaScript atau API gagal. Jika permintaan gagal, tampilkan pesan di bagian terkait dan tombol **Coba lagi**. Gunakan pesan yang berbeda untuk daftar kosong dan kegagalan jaringan. Profil dan kontak inti ikut diperbarui lewat build setelah instansi mengesahkan perubahan.
- **Aksesibilitas.** Targetkan WCAG 2.2 AA. Uji navigasi keyboard, fokus yang terlihat, kontras, teks alternatif gambar, status pemuatan yang terbaca pembaca layar, dan menu ponsel. Beri dokumen label yang menjelaskan jenis atau ukurannya bila tersedia. [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- **SEO.** Tampilkan nama instansi, ringkasan halaman, dan kontak inti di HTML awal. Tetapkan judul, deskripsi, canonical, Open Graph, dan `lang="id"` pada halaman publik. Tambahkan URL utama ke sitemap dan pasang `noindex` pada HTML admin. Jika tiap layanan kelak perlu visibilitas pencarian sendiri, buat URL terpisah dengan HTML prarender saat build dan mekanisme rebuild untuk pembaruan konten halaman tersebut. [Panduan rendering Google Search](https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering)
- **Privasi.** Tampilkan kebijakan privasi singkat dan kontak pengelola. Gunakan data fasilitas yang memang ditujukan untuk publik. Minimalkan data petugas pada log dan tentukan akses serta retensinya bersama instansi.
- **Performa.** Ukur halaman publik pada perangkat seluler. Kompres hero, gunakan lazy loading pada gambar di bawah layar awal, batasi hasil daftar awal, dan tunda aset panel admin sampai pengguna membuka `/admin/`. Gunakan batas waktu permintaan serta kontrol paginasi bila jumlah fasilitas bertambah.

## 7. Deploy React–Vite ke cPanel

1. Siapkan proyek produksi Supabase dan terapkan migrasi yang telah diuji di staging. Aktifkan kebijakan RLS, siapkan akun petugas, dan masukkan konten awal yang telah disetujui.
2. Siapkan `.env.production` di lingkungan build. Untuk domain atau subdomain yang melayani situs di root, gunakan `base: '/'`. Jika dipasang di subfolder seperti `/dinkes/`, gunakan `base: '/dinkes/'` dan sesuaikan anchor, URL admin, redirect Auth, canonical, dan sitemap ke lokasi tersebut.
3. Dari proyek yang telah memiliki `package-lock.json`, jalankan perintah berikut dan cek halaman depan serta panel admin melalui preview lokal.

   ```bash
   npm ci
   npm run build
   npm run preview
   ```

4. Di **cPanel → Domains**, cek document root domain tujuan. Untuk domain utama lokasinya umumnya `public_html/`. Arsipkan rilis sebelumnya di luar document root. Melalui **File Manager**, unggah ZIP berisi **isi** `dist/`, ekstrak di document root yang benar, lalu hapus ZIP dari folder publik. Setelah ekstraksi, `index.html`, `admin/index.html`, dan folder `assets/` tersedia relatif terhadap document root. Pada pemasangan subfolder, gunakan folder target tersebut sebagai lokasi ekstraksi. [Deploy statis Vite](https://vite.dev/guide/static-deploy.html) · [Document root cPanel](https://docs.cpanel.net/knowledge-base/cpanel-product/how-domains-serve-content/) · [File Manager cPanel](https://docs.cpanel.net/cpanel/files/file-manager/)
5. Saat memperbarui situs, unggah aset baru lebih dulu, lalu ganti HTML. Pertahankan aset bernama hash dari rilis lama selama masa rollback. Muat ulang halaman HTML dan verifikasi sertifikat HTTPS, respons root, akses langsung dan refresh `/admin/`, alur pemulihan akun, serta koneksi Supabase dari domain akhir.

**Aturan URL di hosting.** Struktur dua entri melayani `/` dan `/admin/` tanpa rewrite menyeluruh. Uji akses `/admin/` dengan slash akhir dan pastikan URL yang tidak dikenal tetap menghasilkan HTTP 404. Aktifkan aturan rewrite terarah jika implementasi berikutnya menambah rute SPA berbasis path. Aset yang hilang tetap harus menghasilkan 404.

**Cadangan dan rollback.** Simpan arsip tiap build dan versi migrasi database. Jika rilis frontend gagal, pulihkan HTML dan aset dari rilis terakhir yang cocok dengan skema berjalan. Gunakan migrasi yang kompatibel selama jendela rollback, serta atur cadangan dan uji pemulihan Supabase sesuai paket dan kebutuhan instansi. Tetapkan satu penanggung jawab konten dan satu penanggung jawab teknis untuk pemeriksaan berkala.

## 8. Tahapan pengerjaan dan kriteria penerimaan

| Tahap | Keluaran |
| --- | --- |
| Persiapan | Identitas dan domain disepakati, sumber resmi dicatat, dan konten awal disetujui |
| Frontend publik | Layout responsif, daftar layanan dan fasilitas, pengumuman, dokumen, kontak, dan keadaan gagal muat |
| Supabase dan panel admin | Migrasi, RLS, undangan akun, MFA, draf, peninjauan, publikasi, dan log aktivitas |
| Staging dan rilis | Uji akses publik dan petugas, verifikasi cPanel, pengujian rollback, dan serah terima akun pengelola |

- [ ] Pengunjung tanpa akun dapat melihat layanan dan pengumuman terbit, mencari fasilitas, dan membuka dokumen serta kanal resmi dari ponsel.
- [ ] Pengguna anonim dan akun tanpa peran aktif tidak dapat membaca draf, menulis lewat API, atau menjalankan operasi editorial. Editor tidak dapat menerbitkan konten atau mengubah draf petugas lain.
- [ ] Admin dengan MFA dapat menerbitkan dan mencabut konten. Revisi baru tidak mengubah versi publik sebelum terbit. Dua petugas yang menyunting bersamaan mendapat hasil konsisten dan pesan konflik jika perlu.
- [ ] Pengumuman kedaluwarsa hilang pada pembacaan berikutnya dan konten baru tampil tanpa build ulang.
- [ ] Saat Supabase gagal, kontak utama tetap dapat dibaca. Pesan coba lagi muncul pada modul yang gagal memuat data.
- [ ] Halaman publik berfungsi dengan keyboard dan pembaca layar. URL publik, aset, dan refresh panel admin berjalan dari document root cPanel yang dipilih.
- [ ] Kredensial privat tidak terdapat dalam `dist/`. Migrasi, konfigurasi Auth, dan prosedur pemulihan ditinjau sebelum publikasi.

**Data yang perlu disiapkan instansi** · nama resmi dan logo, domain atau subdomain, alamat dan jam kantor, kontak yang boleh dipublikasikan, daftar layanan, daftar fasilitas per kecamatan, dokumen dan kanal resmi, serta nama petugas editor dan admin.
