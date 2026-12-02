# Setup Langsung Ubuntu Desktop untuk Hands-on

Panduan pemateri/asisten lab — Chongqing Webserver Workshop 2026

Jalankan persiapan pada Ubuntu Desktop yang sudah terpasang dan berhasil login. Instalasi Nginx, BIND9, zone DNS, sertifikat, dan halaman di web root tetap menjadi pekerjaan peserta sesuai pilihan A. Gunakan salinan VM lain untuk demo hasil akhir.

Jalankan satu blok setiap kali dan tunggu hingga selesai. Langkah jaringan dilakukan dari Terminal di jendela VM, bukan melalui SSH pada koneksi yang sedang diubah.

## 1. Periksa sistem dan akun

```bash
cat /etc/os-release
whoami
findmnt -n -o SOURCE,FSTYPE /
free -h
df -h /
ip -br -4 addr
ip route
```

Jika filesystem root berupa `overlay`, periksa apakah sistem masih merupakan sesi Live ISO. Selesaikan instalasi dan boot dari disk sebelum menyiapkan lingkungan permanen.

Target VM pada PC lab RAM 16 GB: RAM VM 4 GB dan 2 vCPU. Ruang disk dan alamat interface mengikuti hasil pemeriksaan VM ini; data LVM dari VM lama tidak digunakan untuk mengubah VM baru.

Panduan peserta menggunakan akun `ubuntu`. Periksa apakah akun tersebut ada:

```bash
getent passwd ubuntu
```

Jika belum ada dan akun workshop memang akan dibuat, gunakan akun administrator yang tersedia untuk menjalankan:

```bash
sudo adduser ubuntu
sudo usermod -aG sudo ubuntu
```

Tentukan password lab saat diminta. Kemudian login Desktop sebagai `ubuntu` untuk membuat folder materi dan pengaturan tampilan pada akun peserta. Jika akun peserta berbeda, sesuaikan username dan path `/home/ubuntu/` pada panduan sebelum kelas.

## 2. Pasang tools pendukung

```bash
sudo apt update
```

Jika muncul error unduhan repositori, perbaiki koneksi/mirror terlebih dahulu. Repositori harus memakai codename milik OS yang diperiksa pada langkah 1. Setelah indeks paket berhasil diperbarui:

```bash
sudo apt install -y nano curl wget git openssl dnsutils python3 man-db unzip ca-certificates openssh-server gnome-terminal
```

Periksa Firefox:

```bash
command -v firefox
```

Jika Firefox belum tersedia:

```bash
sudo apt install -y firefox
```

Daftar ini menyediakan editor, pengujian HTTP/DNS, Git, TLS, Python untuk preview/reverse proxy, manual Linux, dan SSH. Nginx dan daemon BIND9 disiapkan pada latihan peserta. [1]

Periksa kondisi paket latihan:

```bash
dpkg-query -W -f='${binary:Package}: ${Status}\n' nginx bind9 2>/dev/null
```

Jika muncul `install ok installed`, catat dan periksa konfigurasi yang sudah ada bersama asisten lab sebelum mereset salinan kelas. Baris `config-files` saja tidak menunjukkan daemon masih terpasang. Tidak ada perintah purge otomatis dalam persiapan ini.

## 3. Persiapan clipboard VirtualBox, jika diperlukan

Bagian ini hanya untuk Ubuntu yang berjalan di VirtualBox. Uji clipboard yang sudah ada terlebih dahulu. Periksa:

```bash
systemd-detect-virt
command -v VBoxClient
```

Untuk VM VirtualBox yang belum memiliki Guest Additions, paket guest Ubuntu dapat dipasang jika tersedia pada repositori rilisnya:

```bash
sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11
```

Paket ini tersedia di komponen multiverse pada Ubuntu 22.04/24.04. Jika paket tidak ditemukan, periksa komponen repositori bersama asisten lab. Jika Guest Additions dari ISO Oracle sudah terpasang, gunakan satu metode pengelolaan yang konsisten. Oracle menyarankan Guest Additions yang cocok dengan versi VirtualBox host. [2]

Setelah tahap persiapan selesai dan VM direboot, aktifkan **Devices → Shared Clipboard → Bidirectional**. Uji menyalin dari Terminal dengan Ctrl+Shift+C. Jika sesi Wayland tidak mendukung clipboard pada kombinasi versi yang dipakai, coba sesi Ubuntu on Xorg dari layar login bila tersedia. Keberhasilan clipboard harus diuji pada PC aktual.

## 4. Siapkan dua adapter jaringan VirtualBox

Pengaturan ini dilakukan saat VM Powered Off, melalui pengaturan Network di VirtualBox. Jika dua adapter sudah siap, lanjutkan ke konfigurasi Ubuntu di bawah.

| Adapter | Mode |
|---|---|
| Adapter 1 | NAT, Cable Connected aktif. |
| Adapter 2 | Host-only Adapter, Cable Connected aktif. |

Pada Windows, pilih/buat jaringan Host-only khusus workshop dengan alamat host `192.168.56.1/24`. Pastikan `.10` tidak dipakai DHCP atau VM lain pada jaringan yang sama. NAT menyediakan internet, sedangkan Host-only dipakai untuk akses lokal Windows dan VM. [3]

Di Terminal Ubuntu, periksa:

```bash
nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
ip -br link
ip route
```

Identifikasi NIC Host-only dengan mencocokkan MAC address di VirtualBox. Pada setup umum adapter 2 bernama `enp0s8`. Nama ini harus sesuai hasil pemeriksaan. Jika bukan `enp0s8`, ubah nilai `WORKSHOP_IFACE` pada blok berikut.

Jalankan seluruh blok ini dari Terminal lokal VM. Blok memakai profil khusus workshop dan menolak interface yang menjadi jalur default IPv4/IPv6. Jika interface tidak ada, unmanaged, atau bukan VM VirtualBox, blok berhenti dengan pesan.

```bash
(
  set -e
  WORKSHOP_IFACE="enp0s8"
  WORKSHOP_PROFILE="AN-Workshop-HostOnly"

  if [ "$(systemd-detect-virt || true)" != "oracle" ]; then
    echo "Blok Host-only ini khusus VM VirtualBox. Periksa jenis lingkungan terlebih dahulu."
    exit 1
  fi
  if ! ip link show dev "$WORKSHOP_IFACE" >/dev/null 2>&1; then
    echo "Interface tidak ditemukan. Sesuaikan WORKSHOP_IFACE dengan NIC Host-only."
    exit 1
  fi
  if ! systemctl is-active --quiet NetworkManager; then
    echo "NetworkManager belum aktif. Periksa konfigurasi jaringan image terlebih dahulu."
    exit 1
  fi
  if [ "$(nmcli -g GENERAL.STATE device show "$WORKSHOP_IFACE" | cut -d ' ' -f 1)" = "10" ]; then
    echo "Interface unmanaged. Periksa renderer/profil jaringan bersama asisten lab."
    exit 1
  fi
  if ip -4 route show default dev "$WORKSHOP_IFACE" | grep -q .; then
    echo "Interface ini sedang menjadi jalur internet IPv4; konfigurasi dibatalkan."
    exit 1
  fi
  if ip -6 route show default dev "$WORKSHOP_IFACE" | grep -q .; then
    echo "Interface ini sedang menjadi jalur internet IPv6; konfigurasi dibatalkan."
    exit 1
  fi

  if ! nmcli -g connection.id connection show "$WORKSHOP_PROFILE" >/dev/null 2>&1; then
    sudo nmcli connection add type ethernet ifname "$WORKSHOP_IFACE" con-name "$WORKSHOP_PROFILE" connection.autoconnect no
  elif [ "$(nmcli -g connection.interface-name connection show "$WORKSHOP_PROFILE")" != "$WORKSHOP_IFACE" ]; then
    echo "Profil bernama sama terikat interface lain atau belum terikat. Periksa profil sebelum melanjutkan."
    exit 1
  fi
  sudo nmcli connection modify "$WORKSHOP_PROFILE" \
    connection.interface-name "$WORKSHOP_IFACE" \
    connection.autoconnect yes connection.autoconnect-priority 100 \
    ipv4.method manual ipv4.addresses "192.168.56.10/24" \
    ipv4.gateway "" ipv4.never-default yes \
    ipv4.dns "" ipv4.dns-search "" ipv4.ignore-auto-dns yes \
    ipv6.never-default yes
  sudo nmcli connection up "$WORKSHOP_PROFILE"
  ip -br -4 addr show dev "$WORKSHOP_IFACE"
  ip route
)
```

Profil Host-only tidak diberi gateway internet. DNS lab diatur peserta setelah BIND9 berjalan. Sambungan NAT tetap memakai DHCP. Perintah profil mengikuti kemampuan nmcli; kondisi aktual harus diperiksa setelah diterapkan. [4]

Alamat `.10` dapat dipakai pada PC berbeda yang Host-only-nya terpisah. Jika beberapa VM berjalan bersamaan pada jaringan Host-only yang sama, tetapkan IP berbeda dan sesuaikan contoh DNS untuk masing-masing VM.

Panduan peserta menyebut `enp0s8`; jika NIC memakai nama lain, sesuaikan panduan tersebut sebelum dibagikan.

## 5. Aktifkan SSH

```bash
sudo systemctl enable --now ssh
systemctl is-active ssh
```

Di PowerShell Windows, gunakan akun peserta yang sudah dibuat:

```powershell
ssh ubuntu@192.168.56.10
```

Cocokkan fingerprint host pada koneksi pertama dengan hasil dari konsol Ubuntu:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Periksa firewall:

```bash
sudo ufw status
```

Hanya jika UFW sudah aktif dan aturan di bawah sesuai kebijakan lab, izinkan layanan dari jaringan Host-only:

```bash
sudo ufw allow from 192.168.56.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.56.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.56.0/24 to any port 443 proto tcp
sudo ufw allow from 192.168.56.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.56.0/24 to any port 53 proto tcp
```

Aturan ini tidak memasang atau mengonfigurasi Nginx/BIND9. Pertahankan kebijakan firewall lab yang berlaku.

## 6. Folder materi dan tampilan presentasi

Jalankan sebagai akun peserta dari sesi Desktop:

```bash
mkdir -p ~/workshop/docs ~/workshop/setup ~/workshop/reference
```

Salin panduan peserta ke `~/workshop/docs/` dan kode blog referensi ke `~/workshop/reference/`. Buat bookmark Firefox ke repo panduan milik Sion. Folder `~/linux-practice/` serta `~/additional-webserver-lab/blog-project/` dibuat peserta ketika sampai pada aktivitas masing-masing.

Opsional, untuk sesi presentasi GNOME agar layar tetap menyala dan teks lebih mudah dibaca:

```bash
gsettings set org.gnome.desktop.session idle-delay 0
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.desktop.interface text-scaling-factor 1.15
gsettings set org.gnome.desktop.interface monospace-font-name 'Monospace 14'
```

Pengaturan gsettings berlaku pada akun yang menjalankannya. Gunakan Terminal di sesi GUI akun tersebut. Ini tidak menonaktifkan kemampuan mengunci layar secara manual.

Untuk kembali ke nilai bawaan distro setelah sesi, bila diinginkan:

```bash
gsettings reset org.gnome.desktop.session idle-delay
gsettings reset org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type
gsettings reset org.gnome.desktop.interface text-scaling-factor
gsettings reset org.gnome.desktop.interface monospace-font-name
```

## 7. Cadangkan unduhan paket latihan

Setelah sistem dan indeks paket siap, jalankan pada VM yang Nginx/BIND9-nya belum terpasang:

```bash
sudo apt-get -y --download-only install nginx bind9 bind9utils
```

Opsi download-only mengambil paket tanpa memasangnya. Pertahankan cache di `/var/cache/apt/archives/` jika akan dijadikan cadangan. Coba instalasi offline pada clone dengan versi dan indeks yang sama sebelum menyatakan paket lengkap. Pembaruan sistem/indeks berikutnya bisa mengubah dependensi dan versi. [5]

GitHub dan clone repo eksternal pada materi tambahan tetap membutuhkan internet. Salinan panduan lokal membantu jika akses GitHub terganggu.

## 8. Uji kesiapan

```bash
for workshop_tool in nano curl wget git openssl dig nslookup python3 man unzip ssh gnome-terminal; do
  command -v "$workshop_tool" || echo "BELUM TERSEDIA: $workshop_tool"
done
```

```bash
curl -I --connect-timeout 10 --max-time 20 https://ubuntu.com
curl -I --connect-timeout 10 --max-time 20 https://github.com
systemctl is-active ssh
nmcli device status
ip -br -4 addr
ip route
df -h /
```

Uji juga Firefox membuka panduan GitHub dan file panduan lokal. Jika Guest Additions baru dipasang, simpan pekerjaan lalu reboot normal:

```bash
sudo reboot
```

Setelah login, uji ulang GUI, clipboard, NAT, Host-only, dan SSH.

## 9. Simpan kondisi awal dan siapkan VM demo

Ambil snapshot kondisi kelas dengan nama `00-Tools-Ready`. Gunakan clone terpisah untuk menyelesaikan latihan Nginx, DNS, HTTPS, blog pribadi, dan reverse proxy sebagai contoh presentasi. VM peserta tetap pada kondisi awal siap latihan.

Target latihan utama yang dipertahankan dari panduan:

| Item | Nilai |
|---|---|
| Domain | `netschool2026.com` |
| Alias website | `participant.netschool2026.com` |
| Web root latihan | `/var/www/participant.netschool2026.com/html` |
| Blog | HTML sederhana berbahasa Inggris yang sudah disetujui. |
| Git dan Vercel | Materi tambahan jika waktu tersedia. |

Untuk demo Vercel, pemateri bisa menambahkan GitHub CLI melalui `sudo apt install gh` jika tersedia pada rilisnya. Login GitHub/Vercel dilakukan saat demo; kredensial pribadi tidak disertakan dalam salinan peserta.

## Referensi

1. [Ubuntu: pengelolaan paket](https://ubuntu.com/server/docs/how-to/software/package-management/)
2. [Oracle: Guest Additions](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/guestadditions.html), [paket Ubuntu 22.04](https://packages.ubuntu.com/jammy/virtualbox-guest-x11), dan [paket Ubuntu 24.04](https://packages.ubuntu.com/noble/virtualbox-guest-x11)
3. [Oracle: jaringan VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
4. [NetworkManager: contoh nmcli](https://networkmanager.dev/docs/api/latest/nmcli-examples.html)
5. [APT: apt-get dan download-only](https://manpages.debian.org/bookworm/apt/apt-get.8.en.html)

Perintah perlu dijalankan dan diuji pada PC lab aktual. Pemeriksaan sintaks dokumen tidak membuktikan bahwa paket, jaringan, atau clipboard pada PC tersebut sudah berhasil dikonfigurasi.
