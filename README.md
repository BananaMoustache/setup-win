# Catatan Troubleshooting Windows
 
Catatan masalah yang saya temui di Windows 10 saat memakai PowerShell, WSL, dan Node.js.
 
## Daftar Isi
 
1. [WSL: gagal install Kali Linux (0x80070005)](#1-wsl-gagal-install-kali-linux-0x80070005)
2. [Update Node.js](#2-update-nodejs)
3. [npm/npx: running scripts is disabled](#3-npmnpx-running-scripts-is-disabled)
4. [npx tanpa nama paket](#4-npx-tanpa-nama-paket)
 
---
 
## 1. WSL: gagal install Kali Linux (0x80070005)
 
**Status: belum terkonfirmasi selesai.**
 
Perintah:
 
```powershell
wsl --install -d kali-linux
```
 
Error:
 
```text
An error occurred during installation. Distribution Name: 'Kali Linux Rolling' Error Code: 0x80070005
```
 
Saat menjalankan `wsl --update` juga muncul:
 
```text
The requested operation requires elevation.
```
 
**Penyebab:** `0x80070005` berarti *Access Denied* (masalah izin).
 
**Langkah yang bisa dicoba:**
 
1. Buka PowerShell dengan **Run as administrator**.
2. Pastikan benar-benar admin (hasilnya harus `True`):
 
   ```powershell
   ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
   ```
 
3. Update WSL, lalu install tanpa Microsoft Store:
 
   ```powershell
   wsl --update
   wsl --install -d kali-linux --web-download
   ```
 
4. Jika `wsl --update` tetap gagal, unduh file `.msi` dari [rilis WSL](https://github.com/microsoft/WSL/releases/latest), restart komputer, lalu jalankan installer tersebut.
 
## 2. Update Node.js
 
Cek versi:
 
```powershell
node -v
```
 
Update dengan winget (PowerShell admin):
 
```powershell
winget upgrade OpenJS.NodeJS.LTS
```
 
Alternatif: unduh installer LTS dari [nodejs.org](https://nodejs.org). Setelah update, tutup dan buka lagi terminal.
 
## 3. npm/npx: running scripts is disabled
 
Error:
 
```text
npm.ps1 cannot be loaded because running scripts is disabled on this system.
```
 
**Penyebab:** Execution Policy PowerShell memblokir script `.ps1`.
 
**Solusi:**
 
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```
 
**Alternatif tanpa mengubah pengaturan:**
 
```powershell
npm.cmd -v
npx.cmd -v
```
 
## 4. npx tanpa nama paket
 
Menjalankan `npx` saja akan membuka shell baru (*npm script environment*). Ini bukan error. Ketik `exit` untuk keluar.
 
Pakai `npx` dengan nama paket:
 
```powershell
npx cowsay halo
```
 
