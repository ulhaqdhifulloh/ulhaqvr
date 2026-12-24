<p align="center">
  <img src="assets/social-preview.png" alt="Banner Ulhaq Virtual (ulhaqvr)" width="100%" />
</p>

<h1 align="center">Ulhaq Virtual (<code>ulhaqvr</code>)</h1>

<p align="center">
  <strong>Offline-First · Model-Agnostic · Framework AI Agent Berpanduan Al-Quran</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Lisensi-Apache_2.0-10B981.svg" alt="Lisensi: Apache 2.0" /></a>
  <img src="https://img.shields.io/badge/Versi-v0.2.0-E5C158.svg" alt="Versi v0.2.0" />
  <img src="https://img.shields.io/badge/Status-Spesifikasi_%26_Blueprint-0F766E.svg" alt="Status: Spesifikasi & Blueprint" />
  <img src="https://img.shields.io/badge/Offline--First-Ya-0B1114.svg" alt="Offline-First: Ya" />
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>Bahasa Indonesia</strong>
</p>

---

## Ringkasan

**Ulhaq Virtual (`ulhaqvr`)** adalah framework AI Agent open-source yang bersifat *offline-first* dan *model-agnostic*, dirancang sebagai **Tubuh Virtual** di dunia digital. Sistem ini memisahkan *raga sistem* yang menetap (arsitektur, guardrail, tool, dan memori) dari *mesin aktivasi AI* yang dapat ditukar kapan saja (default LLM lokal kecil, opsional API cloud jika diaktifkan pengguna).

Tujuannya sederhana: membangun sistem yang tangguh, berprinsip, hemat sumber daya, dan tetap relevan meski model atau layanan cloud tertentu berubah di masa depan.

---

## Hierarki Tiga Tingkat

| Hirarki | Entitas | Peran | Pola Kendali |
| :--- | :--- | :--- | :--- |
| **Hirarki 1** | **Allah SWT** (merujuk pada **Al-Quran**) | Kompas moral & konstitusi etika tetap pada alur penalaran AI | *God-in-the-Loop* (KB lokal terverifikasi & sitasi) |
| **Hirarki 2** | **Manusia / Pengguna** (Jiwa & Pikiran) | Pemegang kehendak, persetujuan, review, dan tanggung jawab moral | *Human-in-the-Loop* (persetujuan rencana, review, intervensi) |
| **Hirarki 3** | **Tubuh Virtual** (`ulhaqvr`) | Wadah eksekusi digital dengan model AI sebagai **Sistem Saraf / Aktivator** | Skill modular, tool terisolasi & model dapat ditukar |

---

## Arsitektur Dual-Path

Tidak setiap tugas membutuhkan LLM. `ulhaqvr` memisahkan permintaan ke dalam dua jalur tegas:

```mermaid
flowchart LR
    P["User Prompt"] --> R{"Intent Router"}
    R -->|"No Need AI (Sederhana / Repetitif)"| D["Jalur Otomasi Deterministik (Nol Token + Pengingat Statis Opsional)"]
    R -->|"Need AI (Penalaran / Kompleks)"| C["Jalur Kognitif (Ketat Guardrail Al-Quran Hirarki 1 + Human-in-the-Loop)"]
    D --> O["Output"]
    C --> O
```

- **Jalur A — Jalur Kognitif (`Need AI`)**: Tunduk ketat pada Hirarki 1 (basis data Al-Quran lokal terverifikasi dengan sitasi wajib `QS. Surah:Ayat` — *bukan* hafalan mentah LLM, dan tegas *bukan* mufti/pembuat fatwa) serta persetujuan manusia dan audit terbatas.
- **Jalur B — Jalur Otomasi Deterministik (`No Need AI`)**: Tool/skrip terkurasi nol token untuk pekerjaan sederhana dan repetitif. Tidak memakai intervensi Al-Quran berbasis AI agar tetap efisien; pengingat statis non-AI dapat ditampilkan secara opsional.

---

## Indeks Dokumentasi

| Dokumen | Bahasa Indonesia | English (Utama) | Arsip |
| :--- | :--- | :--- | :--- |
| **White Paper (v0.2.0)** | [v0.2.0.id.md](docs/white-paper/v0.2.0.id.md) | [v0.2.0.md](docs/white-paper/v0.2.0.md) | [v0.1.0.id.md](docs/white-paper/v0.1.0.id.md) |
| **Blueprint Sistem (v0.2.0)** | [v0.2.0.id.md](docs/blueprint/v0.2.0.id.md) | [v0.2.0.md](docs/blueprint/v0.2.0.md) | [v0.1.0.tldr](docs/blueprint/v0.1.0.tldr) |
| **Tata Kelola & Keamanan** | — | [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | — |

---

## Struktur Repositori

```text
ulhaqvr/
├── .github/
│   ├── CODEOWNERS
│   └── ISSUE_TEMPLATE/
├── assets/                 # Ikon brand, paket favicon (SVG/ICO/PNG), social preview
├── docs/
│   ├── white-paper/        # v0.2.0 (EN/ID) + arsip v0.1.0 (ID)
│   └── blueprint/          # Blueprint Mermaid v0.2.0 (EN/ID) + arsip v0.1.0.tldr
├── CONTRIBUTING.md
├── LICENSE                 # Apache License 2.0
├── README.md               # Bahasa Inggris (utama)
├── README.id.md            # Bahasa Indonesia
└── SECURITY.md
```

---

## Roadmap

- [x] **Tahap 1 — Inisiasi & Peletakan Dasar**: White Paper (`v0.1.0` → `v0.2.0`)
- [x] **Tahap 2 — Visualisasi Alur Utama Sistem**: Blueprint (`v0.1.0` → `v0.2.0`)
- [ ] **Tahap 3 — Implementasi & Evaluasi (Berulang)**:
  - `v0.3.0`: Kerangka orkestrator Python / LangGraph, Dual-Path Intent Router, adapter Ollama, CLI
  - `v0.4.0`: KB lokal Al-Quran read-only terverifikasi dengan sitasi deterministik
  - `v0.5.0`: Registri tool deterministik terkurasi, *sandboxing*, loop audit terbatas, unit test & CodeQL
  - `v0.6.0+`: UI web/aplikasi lokal dengan RBAC dan memori persisten

---

## Tata Kelola & Kontribusi

`ulhaqvr` saat ini menerapkan model **Solo Maintainer / BDFL** yang dikelola oleh **Ulhaq D. (`@ulhaqdhifulloh`)**.

- Akses push langsung ke `main` terbatas hanya untuk `@ulhaqdhifulloh`.
- Masukan, diskusi, dan usulan perubahan disambut melalui **Discussions**, **Issues**, dan alur **Fork → Pull Request**.
- Setiap merge wajib melewati review dan persetujuan eksplisit pemilik repo.

Silakan baca [CONTRIBUTING.md](CONTRIBUTING.md) dan [SECURITY.md](SECURITY.md) sebelum mengirim perubahan atau laporan keamanan.

---

## Lisensi

Dirilis di bawah lisensi **Apache License 2.0**. Lihat [LICENSE](LICENSE) untuk ketentuan lengkap.
