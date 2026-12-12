# Panduan Rules dan Skills di Antigravity (Windows)
 
Catatan cara memakai **rules** (aturan yang dibaca agent) dan **skills** (keahlian yang dipakai saat dibutuhkan) di Google Antigravity.
 
## Daftar Isi
 
1. [Perbedaan Rules dan Skills](#1-perbedaan-rules-dan-skills)
2. [Memasang aturan Karpathy](#2-memasang-aturan-karpathy)
3. [Membuat skill sendiri](#3-membuat-skill-sendiri)
4. [Cara memakai](#4-cara-memakai)
5. [Kalau tidak terbaca](#5-kalau-tidak-terbaca)
6. [Sumber](#6-sumber)
 
## 1. Perbedaan Rules dan Skills
 
| | Rules | Skills |
|---|---|---|
| File | `AGENTS.md` / `GEMINI.md` / `.agents/rules/*.md` | `SKILL.md` |
| Kapan dipakai | Ikut dimuat sebagai panduan | Saat relevan atau dipanggil |
| Cocok untuk | Gaya kerja dan aturan project | Alur kerja khusus, misalnya review kode |
 
## 2. Memasang aturan Karpathy
 
Sumber: [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills). Isinya empat prinsip:
 
1. **Think Before Coding**: jangan asal berasumsi, tanya kalau ragu.
2. **Simplicity First**: tulis kode seperlunya.
3. **Surgical Changes**: ubah hanya yang diminta.
4. **Goal-Driven Execution**: tentukan cara mengecek hasilnya.
 
> Perintah di bawah **menimpa** `AGENTS.md` yang sudah ada. Kalau sudah punya, salin isinya secara manual.
 
**Untuk satu project** (jalankan di folder project):
 
```powershell
curl.exe -f -o AGENTS.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```
 
**Untuk semua project:**
 
```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini"
curl.exe -f -o "$HOME\.gemini\AGENTS.md" https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```
 
## 3. Membuat skill sendiri
 
### Lokasi
 
| Lokasi | Berlaku untuk |
|---|---|
| `<project>\.agents\skills\<nama-skill>\SKILL.md` | Satu project |
| `%USERPROFILE%\.gemini\config\skills\<nama-skill>\SKILL.md` | Semua project |
| `%USERPROFILE%\.gemini\config\plugins\<plugin>\skills\<nama-skill>\SKILL.md` | Skill bawaan plugin |
 
### Contoh: skill code-reviewer
 
Buat folder dan file:
 
```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills\code-reviewer"
notepad "$HOME\.gemini\config\skills\code-reviewer\SKILL.md"
```
 
Isi `SKILL.md`:
 
```markdown
---
name: code-reviewer
description: Review kode untuk mencari bug, masalah keamanan, dan kode yang terlalu rumit. Pakai saat user minta review atau cek kode.
---
 
# Code Reviewer
 
## Langkah
 
1. Baca kode yang diminta, jangan langsung mengubahnya.
2. Cari bug dan kasus yang belum ditangani.
3. Cek keamanan: password atau API key di dalam kode, input yang tidak divalidasi.
4. Cari bagian yang terlalu rumit atau berulang.
 
## Format laporan
 
Urutkan dari yang paling penting:
 
- **Tingkat:** tinggi / sedang / rendah
- **Lokasi:** nama file dan baris
- **Masalah:** apa yang salah dan dampaknya
- **Saran:** cara memperbaikinya
 
Tunggu persetujuan user sebelum mengedit file.
```
 
Struktur foldernya:
 
```text
code-reviewer/
├── SKILL.md      (wajib)
├── scripts/      (opsional)
├── examples/     (opsional)
└── resources/    (opsional)
```
 
## 4. Cara memakai
 
1. Buka folder project di Antigravity.
2. Mulai percakapan baru.
3. Panggil skill dengan `/code-reviewer`, atau tulis biasa: "tolong review file ini".
 
Contoh permintaan yang jelas:
 
> Login gagal walau password benar. Cari penyebabnya, perbaiki, lalu buktikan login berhasil. Jangan ubah bagian lain.
 
## 5. Kalau tidak terbaca
 
- Nama file harus `SKILL.md`, bukan `SKILL.md.txt`.
- Bagian `name` dan `description` di antara `---` harus ada.
- Mulai percakapan baru setelah menambah file.
- Cek daftar skill di menu **Customizations** pada panel agent.
 
## 6. Sumber
 
- [Dokumentasi Rules Antigravity](https://antigravity.google/docs/rules.md)
- [Dokumentasi Skills Antigravity](https://antigravity.google/docs/skills.md)
- [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)
 
