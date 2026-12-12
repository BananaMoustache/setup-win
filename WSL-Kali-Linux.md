# Install Kali Linux di WSL (Windows 10)
 
Catatan cara memasang Kali Linux di WSL, termasuk mengatasi error `0x80070005`.
 
## Masalah
 
```powershell
wsl --install -d kali-linux
```
 
```text
An error occurred during installation. Distribution Name: 'Kali Linux Rolling' Error Code: 0x80070005
```
 
`0x80070005` berarti **Access Denied** (masalah izin). Saat itu `wsl --update` juga menampilkan:
 
```text
The requested operation requires elevation.
```
 
## Solusi
 
### 1. Buka PowerShell sebagai Administrator
 
Tekan tombol **Windows**, ketik `powershell`, lalu pilih **Run as administrator**.
 
### 2. Cek hak admin dan fitur Windows
 
```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
wsl --status
Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux | Select-Object State
Get-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform | Select-Object State
```
 
Hasil yang diharapkan: `True`, `Default Version: 2`, `Enabled`, `Enabled`.
 
Jika ada fitur yang belum `Enabled`, aktifkan lalu restart:
 
```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```
 
### 3. Update WSL dan install Kali
 
Saya mengunduh installer WSL (`.msi`) langsung dari repo resminya, lalu menjalankannya:
 
1. Buka [rilis terbaru microsoft/WSL](https://github.com/microsoft/WSL/releases/latest).
2. Di bagian **Assets**, unduh file `.x64.msi` (untuk prosesor ARM: `.arm64.msi`).
3. Klik dua kali file tersebut dan ikuti installernya.
 
Setelah itu, jalankan di PowerShell admin:
 
```powershell
wsl --update --web-download
wsl --shutdown
wsl --install -d kali-linux --web-download
```
 
`--web-download` mengunduh langsung tanpa lewat Microsoft Store.
 
### 4. Buat akun Linux
 
Masukkan username dan password saat diminta. Password tidak tampil saat diketik.
 
## Setelah Install
 
Jalankan Kali:
 
```powershell
wsl -d kali-linux
```
 
Update paket (di dalam Kali):
 
```bash
sudo apt update && sudo apt full-upgrade -y
```
 
Cek versi WSL (di PowerShell):
 
```powershell
wsl -l -v
```
 
