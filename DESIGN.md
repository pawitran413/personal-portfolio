# Design System: Portfolio Amin Bagus Pawitran

Dokumen ini diturunkan langsung dari kode sumber (`global.css`, `Layout.astro`, `index.astro`, dan komponen `.astro`). Bagian yang bukan berasal dari kode ditandai **[Asumsi]**.

---

## 1. Konsep

Gaya **editorial-teknis**: kertas krem, tinta hitam, garis hairline, label bergaya blueprint (`[ 01 ]`, `+++`, `// CORE TOOLSTACK:`). Tidak ada gambar, ikon, gradien, atau warna aksen. Hierarki dibangun hanya dari tipografi, garis, dan whitespace.

Prinsip:
1. **Monokrom hangat.** Satu warna kertas, satu warna tinta, dua tingkat garis.
2. **Struktur terlihat.** Setiap section dibagi garis tipis; grid dan pembagi adalah bagian dari estetika.
3. **Dua suara tipografi.** Grotesk untuk judul dan narasi, mono untuk label, metadata, navigasi, dan daftar.
4. **Interaksi kecil dan tegas.** Hover berupa inversi warna dan sedikit pergeseran, bukan animasi besar.

---

## 2. Stack

| Item | Nilai |
|---|---|
| Framework | Astro (halaman tunggal, `src/pages/index.astro`) |
| Styling | Tailwind CSS v4 via `@tailwindcss/vite` (tanpa `tailwind.config`, token di `@theme`) |
| Font | Google Fonts: Space Grotesk (wght 300..700, variabel), Space Mono (400, 700, italic 400/700), `display=swap` |
| Dark mode | Tidak ada |
| JavaScript klien | Tidak ada (semua interaksi CSS) |
| Breakpoint | Default Tailwind: `sm` 640px, `md` 768px, `lg` 1024px |

Urutan halaman: `Header` → `Hero` → `Works` → `Skills` → `Experience` → `Contact` → `Footer`.

---

## 3. Token

### 3.1 Warna

| Token | Hex | Kelas Tailwind | Penggunaan |
|---|---|---|---|
| `paper` | `#f3f2ee` | `bg-paper`, `text-paper` | Latar halaman dan semua section; teks pada state terbalik |
| `paper-dark` | `#eceae4` | `bg-paper-dark` | Mockup frame, tombol sekunder (`/60`), hover kartu (`/30`) |
| `ink` | `#111111` | `text-ink`, `border-ink` | Teks utama, border tegas tombol, latar state hover |
| `ink-muted` | `#555552` | `text-ink-muted` | Teks sekunder, deskripsi, metadata, item daftar |
| `rule-line` | `#d5d3cd` | `border-rule-line`, `divide-rule-line` | Garis pembagi section, kolom, border bingkai |
| `rule-line-subtle` | `#e5e3de` | `border-rule-line-subtle` | Garis pemisah di dalam kartu (di atas footer kartu, di atas CTA hero) |

Aturan transparansi yang dipakai: `bg-paper/90` (header), `bg-paper/60` (kotak kecil di mockup), `bg-paper-dark/60`, `bg-paper-dark/30`, `border-ink/40` (lingkaran putus-putus).

Seleksi teks: latar `#111111`, teks `#f3f2ee`.

### 3.2 Tipografi

| Token | Nilai | Kelas |
|---|---|---|
| `--font-grotesk` | "Space Grotesk" | `font-grotesk` |
| `--font-mono` | "Space Mono" | `font-mono` |

Letter-spacing kustom:

| Token | Nilai | Dipakai di |
|---|---|---|
| `tracking-tightest` | -0.04em | H1 hero, H2 Keahlian |
| `tracking-tighter` | -0.025em | Terdefinisi, tidak dipakai |
| `tracking-widest-tech` | 0.18em | Terdefinisi, tidak dipakai |

Selain itu dipakai utilitas bawaan: `tracking-tight`, `tracking-wider`, `tracking-widest`.

### 3.3 Skala tipografi (peran → kelas)

| Peran | Font | Ukuran | Weight | Tracking | Warna |
|---|---|---|---|---|---|
| H1 hero | grotesk | `text-5xl` → `sm:text-7xl` → `lg:text-9xl` | semibold | tightest | ink |
| H2 Keahlian | grotesk | `text-5xl` → `sm:6xl` → `lg:7xl`, `leading-none` | semibold | tightest | ink |
| H2 Kontak | grotesk | `text-4xl` → `sm:text-6xl` | semibold | tight | ink |
| H3 proyek | grotesk | `text-2xl` → `sm:text-3xl` | semibold | tight | ink |
| H3 pengalaman | grotesk | `text-xl` | bold | tight | ink |
| Nama (header) | grotesk | `text-lg`, uppercase | bold | tight | ink |
| Lead hero | grotesk | `text-lg` → `sm:text-xl`, `leading-relaxed` | normal | – | ink-muted |
| Body kartu | grotesk | `text-sm`, `leading-relaxed` | normal | – | ink-muted |
| Body Keahlian | grotesk | `text-base`, `leading-relaxed` | normal | – | ink-muted |
| Judul section bar | mono | `text-xs` → `sm:text-sm`, uppercase | normal | widest | ink |
| Eyebrow | mono | `text-xs` → `sm:text-sm`, uppercase | normal | widest | ink-muted |
| Penanda `[ 01 ]` | mono | `text-xs` | bold | – | ink |
| Meta kanan section | mono | `text-xs` | normal | – | ink-muted |
| Item daftar | mono | `text-xs` → `sm:text-sm` | normal | – | ink-muted |
| Nav | mono | `text-xs`, uppercase | normal | wider | ink |
| Tag hero | mono | `text-sm` → `sm:text-base`, uppercase | normal | wider | ink |
| Label kecil / footer | mono | `text-[11px]` | normal/bold | – | ink-muted / ink |
| Teks mockup | mono | `text-[9px]`, `text-[10px]`, `text-[11px]` | normal | – | ink-muted |

Konvensi: label mono selalu uppercase, kecuali tombol email (lowercase).

### 3.4 Spacing

Tidak ada token spacing kustom. Pola yang konsisten:

| Konteks | Padding |
|---|---|
| Gutter horizontal halaman | `px-6` (mobile), `md:px-12` (header memakai `md:px-10`) |
| Section bar | `py-6` |
| Sel besar (kartu proyek, kolom Keahlian) | `p-6 md:p-12` |
| Sel sedang (pengalaman) | `p-6 md:p-10` |
| Sel footer | `p-6` |
| Hero | `py-16 md:py-28 lg:py-36` |
| Kontak | `py-16 md:py-24` |
| Jarak antar item daftar | `space-y-4` |

### 3.5 Garis dan bentuk

- Border selalu 1px, kecuali tombol email Kontak (`border-2`).
- **Tanpa radius** di semua elemen, satu-satunya pengecualian adalah lingkaran dekoratif di mockup IoT (`rounded-full`).
- Tanpa shadow, kecuali: shadow hard-offset saat hover tombol, dan `shadow-sm` pada tombol email Kontak.
- Pembagi antar sel memakai `divide-y` (mobile) dan `divide-x` (desktop) dengan `divide-rule-line`.

---

## 4. Layout

Pola umum satu section:

```
<section class="border-b border-rule-line bg-paper">
  [section bar]   ← border-b
  [grid sel-sel]  ← dibagi hairline
</section>
```

Setiap section menutup dengan `border-b border-rule-line`. Konten lebar penuh (tanpa container `max-w` global); batas lebar hanya pada teks (`max-w-2xl`, `max-w-md`, `max-w-lg`) dan Kontak (`max-w-4xl mx-auto`).

| Section | Grid |
|---|---|
| Works | 1 kolom → `lg:grid-cols-2` |
| Skills | `lg:grid-cols-12`: kiri `col-span-5` (border kanan), kanan `col-span-7` (`divide-y`) |
| Experience | 1 kolom → `md:grid-cols-3` |
| Footer | 1 → `sm:grid-cols-2` → `lg:grid-cols-4` |

---

## 5. Komponen

### 5.1 Header
- `sticky top-0 z-50`, `border-b`, `bg-paper/90 backdrop-blur-sm`, `px-6 md:px-10 py-5`.
- Kiri: nama (grotesk bold uppercase) sebagai tautan ke `#top`.
- Tengah: nav mono dengan format `[ 0N ] Label` (Karya, Keahlian, Pengalaman, Kontak), `space-x-8`, hover `text-ink-muted`.
- Kanan: tombol "Mari Terhubung" (paper-box button).
- Nav dan tombol **disembunyikan di bawah `md`**; tidak ada menu mobile.

### 5.2 Section bar
Baris judul tiap section: penanda `[ 0N ]` bold + judul mono uppercase di kiri, meta mono `ink-muted` di kanan (mis. "ARSIP 2024 — 2026", "/ 2024 — 2026 /"). Responsif: Works menumpuk vertikal di mobile (`flex-col md:flex-row`).

### 5.3 Paper-box button
Varian:

| Varian | Kelas kunci |
|---|---|
| Primer | `border border-ink px-6 py-3.5`, mono, uppercase, `tracking-widest` |
| Kecil (kartu, header) | `border border-ink px-3 py-1.5` / `px-4 py-2`, mono `text-xs`, uppercase, `tracking-wider` |
| Sekunder | `border border-rule-line bg-paper-dark/60`, mono, lowercase |
| Besar (email Kontak) | `border-2 border-ink px-8 py-5 text-xl sm:text-3xl`, mono, `bg-paper`, `shadow-sm` |

Perilaku hover (`.paper-box-button`):
- transisi `all 180ms cubic-bezier(0.16, 1, 0.3, 1)`
- latar `#111111`, teks `#f3f2ee`
- `translate(-1px, -1px)`
- `box-shadow: 2px 2px 0 rgba(17,17,17,0.3)`

### 5.4 Kartu proyek (`.project-card`)
- `p-6 md:p-12 flex flex-col justify-between`; hover latar `paper-dark/30`.
- Urutan: baris meta (`[ 01.N ]` kiri, kategori kanan) → mockup frame → H3 → deskripsi → footer (stack mono kiri, tombol kecil kanan, `border-t rule-line-subtle pt-4`).
- Hover kartu: border mockup menjadi `ink`; judul bergaris bawah (`underline-offset: 4px`).

### 5.5 Mockup frame (`.project-image-box`)
Pengganti screenshot berupa wireframe tipografis: `aspect-16/10 bg-paper-dark border border-rule-line p-6 flex flex-col justify-between overflow-hidden`. Tiga zona: header (nama + `+++`), isi tengah (`my-auto`), footer (`border-t`, dua label mono 10px). Isi tengah di mobile menyembunyikan elemen kecil (`hidden sm:block`).

### 5.6 Penanda dan dekorasi teknis
- `+` / `+++` di empat sudut hero (`absolute`, mono, `ink-muted`, `select-none`, offset 16px).
- `+++` di kanan judul sub-section Keahlian dan header mockup.
- Komentar gaya kode `// CORE TOOLSTACK:` di kotak toolstack (`border border-rule-line p-4`, hanya `lg` ke atas).
- Tag hero: teks dalam kurung siku `[ ... | ... ]`, `border border-rule-line px-3 py-1.5`.

### 5.7 Daftar berpenanda `+`
`ul.space-y-4` mono; tiap `li` flex `items-start space-x-4` dengan `+` bold `text-ink` lalu teks `ink-muted`.

### 5.8 Kartu pengalaman
Kolom `flex flex-col justify-between space-y-8`. Atas: **date stamp** (kotak border, mono `text-xs`, `px-4 py-2`), H3 bold, organisasi mono `ink-muted`, deskripsi. Bawah: `border-t rule-line-subtle`, dua label mono 11px (jenis kiri, kategori kanan).
Date stamp item terbaru memakai `border-ink`; yang lain `border-rule-line`. Ini penanda "terkini".

### 5.9 Sel footer
Label 11px uppercase `ink-muted` (`mb-2`) → tautan utama bold `ink` (hover underline) → baris sekunder 11px `ink-muted` (`mt-1`). Tautan eksternal memakai `target="_blank" rel="noopener noreferrer"`.

---

## 6. Interaksi

| Elemen | Efek |
|---|---|
| Tautan nav | warna → `ink-muted` (`transition-colors`) |
| Paper-box button | lihat 5.3 |
| Kartu proyek | latar `paper-dark/30`, border mockup → ink, judul digarisbawahi |
| Tautan footer | underline |
| Seleksi teks | invers ink/paper |

Tidak ada animasi scroll, parallax, atau transisi halaman. Tidak ada state `focus-visible` kustom.

---

## 7. Responsif

- Mobile-first; semua grid runtuh jadi satu kolom dengan `divide-y`.
- Perubahan utama: `md` menampilkan nav dan memperbesar padding; `lg` mengaktifkan grid 2 kolom Works, 12 kolom Keahlian, toolstack box, dan 4 kolom footer.
- Tipografi hero meningkat bertahap: 5xl → 7xl → 9xl.

---

## 8. Aksesibilitas

Sudah baik:
- Kontras `ink` di atas `paper` sangat tinggi; `ink-muted` di atas `paper` kira-kira 6.8:1 (perkiraan, lolos AA).
- Tautan eksternal memakai `rel="noopener noreferrer"`.
- Hirarki heading: satu H1, H2 per section, H3 per item.

Perlu diperhatikan:
- Teks mockup 9px dan 10px, serta label 11px, kecil untuk dibaca.
- Tidak ada menu navigasi di bawah 768px.
- Tidak ada `:focus-visible` kustom; bergantung pada outline bawaan browser.
- `<html lang="en">` padahal konten berbahasa Indonesia (seharusnya `id`).
- Tidak ada `<meta name="description">`, Open Graph, atau skip link.

---

## 9. Temuan pada kode

1. Kelas `.grid-cross` dan `.cross-top-left/right`, `.cross-bottom-left/right` terdefinisi tetapi tidak dipakai; penanda `+` di hero ditulis manual.
2. Token `tracking-tighter` dan `tracking-widest-tech` tidak terpakai.
3. Warna `#8c8a82` (hanya di `.grid-cross`) bukan token.
4. `<body>` tidak punya kelas dasar: font dan warna teks default belum diatur global, setiap elemen menyetel sendiri `font-grotesk`/`font-mono`/`text-ink`. Teks tanpa kelas akan memakai font dan warna bawaan browser.
5. Latar halaman ditulis ulang di `Layout.astro` sebagai hex `#f3f2ee` alih-alih token `paper`.
6. `--font-grotesk` dan `--font-mono` tidak punya fallback (mis. `sans-serif`, `monospace`), sehingga muncul font bawaan sementara saat font Google belum termuat.
7. Tombol sekunder hero menulis `hover:bg-ink hover:text-paper` yang sudah ditangani `.paper-box-button:hover`.
8. Tautan di kartu proyek tidak memakai `target`/`rel`, berbeda dengan footer.
9. Hero H1 dibatasi `max-w-2xl`, sehingga di `lg:text-9xl` nama pasti terpecah ke beberapa baris.

---

## 10. Rekomendasi (opsional)

- Tambahkan `body { @apply bg-paper text-ink font-grotesk; }` di `global.css` dan hapus gaya latar di `Layout.astro`.
- Tambahkan fallback font di token.
- Tambahkan menu mobile (atau minimal tautan ringkas) agar navigasi tersedia di bawah `md`.
- Tambahkan `:focus-visible` dengan `outline` ink agar konsisten dengan estetika.
- Hapus kelas dan token yang tidak terpakai, atau mulai memakainya.
- Ubah `lang` ke `id`, tambahkan meta description dan OG.

---

## 11. Checklist komponen baru

1. Latar `paper` (atau `paper-dark` untuk panel); teks `ink` / `ink-muted`.
2. Pembagi dengan `rule-line` (internal kartu: `rule-line-subtle`), 1px, tanpa radius.
3. Judul grotesk (semibold/bold, tracking ketat), label dan metadata mono uppercase.
4. Penanda bernomor `[ 0N ]` atau `+` untuk struktur.
5. Tombol memakai `.paper-box-button`.
6. Padding mengikuti `p-6 md:p-10/12`.
7. Pastikan runtuh jadi satu kolom di mobile dengan `divide-y`.
