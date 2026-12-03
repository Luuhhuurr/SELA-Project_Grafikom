# SELA

**Game naratif first-person tentang tujuh hari terakhir seorang lulusan Informatika di kamar kos.**

> *"Sebentar lagi harus menjawab. Belum tentu harus mengiyakan."*

![Key Art SELA](Docs/visuals/00-key-art.jpg)

SELA adalah gim naratif orang pertama yang berisi tentang mencari kerja. Pemain berperan sebagai Raka, lulusan Informatika yang sudah delapan bulan mengirim lamaran tanpa balasan. Saat masa sewa kosnya tinggal tujuh hari, Raka harus memilih: menerima salah satu tawaran yang masuk akal, pulang dengan rencana lanjutan, atau menyetujui kontrak yang mengunci kebebasannya.

Yang membuat SELA berbeda dari game "cari kerja" pada umumnya: game ini tidakMengajarkanmoral dalam bentuk kuis. Ia memaksa pemain membaca syarat kerja dengan kepala dingin, membedakan bukti kemampuan dari klaim yang belum dapat dipertanggungjawabkan, lalu membiarkan pemain hidup dengan konsekuensinya sendiri.

**Tugas mata kuliah:** Grafika Komputer
**Institusi:** Universitas Negeri Semarang (UNNES)
**Peran saya:** Narrative & UI

---

## Table of Contents

- [Tentang Project](#tentang-project)
- [Gameplay & Sistem](#gameplay--sistem)
- [Tiga Ending](#tiga-ending)
- [Screenshots](#screenshots)
- [Kontrol](#kontrol)
- [Tech Stack](#tech-stack)
- [Struktur Project](#struktur-project)
- [Tim](#tim)
- [Menjalankan Project](#menjalankan-project)
- [Testing & Build](#testing--build)
- [Dokumen](#dokumen)
- [Atribusi Aset](#atribusi-aset)

---

## Tentang Project

| Aspek | Detail |
| --- | --- |
| Platform | PC Windows, dimainkan secara luring |
| Engine | Unity 6000.3.27f2, URP |
| Perspective | First-person, single-player |
| Genre | Psychological narrative, eksplorasi ruang, pengelolaan aktivitas ringan |
| Durasi | 45–60 menit untuk satu permainan pertama |
| Struktur | Maksimal tujuh hari, waktu jam harian `08:00–22:00`, tiga ending |
| Setting | Kamar kos dan lorong pendek di kota fiktif Indonesia |
| Fokus SDG | SDG 3 (Good Health and Well-Being), SDG 8 (Decent Work and Economic Growth) |

Desainnya bertumpu pada hubungan antara **meja lamaran** dan **ruang fisik**. Bukti yang dipelajari pemain di meja juga menjadi pegangan ketika kamar berubah — bukan dipindahkan sebagai paket game dari judul referensi lain.

---

## Gameplay & Sistem

### Loop Inti

Waktu bergerak secara diskret sesuai durasi tiap aktivitas (`1`, `2`, atau `3` jam). Pemain memilih aktivitas dari Kamar 07, LOTENG, atau BERJALAN, lalu melihat konsekuensinya sebelum hekt.

```text
Pilih Aktivitas → Konsumsi Waktu (1–3 jam) → Tekanan Bertambah / Bukti Terkumpul
      ↑                                                            ↓
      └──────────── Periksa Papan Bukti & Jam Harian ←────────────┘
```

### Sistem Utama

**Jam Harian & Siklus Cahaya.** Tujuh hari, tiga sesi per hari, transisi pencahayaan Pagi/Siang/Malam yang memengaruhi mood ruang.

**Tekanan & Jeda.** Nilai Tekanan (0–6) adalah abstraksi kebutuhan permainan, bukan diagnosis atau ukuran kewarasan. Saat Tekanan mencapai batas, terjadi **Jeda**: pemain harus memilih cara pemulihan (istirahat, berjalan sebentar, atau menghubungi Dita). Tekanan tinggi **tidak mengakhiri permainan** — ruang pemulihan selalu tersedia.

**Meja Bukti.** Papan fisik di atas meja dengan kartu bukti berlabel `E0`, `E1`, `E2`:

| Bukti | Isi | Kebutuhan |
| --- | --- | --- |
| `E0` Proyek kuliah | Foto hasil proyek + keterangan sebagai anggota tim | Tersedia sejak awal |
| `E1` Antarmuka formulir | Gambar sebelum/sesudah, label input, pesan kesalahan yang diperbaiki | Syarat tawaran A & B |
| `E2` Catatan pengujian | Tiga kasus uji: kolom kosong, format salah, data valid | Syarat tambahan tawaran B |

**Retakan Ruang.** Pada Hari ke-2, ke-4, dan ke-6, ruang kamar berubah. Meja terasa menjauh, pintu memiliki nama yang tidak pernah dicat siapa pun, dan kursi-kursi kosong memenuhi kamar. Retakan adalah representasi fisik dari tekanan yang menumpuk — dan pemulihannya adalah mencocokkan benda nyata dengan informasi yang sudah diketahui pemain.

**Pemeriksaan Tawaran.** Tiga perusahaan, masing-masing diuji lewat empat aspek yang sama: siapa pendampingnya, apa tugas awalnya, bagaimana durasi kerjanya, dan apakah dokumen asli diminta. Penandaan pemain dibandingkan dengan temuan — tanpa skor benar/salah. Informasi yang belum terjawab tetap berlabel **Perlu ditanyakan**.

| | Studio Lajur | Koperasi Pijar | Akses Prima |
| --- | --- | --- | --- |
| Posisi | Junior UI Implementer | Web Support | Operator Digital |
| Gaji | Rp4.200.000/bulan | Rp3.800.000/bulan | s/d Rp12.000.000 |
| Jam kerja | 40 jam/minggu | 35 jam/minggu | Mengikuti kebutuhan |
| Dokumen asli | Dipegang pekerja | Tidak diminta | **Diminta** |
| Catatan | Pendamping & lembur tercatat | Pendamping, tugas awal terbatas | Alamat & kontak tidak konsisten |

---

## Tiga Ending

Pemain punya kebebasan penuh — semua ending bisa dicapai, dan masing-masing dapat ditelusuri kembali ke keputusan terakhir.

**Mulai dengan Batas.** Menerima tawaran yang jelas dan bisa dijelaskan sendiri.
**Pulang, Bukan Selesai.** Kembali ke rumah dengan rencana, bukan sebagai pertarungan.
**Kontrak yang Mengunci.** Menyetujui tawaran berisiko yang mengunci batas yang ingin dipertahankan pemain.

---

## Screenshots

**Ruang kamar kos — sudut pandang orang pertama**

![Kamar Kos First Person](Docs/visuals/01-kamar-kos-firstperson.webp)

**HUD saat eksplorasi**

![HUD Gameplay](Docs/visuals/03-hud-gameplay-free-roam.webp)

**Antarmuka laptop — verifikasi lowongan**

![Antarmuka Laptop](Docs/visuals/04-antarmuka-laptop-verifikasi.webp)

**Meja Bukti — penyusunan portofolio**

![Meja Bukti](Docs/visuals/05-papan-bukti-closeup.webp)

**Retakan Ruang 1 — meja menjauh**

![Retakan Ruang 1](Docs/visuals/07-retakan-ruang-1-meja-menjauh.webp)

**Retakan Ruang 2 — pintu yang bernama**

![Retakan Ruang 2](Docs/visuals/08-retakan-ruang-2-pintu-bernama.webp)

**Map Kontrak — keputusan akhir**

![Map Kontrak](Docs/visuals/10-map-kontrak-keputusan-final.webp)

**Tiga ending**

![Tiga Ending](Docs/visuals/11-tiga-ending-sela.webp)

Galeri visual lengkap ada di [Docs/visuals/README.md](Docs/visuals/README.md).

---

## Kontrol

| Aksi | Tombol |
| --- | --- |
| Bergerak | `W` `A` `S` `D` |
| Melihat | Mouse |
| Interaksi | `E` |
| Buka ponsel (saat dipegang) | `P` |
| Letakkan barang | `G` |
| Bangun dari kursi / kasur | `Q` |
| Buka Catatan | `Tab` |
| Pindah fokus di UI | Panah / `Tab` |
| Pilih | `Enter` / `Spasi` |
| Gulir | `Page Up` / `Page Down` |
| Kembali / Pause | `Esc` |

---

## Tech Stack

| Layer | Teknologi |
| --- | --- |
| Engine | Unity 6000.3.27f2 |
| Rendering | URP 17.0.1, lilToon (toon shader) |
| Input | Input System 1.20.1 |
| UI | uGUI 2.0.0 + Figma UI Toolkit 1.0.0 |
| Navigation | AI Navigation 2.0.0 |
| Testing | Unity Test Framework 1.4.2 (EditMode) |
| Version Control | Git + Git LFS (model, tekstur, audio) |
| Build | Windows Standalone |

**Assembly setup** — pemisahan logika agar narrative tidak tercampur dengan sistem:

| Assembly | Isi |
| --- | --- |
| `SELA.Core` | State aktivitas, event, jam harian, stat Tenaga/Tekanan, save/load |
| `SELA.Narrative` | Semua teks dan data konten |
| `SELA.Core.Tests` | 32 test EditMode untuk `SELA.Core` |

---

## Struktur Project

```text
Assets/_SELA/
├── Scenes/          MainMenu, Kos_Main, Kos_RetakanSatu/Dua/Tiga, scene test
├── Scripts/
│   ├── Gameplay/    Core (jam, stat, event, save) — 51 file
│   ├── UI/          HUD, laptop, CV, Ponsel, Catatan, Map Tawaran, menu — 38 file
│   ├── Interaction/ Sistem interaksi objek & WorldObjectHook — 18 file
│   ├── Player/      First-person controller — 12 file
│   ├── Retakan/     Logika Retakan Ruang 1–3 — 12 file
│   ├── Audio Manager/ Audio & caption — 10 file
│   ├── Narrative/   Data konten (SelaContent) — 8 file
│   ├── QA/          Visible playtester — 4 file
│   ├── Editor/      Editor tooling — 12 file
│   └── Tests/       EditMode tests
├── Art/             Model, material, tekstur — 296 file
├── Prefabs/         Prefab gameplay — 146 file
├── Animations/      Animasi karakter — 78 file
├── Resources/       Font, sprite, UI — 63 file
├── Audio/           Musik, ambience, SFX — 41 file
├── UI/              Template UI Toolkit — 18 file
└── Data/            Konfigurasi data gameplay

SourceArt/           File sumber Blender & texture artist
Docs/                GDD, naskah, design doc, roadmap, galeri visual
```

Skrip: **79 file C#, ±25.000 baris**.

---

## Tim

| Peran | Anggota | Kontribusi |
| --- | --- | --- |
| Gameplay & Sistem | Steven Bong (2404130097) | Gerak first-person, interaksi, jam harian, stat Tenaga/Tekanan, pemicu Retakan/Jeda, save/load |
| Narrative & UI | **Luhur Pangaribowo Handaruaji (2404130093)** | Naskah, data konten, HUD, laptop, CV, interview, Map Tawaran, Ponsel, Catatan, menu, aksesibilitas |
| 3D & Audio | Naila Rifda Rahmah (2404130052) | Model modular, NPC 3D, lighting, 3 Retakan, audio & caption |

Tiga anggota, produksi empat hingga enam minggu.

---

## Menjalankan Project

**Prasyarat:** Unity 6000.3.27f2 (Unity Hub), Git, dan Git LFS.

```bash
git clone https://github.com/Luuhhuurr/SELA-Project_Grafikom.git
cd SELA-Project_Grafikom
git lfs install --local
git lfs pull
```

1. Buka folder proyek di Unity Hub, tunggu impor paket dan aset selesai.
2. Buka [MainMenu.unity](Assets/_SELA/Scenes/MainMenu/MainMenu.unity).
3. Tekan **Play**.

> Scene `Kos_Main` dapat langsung dibuka untuk masuk ke gameplay tanpa lewat menu.

---

## Testing & Build

**Test EditMode**

1. Buka **Window → General → Test Runner**.
2. Pilih tab **EditMode**, jalankan `SELA.Core.Tests`.

**Build Windows**

1. **File → Build Profiles**, pilih profil **Windows**.
2. Daftar produksi: `MainMenu`, `Kos_Main`, `Kos_RetakanSatu`, `Kos_RetakanDua`, `Kos_RetakanTiga`.
3. **Build** ke folder kosong di `Builds/`.
4. Distribusikan folder hasil build beserta `SELA.exe`, folder data, dan DLL pendampingnya.

**Checklist rilis:** uji jalur Keputusan Akhir dari Map Tawaran, *Continue* di tengah Retakan, dan *Tinjau Keputusan Terakhir* dari epilog. Ulangi layar utama di 720p dan 1080p dengan teks 100%, 125%, dan 150%.

Autosave dan checkpoint awal hari disimpan di `Application.persistentDataPath` — pada Windows: `%USERPROFILE%\AppData\LocalLow\DefaultCompany\sela`.

---

## Dokumen

| Dokumen | Isi |
| --- | --- |
| [GDD.md](Docs/GDD.md) | Game Design Document lengkap — sistem, angka, dan aturan main |
| [NASKAH.md](Docs/NASKAH.md) | Naskah final dan aturan cerita |
| [DESIGN.MD](Docs/DESIGN.MD) | Panduan tampilan, palet, tipografi, dan aset |
| [ROADMAP_PLAYABLE.md](Docs/ROADMAP_PLAYABLE.md) | Roadmap dan daftar QA |
| [AUDIO_CREDITS.md](Docs/AUDIO_CREDITS.md) | Inventaris sumber audio |
| [visuals/README.md](Docs/visuals/README.md) | Galeri visual + penjelasan setiap aset |
| [Kelompok SELA.pptx](Docs/Kelompok%20SELA.pptx) | Presentasi kelompok |

---

## Atribusi Aset

- **lilToon** — toon shader untuk URP, lisensi MIT.
- **RoloArt / Ren** — model karakter dan animasi, lisensi UCL3.0.
- Aset dan sumber suara asli dibuat oleh tim; lihat [AUDIO_CREDITS.md](Docs/AUDIO_CREDITS.md) untuk inventaris lengkap.

---

<div align="center">

**SELA** — Proyek Tugas Besar Grafika Komputer
Universitas Negeri Semarang

</div>
