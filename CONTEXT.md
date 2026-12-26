# CONTEXT.md — template-buku-TA-ITS

> Baseline context untuk AI/agent yang bekerja di folder ini. README.md ditujukan untuk manusia (cara pakai singkat); file ini ditujukan untuk AI — peta struktur, aturan edit, dan checklist tugas yang sering diminta, supaya tidak perlu menebak-nebak ulang tiap sesi.

## 1. Apa ini

Template [Typst](https://typst.app) untuk **Buku Tugas Akhir S-1** — Institut Teknologi Sepuluh Nopember (ITS). Kode MK default `EF234801` (sesuaikan di `data.yaml` kalau beda departemen/prodi).

- **Bilingual**: setiap halaman legal (judul, lembar pengesahan, pernyataan, abstrak) dicetak dua kali — versi Indonesia lalu versi Inggris.
- Acuan resmi: `references/PEDOMAN-PENYUSUNAN-TUGAS-AKHIR-2022-ITS.pdf` dan `references/Template-TA.docx` / `.pdf`.
- Dokumen ini dipakai untuk **laporan akhir Tugas Akhir** (bukan proposal/draft tahap awal) — isinya lengkap: pernyataan orisinalitas, pernyataan etik AI, abstrak bilingual, kata pengantar, hingga biodata penulis.

## 2. Aturan paling penting (baca ini dulu)

1. **`data.yaml` adalah satu-satunya sumber data identitas** — judul (ID+EN), mahasiswa, pembimbing, ko-pembimbing, penguji, institusi, tahun/bulan/tanggal. Jangan hardcode di `content/*.typ`.
2. **Jangan ubah `main.typ` dan isi folder `template/`** kecuali diminta eksplisit (tambah/kurang bab, ubah layout).
3. Tiga level penanda di baris komentar atas tiap file `content/`:
   - `// AUTO` → mesin, jangan diubah.
   - `// WAJIB EDIT` → harus diisi penulis (abstrak, kata pengantar, bab, biodata).
   - `// OPSIONAL EDIT` → boleh ditambah/dihapus sesuai kebutuhan (daftar singkatan, daftar simbol, lampiran, BAB 6).
4. `ko-pembimbing` di `data.yaml` boleh array kosong `[]` jika mahasiswa tidak punya ko-pembimbing — jangan hapus key-nya, cukup kosongkan isinya.
5. Path gambar di `content/chapters/*.typ` dihitung relatif dari `template/`, jadi selalu diawali `../assets/...`.

## 3. Struktur direktori beranotasi

```
main.typ                          AUTO  — orchestrator dokumen, jangan diubah
data.yaml                         WAJIB EDIT — semua metadata TA
daftar-pustaka.bib                sumber sitasi BibTeX
typst.toml                        metadata paket Typst

content/
  00-cover.typ                    AUTO — sampul luar (biru), dari data.yaml
  01-halaman-judul.typ            AUTO — halaman judul dalam (putih)
  02-lembar-pengesahan.typ        AUTO — ID & EN, dari data.yaml
  03-pernyataan-orisinalitas.typ  AUTO — ID & EN, dari data.yaml
  04-pernyataan-ai.typ            AUTO — pernyataan etik penggunaan AI generatif
  05-abstrak.typ                  WAJIB EDIT — abstrak ID+EN (200–400 kata) + kata kunci
  06-kata-pengantar.typ           WAJIB EDIT — maks. 1 halaman
  07-daftar-isi.typ               AUTO — otomatis dari heading
  08-daftar-gambar.typ            AUTO — otomatis dari #gambar()
  09-daftar-tabel.typ             AUTO — otomatis dari figure tabel
  10-daftar-kode-semu.typ         AUTO — otomatis dari #kode-semu()
  11-daftar-kode-sumber.typ       AUTO — otomatis dari #kode-sumber()
  12-daftar-singkatan.typ         OPSIONAL EDIT — tambah/hapus baris
  13-daftar-simbol.typ            OPSIONAL EDIT — tambah/hapus baris
  14-daftar-pustaka.typ           AUTO — dari daftar-pustaka.bib
  15-lampiran.typ                 OPSIONAL EDIT — hapus/ganti sesuai kebutuhan
  16-biodata-penulis.typ          WAJIB EDIT — foto 4×6, riwayat pendidikan, prestasi
  chapters/
    01-bab1.typ                   WAJIB EDIT — BAB 1: Pendahuluan
    02-bab2.typ                   WAJIB EDIT — BAB 2: Tinjauan Pustaka
    03-bab3.typ                   WAJIB EDIT — BAB 3: Metodologi
    04-bab4.typ                   WAJIB EDIT — BAB 4: Hasil dan Pembahasan
    05-bab5.typ                   WAJIB EDIT — BAB 5: Kesimpulan dan Saran
    06-bab6.typ                   OPSIONAL EDIT — hapus kalau tidak dipakai

template/                         AUTO — engine tata letak, jangan diubah
  template.typ, lib.typ, helpers.typ, gambar.typ, kode-sumber.typ, kode-semu.typ,
  timeline-table.typ, allow-table-break.typ, halaman-kosong.typ, headz.typ,
  entry-fields.typ, toc-entry-fn.typ

assets/
  brand/                          logo ITS
  figures/                        gambar penulis (ada contoh: design-thinking-process.jpg,
                                   foto-penulis.png, ttd-shutterstock.png)

references/
  PEDOMAN-PENYUSUNAN-TUGAS-AKHIR-2022-ITS.pdf   pedoman resmi tertinggi — rujuk ke sini
  Template-TA.docx / .pdf                       acuan format resmi
```

## 4. Skema `data.yaml`

Struktur **bilingual** — hampir semua field teks punya `id:` dan `en:`:

```yaml
print-ready: true                  # true: margin cermin + halaman kosong; false: soft copy

kode-mk: "EF234801"

judul: { id: "...", en: "..." }

mahasiswa: { nama, nrp }

pembimbing: { nama, nip }
ko-pembimbing:                     # boleh [] jika tidak ada
  - { nama, nip }

penguji:                           # array, bisa lebih dari satu
  - nama: "..."
    label: { id: "Penguji", en: "Examiner 1" }

institusi:
  prodi:      { id, en }
  departemen: { id, en }
  fakultas:   { id, en }
  nama: "Institut Teknologi Sepuluh Nopember"
  kota: "Surabaya"

tahun: "..."
bulan: { id, en }
tanggal: "..."
```

## 5. Konvensi penulisan konten (helper functions, auto-import di tiap bab)

| Fungsi | Kegunaan |
|---|---|
| `#gambar(...)` | Sisipkan gambar + caption + label otomatis → masuk Daftar Gambar |
| `#kode-sumber(...)` | Blok kode sumber + syntax highlight → masuk Daftar Kode Sumber |
| `#kode-semu(...)` | Blok pseudocode/algoritma → masuk Daftar Kode Semu |
| `#timeline-table(...)` | Tabel jadwal (Gantt-style) |
| `#allow-table-break[...]` | Tabel panjang yang boleh terpotong antar halaman |
| `@kunci-sitasi` | Sitasi pustaka dari `daftar-pustaka.bib`, format `template/its-apa.csl` |

Lihat contoh pemakaian nyata di `content/chapters/*.typ` sebelum menulis pola baru.

## 6. Urutan halaman & penomoran

| Bagian | Penomoran |
|---|---|
| Cover | — (tanpa nomor) |
| Halaman Judul, Lembar Pengesahan, Pernyataan, Abstrak, Kata Pengantar, Daftar-daftar | Romawi kecil (i, ii, iii…) |
| BAB 1 – BAB 5/6, Daftar Pustaka | Arab (1, 2, 3…) |
| Lampiran, Biodata Penulis | Menyambung Arab |

Setiap bagian bilingual dicetak ID lalu EN berurutan, diselingi `#halaman-kosong(lang: ...)`.

## 7. Alur kerja standar

1. Edit `data.yaml` dengan data TA asli.
2. Tulis `content/05-abstrak.typ` (ID+EN), `content/06-kata-pengantar.typ`.
3. Tulis `content/chapters/01-bab1.typ` s.d. `05-bab5.typ` (dan `06-bab6.typ` jika dipakai).
4. Isi `content/14-daftar-pustaka.typ`'s source `daftar-pustaka.bib`, `content/15-lampiran.typ`, `content/16-biodata-penulis.typ`.
5. Taruh gambar di `assets/figures/`.
6. Compile:
   ```bash
   typst compile main.typ
   typst compile main.typ NamaLengkap-NRP-TugasAkhir.pdf
   typst watch main.typ
   ```

## 8. Checklist tugas umum yang sering diminta ke AI

- **"Isi Bab N"** → edit `content/chapters/0N-babN.typ` saja.
- **"Tambah bab baru"** → buat `content/chapters/0N-babN.typ`, uncomment/tambahkan `#include "content/chapters/0N-babN.typ"` di `main.typ`.
- **"Hapus BAB 6"** → hapus/comment baris `#include "content/chapters/06-bab6.typ"` di `main.typ`, file `06-bab6.typ` ditandai OPSIONAL jadi aman dihapus.
- **"Ganti nama/pembimbing/penguji/judul"** → edit `data.yaml`, bukan `content/`.
- **"Mahasiswa tidak punya ko-pembimbing"** → set `ko-pembimbing: []` di `data.yaml`, jangan hapus key.
- **"Compile ke PDF"** → `typst compile main.typ`.
- **"Tambah daftar singkatan/simbol/lampiran baru"** → edit langsung file OPSIONAL terkait, tidak perlu ubah `main.typ`.

## 9. Batasan untuk AI

- Jangan ubah file bertanda `// AUTO` kecuali user eksplisit minta ubah layout/struktur bab.
- Jangan hardcode data yang semestinya berasal dari `data.yaml`.
- Jangan commit/push tanpa diminta — ini repo git sendiri.
- Untuk pertanyaan format resmi (margin, jenis huruf, urutan wajib), rujuk `references/PEDOMAN-PENYUSUNAN-TUGAS-AKHIR-2022-ITS.pdf` sebagai sumber kebenaran tertinggi, bukan asumsi.
