# zapfast-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`zapfast-bin`** (Fast native WhatsApp client built with Rust and egui) dari [https://github.com/crmne/zapfast](https://github.com/crmne/zapfast).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[zapfast-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/zapfast-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu zapfast-bin
```
