# Panduan Panitia — Persiapan Ubuntu Desktop

Chongqing Webserver Workshop 2026 · Adaptive Network Laboratory, Telkom University

Panduan ini dijalankan panitia sebelum peserta masuk kelas. Ubuntu Desktop sudah terpasang di VM VirtualBox pada PC lab Windows. Semua perintah Linux dijalankan melalui Terminal di jendela Desktop Ubuntu. Buka Terminal dengan **Ctrl+Alt+T**; salin/tempel dengan **Ctrl+Shift+C / Ctrl+Shift+V**.

Persiapan ini memasang **Nginx, BIND9, dan tools peserta**, mengaktifkan HTTP awal, serta mengonfigurasi NAT dan Host-only. Peserta melanjutkan latihan Linux, hosts, zone DNS, HTTPS, blog pribadi, dan reverse proxy. Jika peserta mengulang perintah `apt install` untuk paket yang sudah terpasang, APT akan menyatakan paket tersebut sudah tersedia atau menawarkan pembaruan.

Jalankan satu blok setiap kali. Jika ada error, selesaikan error tersebut sebelum melanjutkan. Gunakan VM khusus workshop agar konfigurasi latihan tidak bercampur dengan layanan lain.

## 1. Ketetapan lingkungan

| Komponen | Ketetapan |
|---|---|
| PC lab | Windows, RAM fisik 16 GB |
| VM | Ubuntu Desktop; catat versi aktual |
| Alokasi VM | RAM 4 GB, 2 vCPU |
| Disk | Periksa kapasitas aktual; sasaran ruang kosong minimal 10 GB sebelum latihan |
| Akun peserta | `ubuntu` |
| Adapter 1 | **NAT**, IPv4 DHCP |
| IP NAT | Biasanya `10.0.2.15/24`; mengikuti DHCP VirtualBox |
| Gateway NAT | Biasanya `10.0.2.2`; mengikuti DHCP VirtualBox |
| Adapter 2 | **Host-only Adapter**, IPv4 statis |
| IP Windows Host-only | **`192.168.56.1`**, subnet mask **`255.255.255.0`** |
| IP Ubuntu Host-only | **`192.168.56.10/24`** |
| Gateway Host-only | **Kosong** |
| DNS internet Ubuntu | Diperoleh dari koneksi NAT |
| Domain latihan | `netschool2026.com` |
| Alias website | `participant.netschool2026.com` |
| Reverse zone latihan | `56.168.192.in-addr.arpa` |
| Web root latihan | `/var/www/participant.netschool2026.com/html` |
| Backend opsional | Python pada `127.0.0.1:8080` |
| Preview materi Git opsional | Python pada `127.0.0.1:8081` |

Satu PC menggunakan satu VM workshop. PC yang berbeda mempunyai jaringan Host-only terpisah sehingga dapat menggunakan IP Ubuntu yang sama. Jika beberapa VM aktif pada satu jaringan Host-only yang sama, hanya satu boleh memakai `.10`; VM lain memerlukan IP dan contoh DNS yang disesuaikan.

Host-only tetap disiapkan meskipun seluruh latihan utama dikerjakan dari Desktop Ubuntu. Jaringan ini menyediakan alamat tetap untuk latihan DNS, web, dan pengujian dari Windows.

## 2. Konfigurasi jaringan di VirtualBox pada Windows

### 2.1 Matikan VM dengan normal

Jika VM masih berjalan, simpan pekerjaan lalu jalankan dari Terminal Ubuntu:

```bash
sudo poweroff
```

Tunggu status VM menjadi **Powered Off** di VirtualBox Manager.

### 2.2 Buat atau pilih jaringan Host-only

Pada **VirtualBox Manager di Windows**:

1. Buka **File → Tools → Network Manager**. Pada versi lain, buka **Tools → Network** atau **Host Network Manager**.
2. Pilih tab **Host-only Networks**, kemudian **Create** jika belum ada jaringan khusus workshop.
3. Pilih adapter Host-only tersebut, buka **Properties**, lalu pilih konfigurasi adapter manual.
4. Isi **IPv4 Address: `192.168.56.1`**.
5. Isi **IPv4 Network Mask: `255.255.255.0`**.
6. Pada tab **DHCP Server**, nonaktifkan **Enable Server** untuk jaringan khusus workshop ini karena IP Ubuntu ditetapkan secara statis.
7. Klik **Apply** dan catat nama adapter, misalnya **VirtualBox Host-Only Ethernet Adapter**.

Pilih jaringan khusus workshop yang tidak dipakai VM lain yang bergantung pada DHCP. Jika subnet `192.168.56.0/24` bertabrakan dengan jaringan/VPN PC, selesaikan konflik tersebut agar ketetapan alamat workshop tetap dapat digunakan.

### 2.3 Atur Adapter 1 menjadi NAT

Pilih VM workshop → **Settings → Network → Adapter 1**:

- Centang **Enable Network Adapter**.
- **Attached to: NAT**.
- Buka **Advanced** dan centang **Cable Connected**.
- Catat **MAC Address** adapter ini untuk dicocokkan di Ubuntu.

Pilih **NAT**, sesuai rancangan workshop. IP, gateway, dan DNS adapter ini diperoleh lewat DHCP VirtualBox.

### 2.4 Atur Adapter 2 menjadi Host-only

Masih di **Settings → Network**, buka **Adapter 2**:

- Centang **Enable Network Adapter**.
- **Attached to: Host-only Adapter**.
- Pada **Name**, pilih adapter yang dikonfigurasi pada langkah 2.2.
- Buka **Advanced** dan centang **Cable Connected**.
- Catat **MAC Address** adapter kedua.

Klik **OK**, lalu nyalakan VM. [1]

## 3. Periksa Ubuntu dan akun peserta

Jalankan di Terminal Ubuntu:

```bash
cat /etc/os-release
whoami
findmnt -n -o SOURCE,FSTYPE /
free -h
df -h /
timedatectl status
ip -br link
ip -br -4 addr
nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
```

Jika root berupa `overlay`, periksa apakah Ubuntu masih berjalan dari sesi Live ISO. Persiapan permanen dilakukan setelah instalasi selesai dan VM boot dari disk.

Panduan peserta menyebut Ubuntu Desktop 24.04 LTS. Jika image memakai versi lain, catat versi itu dan sesuaikan label versi pada materi; selalu gunakan repositori yang sesuai dengan versi Ubuntu aktual.

Cek akun workshop:

```bash
getent passwd ubuntu
```

Jika akun `ubuntu` belum ada, jalankan dari akun administrator yang tersedia:

```bash
sudo adduser ubuntu
sudo usermod -aG sudo ubuntu
```

Tentukan password lab saat diminta, lalu keluar dari sesi Desktop dan login sebagai `ubuntu`. Gunakan akun tersebut untuk semua langkah berikutnya. Bagikan password melalui panitia; jangan menuliskannya di repo publik.

### 3.1 Aktifkan sudo tanpa password untuk akun workshop

Pengaturan ini khusus akun `ubuntu` pada VM workshop. Akun tersebut dapat menjalankan semua perintah administrator tanpa konfirmasi password. Tetap tulis awalan `sudo` pada perintah yang memerlukannya.

Buka file aturan melalui `visudo`, yang memeriksa sintaks saat file disimpan. Saat menjalankan perintah awal ini, masukkan password akun jika diminta:

```bash
sudo visudo -f /etc/sudoers.d/99-an-workshop-ubuntu
```

Isi file dengan satu baris berikut:

```sudoers
ubuntu ALL=(ALL:ALL) NOPASSWD: ALL
```

Jika editor yang terbuka adalah Nano, simpan dengan **Ctrl+O → Enter**, lalu keluar dengan **Ctrl+X**. Jika `visudo` melaporkan kesalahan sintaks, perbaiki sebelum menyimpan. Setelah selesai:

```bash
sudo chown root:root /etc/sudoers.d/99-an-workshop-ubuntu
sudo chmod 0440 /etc/sudoers.d/99-an-workshop-ubuntu
sudo visudo -c
```

Setelah validasi berhasil, hapus cache autentikasi dan uji tanpa prompt password:

```bash
sudo -k
sudo -n whoami
```

Hasil harus **`root`** tanpa permintaan password. Jika muncul `a password is required`, periksa ejaan akun dan aturan melalui `sudo visudo -f /etc/sudoers.d/99-an-workshop-ubuntu`; aturan lain pada image juga dapat memengaruhi hasil. [7][8]

Untuk mencabut aturan yang ditambahkan panduan ini setelah workshop, gunakan:

```bash
sudo rm -f /etc/sudoers.d/99-an-workshop-ubuntu
sudo -k
```

## 4. Konfigurasi IP manual melalui Nano dan Netplan

File utama konfigurasi workshop adalah **`/etc/netplan/99-an-workshop.yaml`**. File disimpan di disk dan dibaca kembali saat boot. Gunakan **`renderer: NetworkManager`** agar Ubuntu Desktop dan latihan DNS berbasis `nmcli` tetap dapat digunakan. [10]

### 4.1 Pastikan nama interface dan periksa file lama

```bash
ip -br link
ip -br -4 addr
nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
sudo ls -l /etc/netplan/
command -v netplan
```

Cocokkan MAC address dengan catatan Adapter 1 dan Adapter 2 di VirtualBox:

| Adapter | Interface contoh | Pengaturan |
|---|---|---|
| Adapter 1 NAT | `enp0s3` | DHCP |
| Adapter 2 Host-only | **`enp0s8`** | **`192.168.56.10/24`** statis |

Nama Host-only yang dipakai panduan adalah **`enp0s8`** (angka nol setelah huruf `s`). Jika hasil pemeriksaan berbeda, sesuaikan nama interface pada YAML, perintah, dan panduan peserta. Jangan memakai nama interface yang belum dicocokkan dengan MAC address.

Jika `netplan` belum tersedia dan NAT sudah dapat mengakses internet, pasang melalui `sudo apt install netplan.io` sebelum melanjutkan. Jika interface berstatus unmanaged, periksa renderer dan konfigurasi image bersama asisten lab.

### 4.2 Backup konfigurasi sebelum mengubah jaringan

```bash
WORKSHOP_BACKUP_DIR="/var/backups/an-workshop/network-$(date +%Y%m%d-%H%M%S)"
sudo install -d -m 700 "$WORKSHOP_BACKUP_DIR"
sudo cp -a /etc/netplan "$WORKSHOP_BACKUP_DIR/netplan"
sudo cp -a /etc/NetworkManager/system-connections "$WORKSHOP_BACKUP_DIR/NetworkManager-connections"
if [ -d /etc/cloud/cloud.cfg.d ]; then
  sudo cp -a /etc/cloud/cloud.cfg.d "$WORKSHOP_BACKUP_DIR/cloud-cfg.d"
fi
printf 'Backup jaringan tersimpan: %s\n' "$WORKSHOP_BACKUP_DIR"
```

Catat lokasi backup yang ditampilkan. Backup disimpan di luar `/etc/netplan/` agar tidak ikut dibaca sebagai konfigurasi aktif.

### 4.3 Edit file menggunakan Nano

```bash
sudo nano /etc/netplan/99-an-workshop.yaml
```

Isi dengan YAML berikut. Gunakan **spasi, bukan Tab**, dan pertahankan indentasinya:

```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    enp0s3:
      dhcp4: true
      dhcp6: false
      accept-ra: false
      dhcp4-overrides:
        route-metric: 100
    enp0s8:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      addresses:
        - 192.168.56.10/24
```

Simpan dengan **Ctrl+O → Enter**, lalu keluar dengan **Ctrl+X**.

Hasil konfigurasi:

- **`enp0s3` NAT** mendapat IP, gateway internet, dan DNS dari DHCP VirtualBox.
- **`enp0s8` Host-only** memakai IP statis **`192.168.56.10/24`**.
- Gateway Host-only kosong; tidak ada baris `gateway4` atau default route pada `enp0s8`.
- DNS Host-only belum ditetapkan pada kondisi awal. Peserta membuat zone DNS terlebih dahulu; DNS internet tetap berasal dari NAT.
- Nilai YAML disimpan permanen, termasuk saat VM direboot. IP NAT dapat berubah mengikuti DHCP; IP Host-only tetap mengikuti `192.168.56.10/24` pada file. [10]

### 4.4 Hindari konfigurasi lama yang bertabrakan

Bagian ini khusus **VM workshop VirtualBox dengan dua adapter yang disebut di atas**. Setelah file baru selesai disimpan dan backup tersedia, jalankan blok berikut. Blok menonaktifkan autoconnect profil Ethernet lama yang dapat memakai kedua NIC, lalu memindahkan YAML lama ke direktori backup agar file utama workshop menjadi sumber konfigurasi. Profil Wi-Fi/VPN tidak diubah.

Ini juga menangani profil `AN-Workshop-NAT` dan `AN-Workshop-HostOnly` apabila pernah dibuat dari versi panduan sebelumnya. File Netplan yang berbeda dapat digabungkan, sehingga meninggalkan konfigurasi lama dengan definisi lain untuk NIC yang sama berpotensi membuat profil ganda. [11]

```bash
(
  set -eu
  WORKSHOP_NAT_IF="enp0s3"
  WORKSHOP_HOST_IF="enp0s8"

  if [ "$(systemd-detect-virt || true)" != "oracle" ]; then
    echo "STOP: bagian ini khusus VM VirtualBox untuk workshop."
    exit 1
  fi
  ip link show dev "$WORKSHOP_NAT_IF" >/dev/null
  ip link show dev "$WORKSHOP_HOST_IF" >/dev/null
  sudo test -s /etc/netplan/99-an-workshop.yaml
  systemctl is-active --quiet NetworkManager

  for workshop_uuid in $(nmcli -g UUID connection show); do
    workshop_type="$(nmcli -g connection.type connection show "$workshop_uuid")"
    [ "$workshop_type" = "802-3-ethernet" ] || continue
    workshop_name="$(nmcli -g connection.id connection show "$workshop_uuid")"
    if [ "$workshop_name" = "netplan-$WORKSHOP_NAT_IF" ] || [ "$workshop_name" = "netplan-$WORKSHOP_HOST_IF" ]; then
      continue
    fi
    workshop_bound="$(nmcli -g connection.interface-name connection show "$workshop_uuid")"
    if [ -z "$workshop_bound" ] || [ "$workshop_bound" = "$WORKSHOP_NAT_IF" ] || [ "$workshop_bound" = "$WORKSHOP_HOST_IF" ]; then
      sudo nmcli connection modify "$workshop_uuid" connection.autoconnect no
    fi
  done

  sudo install -d -m 700 /var/backups/an-workshop
  workshop_displaced="$(sudo mktemp -d /var/backups/an-workshop/netplan-dipindah.XXXXXX)"
  sudo find /etc/netplan -maxdepth 1 -type f -name '*.yaml' \
    ! -name '99-an-workshop.yaml' \
    -exec mv -t "$workshop_displaced" -- {} +
  printf 'YAML lama dipindahkan ke: %s\n' "$workshop_displaced"
)
```

Lakukan bagian ini sebelum peserta memulai latihan. Pada Ubuntu yang mengintegrasikan NetworkManager dengan Netplan, perubahan profil dapat menghasilkan YAML `90-NM-...`; pemisahan konfigurasi lama di atas mencegah profil lama itu bersaing dengan konfigurasi awal workshop. [12]

Jika image memakai cloud-init, cegah cloud-init membuat ulang konfigurasi jaringan pada boot berikutnya. Jalankan blok bersyarat berikut:

```bash
if [ -d /etc/cloud/cloud.cfg.d ]; then
  sudo tee /etc/cloud/cloud.cfg.d/99-an-workshop-network.cfg >/dev/null <<'CLOUD_NETWORK'
network:
  config: disabled
CLOUD_NETWORK
fi
```

Pengaturan tersebut hanya menonaktifkan pengelolaan jaringan oleh cloud-init, sehingga jaringan VM ini dikelola melalui file Netplan workshop. [13]

### 4.5 Validasi dan terapkan tanpa reboot

Atur pemilik/izin file, kemudian validasi:

```bash
sudo chown root:root /etc/netplan/99-an-workshop.yaml
sudo chmod 600 /etc/netplan/99-an-workshop.yaml
sudo netplan generate
```

Jika muncul error YAML, buka ulang `sudo nano /etc/netplan/99-an-workshop.yaml` dan perbaiki indentasi atau nama properti. Lanjutkan setelah validasi berhasil.

Uji konfigurasi dari Terminal di jendela VM:

```bash
sudo netplan try --timeout 120
```

Ikuti prompt dan tekan **Enter** untuk menerima konfigurasi setelah koneksi sesuai. Jika uji dibatalkan atau timeout, periksa kembali kondisi runtime dan file di disk sebelum menerapkan ulang; jangan menganggap seluruh kondisi pasti sudah kembali otomatis. [14]

Setelah konfigurasi diterima, periksa:

```bash
ip -br -4 addr
ip route
nmcli -f DEVICE,TYPE,STATE,CONNECTION device status
```

Hasil yang diharapkan adalah `enp0s8` mempunyai **`192.168.56.10/24`**, default route melalui `enp0s3`, dan kedua NIC dikelola NetworkManager. Profil hasil Netplan umumnya bernama `netplan-enp0s3` dan `netplan-enp0s8`.

### 4.6 Command refresh jaringan setelah edit berikutnya

Setiap kali mengedit dan menyimpan YAML, gunakan:

```bash
sudo netplan generate
```

Jika tidak ada error, terapkan tanpa reboot:

```bash
sudo netplan apply
sudo resolvectl flush-caches
ip -br -4 addr show dev enp0s8
ip route
```

**`sudo netplan apply` adalah perintah utama untuk menerapkan konfigurasi jaringan tanpa reboot.** Koneksi dapat terputus sebentar saat konfigurasi diterapkan. Simpan perubahan di YAML terlebih dahulu; `ip addr add` hanya mengubah kondisi runtime dan bukan metode untuk menyimpan IP permanen. [10]

### 4.7 Uji NAT, DNS internet, dan resolver Desktop

```bash
ip -br -4 addr
ip route
getent ahostsv4 github.com
systemctl is-active systemd-resolved
readlink -f /etc/resolv.conf
curl -I --connect-timeout 10 --max-time 20 https://ubuntu.com
curl -I --connect-timeout 10 --max-time 20 https://github.com
```

Hasil yang diharapkan:

- NAT mendapat IP DHCP, biasanya `10.0.2.15/24`.
- Host-only mempunyai **`192.168.56.10/24`**.
- Default route melalui NAT, biasanya `default via 10.0.2.2 dev enp0s3`.
- `github.com` dapat diterjemahkan dan kedua URL memberikan respons HTTP.
- Pada Desktop Ubuntu standar, `systemd-resolved` aktif dan `/etc/resolv.conf` mengarah ke `/run/systemd/resolve/stub-resolv.conf`.

Jika resolver sistem berbeda karena image sudah dimodifikasi, sesuaikan integrasi NetworkManager/systemd-resolved bersama asisten lab sebelum mengandalkan langkah DNS peserta. Hindari mengganti `/etc/resolv.conf` secara langsung tanpa memeriksa konfigurasi image.

### 4.8 Setelah latihan DNS: simpan DNS lab di Netplan bila diperlukan

Bagian ini dikerjakan **setelah peserta membuat zone dan BIND9 berhasil menjawab query domain lab**, bukan pada kondisi awal panitia. Panduan peserta menggunakan nama profil aktif dari `nmcli` untuk pengujian DNS. Untuk memastikan konfigurasi akhir DNS juga mengikuti file utama setelah boot atau `netplan apply`, simpan nilai DNS lab pada YAML:

```bash
sudo nano /etc/netplan/99-an-workshop.yaml
```

Pertahankan bagian NAT dan pengaturan IP sebelumnya. Ubah bagian `enp0s8` menjadi:

```yaml
    enp0s8:
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      addresses:
        - 192.168.56.10/24
      nameservers:
        addresses:
          - 192.168.56.10
        search:
          - "~netschool2026.com"
```

Domain routing `~netschool2026.com` mengarahkan query domain lab ke BIND9; nama internet tetap ditangani koneksi NAT. Simpan, validasi, dan terapkan memakai langkah 4.6, lalu periksa:

```bash
resolvectl status enp0s8
resolvectl query participant.netschool2026.com
```

Jadikan YAML ini sumber utama konfigurasi akhir. Jika image menampilkan profil ganda setelah perubahan GUI atau `nmcli`, periksa nama profil aktif dan file `90-NM-...` sebelum melakukan uji reboot; jangan meninggalkan dua profil yang bersaing untuk NIC yang sama.

## 5. Pasang Nginx dan semua tools peserta

### 5.1 Perbarui indeks paket

```bash
sudo apt update
```

Lanjutkan setelah berhasil. Jika muncul error repositori, periksa NAT, resolver, waktu sistem, dan mirror yang sesuai codename Ubuntu aktual. Tunggu proses APT lain selesai sebelum menjalankan instalasi berikutnya.

### 5.2 Instal paket workshop

```bash
sudo apt install -y \
  nginx bind9 bind9utils dnsutils \
  nano curl wget git openssl python3 \
  man-db less unzip ca-certificates bash-completion \
  gnome-terminal network-manager netplan.io iproute2 iputils-ping ufw
```

| Paket/tools | Kegunaan saat hands-on |
|---|---|
| `nginx` | HTTP, HTTPS, dan reverse proxy |
| `bind9` | Server DNS lokal; proses `named` |
| `bind9utils` | Validasi DNS dengan `named-checkconf` dan `named-checkzone` |
| `dnsutils` | `dig` dan `nslookup` |
| `openssl` | Membuat dan memeriksa sertifikat latihan |
| `nano`, `gnome-terminal` | Mengedit konfigurasi dan menjalankan perintah |
| `curl`, `wget` | Menguji dan mengunduh halaman |
| `git` | Materi clone repository tambahan |
| `python3` | Backend reverse proxy dan preview website statis |
| `network-manager`, `netplan.io`, `iproute2`, `iputils-ping` | Konfigurasi Desktop/Netplan, `nmcli`, `ip`, `ss`, dan `ping` |
| `man-db`, `less`, `bash-completion` | Manual dan kenyamanan Terminal |
| `unzip`, `ca-certificates`, `ufw` | Arsip, kepercayaan CA sistem, dan pemeriksaan firewall |

Instalasi Nginx dan BIND9 mengikuti paket Ubuntu. [3][4]

### 5.3 Pastikan Firefox tersedia

```bash
command -v firefox
```

Jika belum tersedia:

```bash
sudo apt install -y firefox
```

Buka Firefox dan uji akses GitHub. Browser dipakai langsung di Ubuntu Desktop.

Untuk memastikan latihan DNS lokal memakai resolver Ubuntu, buka **Firefox → Settings → Privacy & Security → DNS over HTTPS**, lalu pilih **Off** untuk profil browser workshop. Pada versi yang menyediakan submenu, buka **Advanced settings** terlebih dahulu. Dengan pengaturan ini Firefox memakai resolver sistem, sehingga pengaturan domain lab melalui NetworkManager dapat diuji dari browser. [6]

## 6. Aktifkan layanan dan periksa konfigurasi dasar

### 6.1 Nginx

```bash
sudo nginx -t
```

Setelah tes berhasil:

```bash
sudo systemctl enable --now nginx
systemctl is-active nginx
curl -I --connect-timeout 5 --max-time 10 http://127.0.0.1/
curl -I --connect-timeout 5 --max-time 10 http://192.168.56.10/
```

Buka **`http://127.0.0.1/`** di Firefox Ubuntu. Pada instalasi baru, halaman awal Nginx seharusnya muncul dan HTTP mengembalikan `200 OK`. Jika yang tampil situs lama atau HTTP langsung dialihkan ke HTTPS, image tersebut sudah mempunyai konfigurasi lain; periksa sebelum menjadikannya kondisi awal kelas.

```bash
sudo ss -lntup
sudo ls -l /etc/nginx/sites-enabled /etc/nginx/conf.d
```

Jika port 80 dipakai layanan lain, identifikasi pemilik port melalui `ss`. Selesaikan konflik sebelum melanjutkan; jangan mematikan layanan lain tanpa mengetahui kegunaannya.

### 6.2 BIND9: siapkan listener untuk jaringan lab

Backup pertama disimpan di luar direktori konfigurasi aktif. Blok berikut mengganti `named.conf.options` untuk VM workshop; deklarasi zone pada `named.conf.local` tetap diperiksa terpisah.

```bash
(
  set -e
  sudo install -d -m 700 /var/backups/an-workshop
  if ! sudo test -d /var/backups/an-workshop/bind-before; then
    sudo cp -a /etc/bind /var/backups/an-workshop/bind-before
  fi
  sudo tee /etc/bind/named.conf.options >/dev/null <<'BIND_OPTIONS'
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.56.10; };
    listen-on-v6 { none; };
    allow-query { localhost; 192.168.56.0/24; };
    allow-transfer { none; };
    recursion no;
    dnssec-validation auto;
};
BIND_OPTIONS
  sudo named-checkconf
  sudo systemctl enable --now named
  sudo systemctl restart named
  systemctl is-active named
)
```

Pada Ubuntu 22.04/24.04, `named` adalah unit layanan BIND9; panduan peserta juga menggunakan nama ini untuk `enable`. `bind9` lazim tersedia sebagai alias untuk operasi seperti restart.

Periksa konfigurasi awal:

```bash
sudo cat /etc/bind/named.conf.local
sudo ss -lntup | grep -E ':(53|80)[[:space:]]'
dig @127.0.0.1 localhost A +short
dig @192.168.56.10 localhost A +short
```

Pada instalasi standar dengan zone bawaan `localhost`, hasil kedua query adalah `127.0.0.1`. Ini menguji listener DNS tanpa menyelesaikan zone latihan peserta. Jika image sudah memiliki zone workshop atau konfigurasi lama, periksa dan gunakan kondisi awal yang sesuai sebelum membuat snapshot.

Pada tahap persiapan ini, domain `netschool2026.com` belum wajib menghasilkan jawaban lab. Peserta membuat forward/reverse zone pada Chapter 5B, mengatur DNS Host-only hanya untuk `~netschool2026.com`, lalu menguji `dig` dan `resolvectl`. NAT tetap menangani DNS internet.

## 7. Firewall untuk jaringan lab

```bash
sudo ufw status
```

Jika status **inactive**, lanjutkan tanpa mengaktifkan UFW hanya untuk latihan ini. Jika status **active**, jalankan blok berikut. Sesuaikan `WORKSHOP_HOST_IF` apabila nama interface Host-only berbeda.

```bash
(
  set -e
  WORKSHOP_HOST_IF="enp0s8"
  ip link show dev "$WORKSHOP_HOST_IF" >/dev/null
  if sudo env LC_ALL=C ufw status | grep -q '^Status: active'; then
    sudo ufw allow in on "$WORKSHOP_HOST_IF" from 192.168.56.0/24 to any port 80 proto tcp
    sudo ufw allow in on "$WORKSHOP_HOST_IF" from 192.168.56.0/24 to any port 443 proto tcp
    sudo ufw allow in on "$WORKSHOP_HOST_IF" from 192.168.56.0/24 to any port 53 proto udp
    sudo ufw allow in on "$WORKSHOP_HOST_IF" from 192.168.56.0/24 to any port 53 proto tcp
  fi
  sudo ufw status
)
```

Port 443 dipersiapkan untuk latihan HTTPS. Backend Python tetap bind ke loopback `127.0.0.1`, sehingga port 8080/8081 tidak perlu dibuka ke jaringan lab.

## 8. Uji Host-only dari Windows

Buka **PowerShell Windows** pada PC yang menjalankan VM:

```powershell
Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -eq '192.168.56.1' }
Test-NetConnection -ComputerName 192.168.56.10 -Port 80
curl.exe -I --connect-timeout 5 --max-time 10 http://192.168.56.10/
```

Hasil yang diharapkan:

- Windows mempunyai alamat Host-only `192.168.56.1` dengan prefix `/24`.
- `TcpTestSucceeded` bernilai **True**.
- HTTP memberi respons dari Nginx Ubuntu.

Buka **`http://192.168.56.10/`** di browser Windows sebagai uji tambahan. Jika gagal, cek pemilihan adapter Host-only VM, Cable Connected, IP statis, dan firewall. Ping yang gagal saja bukan bukti layanan web gagal; gunakan pengujian TCP di atas.

Akses utama peserta tetap memakai Firefox di Ubuntu. Latihan domain Windows bersifat opsional di panduan peserta dan berbeda dari pengujian DNS BIND9.

## 9. Clipboard dan kenyamanan Desktop

### 9.1 Clipboard VirtualBox

Uji clipboard yang sudah tersedia. Jika Guest Additions belum ada, periksa:

```bash
systemd-detect-virt
command -v VBoxClient
```

Pada VirtualBox dengan Ubuntu 22.04/24.04, paket guest dapat dipasang jika tersedia pada repositori rilis tersebut:

```bash
sudo apt install -y virtualbox-guest-utils virtualbox-guest-x11
```

Paket guest berada pada komponen multiverse. Jika paket tidak ditemukan, periksa pengaktifan komponen repositori tersebut bersama asisten lab. Jika image sudah memakai Guest Additions dari ISO Oracle, pertahankan metode pengelolaan yang konsisten; hindari mencampur dua instalasi. [5]

Setelah reboot pada akhir persiapan:

1. Buka **Devices → Shared Clipboard → Bidirectional** pada jendela VM.
2. Salin teks dari Windows dengan **Ctrl+C**, lalu tempel ke Terminal Ubuntu dengan **Ctrl+Shift+V**.
3. Pilih teks di Terminal Ubuntu, salin dengan **Ctrl+Shift+C**, lalu tempel ke Notepad Windows dengan **Ctrl+V**.
4. Jika menu aktif tetapi clipboard belum berfungsi, periksa Guest Additions dan jenis sesi Desktop. Jika diperlukan dan tersedia, uji sesi **Ubuntu on Xorg** dari layar login.

### 9.2 Tampilan presentasi GNOME

Jalankan sebagai akun `ubuntu` di Terminal sesi Desktop:

```bash
gsettings set org.gnome.desktop.session idle-delay 0
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.desktop.interface text-scaling-factor 1.15
gsettings set org.gnome.desktop.interface monospace-font-name 'Monospace 14'
```

Pengaturan ini memperbesar teks dan menjaga layar tetap menyala selama sesi. Sesuaikan tampilan dengan proyektor/monitor lab. Pengaturan akun lain tidak ikut berubah.

## 10. Siapkan materi lokal dan blog referensi

```bash
mkdir -p ~/workshop/docs ~/workshop/setup ~/workshop/reference
```

Salin file berikut melalui Files di Ubuntu, shared folder yang sudah disiapkan panitia, atau unduh dari repo panduan:

- `Participant_Webserver_Hands_On_Ubuntu_Desktop_EN.txt` dan salinan Markdown-nya ke `~/workshop/docs/`.
- File panduan tambahan Git/Vercel ke `~/workshop/docs/`, bila digunakan.
- Panduan panitia ini ke `~/workshop/setup/`.

Buka repo GitHub milik pemateri di Firefox dan buat bookmark. Gunakan URL repo panduan yang benar saat materi dipublikasikan.

Folder `~/linux-practice` dan `~/additional-webserver-lab/blog-project` dibuat peserta saat aktivitas masing-masing. Folder persiapan panitia di atas menggunakan nama berbeda.

### 10.1 Simpan blog yang sudah disetujui

Blok berikut menyimpan referensi **blog pribadi berbahasa Inggris**. File ini menjadi contoh lokal; peserta tetap mengisi nama, universitas, dan dua kalimat pengalamannya pada latihan `index.html`.

```bash
cat > ~/workshop/reference/index.html <<'BLOG_HTML'
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Personal Blog</title>
  <style>
    * { box-sizing: border-box; }
    body {
      max-width: 680px;
      margin: 0 auto;
      padding: 24px 16px;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: #334155;
      background: #f1f5f9;
    }
    header, footer { text-align: center; padding: 16px 0; }
    article, section {
      background: white;
      padding: 20px;
      margin: 16px 0;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
    }
    h1, h2 { color: #0f172a; }
    h2 { font-size: 20px; margin-top: 0; }
    footer { color: #64748b; font-size: 14px; }
  </style>
</head>
<body>
  <header>
    <h1>[Your Name]'s Blog</h1>
    <p>My learning journey in Indonesia.</p>
  </header>
  <main>
    <article>
      <h2>My Experience in Indonesia</h2>
      <p>[Write one sentence about something you tried in Indonesia.]</p>
      <p>[Write one sentence about what you learned from it.]</p>
    </article>
    <section>
      <h2>About Me</h2>
      <p>I am [Your Name], a student at [Your University].</p>
    </section>
  </main>
  <footer>&copy; 2026 [Your Name]</footer>
</body>
</html>
BLOG_HTML
```

Buka file melalui **Files → Home → workshop → reference → index.html**. Kode lengkap yang sama digunakan dalam Chapter 7 panduan peserta. Blog ini memuat HTML dan CSS dalam satu file sehingga tidak membutuhkan unduhan gambar atau aset lain.

## 11. Uji semua tools dan kondisi awal

Jalankan:

```bash
(
  set -e
  workshop_missing=0
  for workshop_tool in nginx named named-checkconf named-checkzone \
    dig nslookup openssl nano curl wget git python3 man less unzip \
    nmcli netplan ip ss ping gnome-terminal firefox resolvectl; do
    if command -v "$workshop_tool" >/dev/null 2>&1; then
      echo "OK: $workshop_tool"
    elif [ -x "/usr/sbin/$workshop_tool" ]; then
      echo "OK: /usr/sbin/$workshop_tool"
    else
      echo "BELUM TERSEDIA: $workshop_tool"
      workshop_missing=1
    fi
  done
  if [ "$workshop_missing" -ne 0 ]; then
    echo "Lengkapi tools yang belum tersedia sebelum handover."
    exit 1
  fi
  sudo nginx -t
  sudo named-checkconf
  systemctl is-active nginx
  systemctl is-active named
  systemctl is-active NetworkManager
  systemctl is-active systemd-resolved
  curl -f -I --connect-timeout 5 --max-time 10 http://127.0.0.1/
  curl -f -I --connect-timeout 5 --max-time 10 http://192.168.56.10/
  curl -I --connect-timeout 10 --max-time 20 https://github.com
  ip -br -4 addr
  ip route
  df -h /
  echo "Pemeriksaan tools dan layanan selesai. Lengkapi uji Windows dan checklist manual."
)
```

Untuk memeriksa backend Python tanpa meninggalkan server aktif, buka Terminal kedua dan jalankan:

```bash
python3 -m http.server 8081 --bind 127.0.0.1 --directory "$HOME/workshop/reference"
```

Buka **`http://127.0.0.1:8081/`** di Firefox Ubuntu. Blog pribadi seharusnya muncul. Hentikan server dengan **Ctrl+C** setelah pengujian; ini bukan proses yang perlu tetap aktif pada kondisi awal kelas.

## 12. Reboot, snapshot, dan handover

Perubahan IP disimpan melalui Nano di `/etc/netplan/99-an-workshop.yaml` dan sudah dapat diterapkan tanpa reboot melalui langkah 4.6. Reboot pada tahap akhir ini dipakai untuk menguji bahwa profil dan layanan bertahan setelah VM dinyalakan kembali, serta memuat Guest Additions jika baru dipasang.

Simpan pekerjaan dan reboot:

```bash
sudo reboot
```

Setelah login, uji ulang IP, internet, HTTP Nginx, DNS listener, clipboard, serta akses Windows ke port 80. Pastikan `ip -br -4 addr show dev enp0s8` tetap menampilkan **`192.168.56.10/24`**, default route tetap melalui NAT, dan layanan aktif. Uji reboot ini menjadi bukti bahwa file Netplan benar-benar dipakai pada VM tersebut.

Setelah semua pemeriksaan lulus, matikan normal:

```bash
sudo poweroff
```

Di VirtualBox Manager:

1. Pilih VM workshop dan buka **Snapshots**.
2. Ambil snapshot bernama **`00-Desktop-Tools-Network-Ready`**.
3. Catat nama VM, versi Ubuntu, username, dan hasil uji jaringan pada lembar panitia.
4. Untuk demo hasil akhir, buat clone terpisah lalu selesaikan latihan DNS, HTTPS, blog, dan reverse proxy di clone tersebut.
5. Jika clone demo dan VM kelas dijalankan bersamaan pada satu Host-only, keduanya tidak boleh memakai `.10`. Jalankan bergantian atau gunakan Host-only terpisah/penyesuaian IP demo.

### Checklist sebelum peserta mulai

- [ ] Ubuntu Desktop berhasil login dan Terminal dapat dibuka.
- [ ] Akun peserta dan password lab tersedia bagi panitia.
- [ ] Aturan sudo tanpa password untuk akun `ubuntu` sudah divalidasi; `sudo -k` lalu `sudo -n whoami` menghasilkan `root` tanpa prompt password.
- [ ] Adapter 1 VirtualBox **NAT**, Cable Connected aktif.
- [ ] Adapter 2 VirtualBox **Host-only Adapter** dan memilih adapter Windows yang benar.
- [ ] Windows Host-only **`192.168.56.1/24`**.
- [ ] Ubuntu Host-only **`192.168.56.10/24`**, gateway kosong.
- [ ] IP `enp0s8` ditulis manual menggunakan Nano di `/etc/netplan/99-an-workshop.yaml` dan berhasil diterapkan dengan `netplan apply`.
- [ ] Setelah reboot, `enp0s8` tetap `192.168.56.10/24` dan internet tetap melalui NAT.
- [ ] NAT memakai DHCP dan menjadi jalur internet; DNS internet berfungsi.
- [ ] Interface Host-only dikelola NetworkManager; nama interface sesuai panduan peserta.
- [ ] Nginx dan BIND9 sudah terpasang dan aktif setelah reboot.
- [ ] HTTP awal Nginx terbuka dari Ubuntu dan Windows.
- [ ] `named-checkconf` berhasil dan listener BIND9 dapat menjawab query localhost dari alamat Host-only.
- [ ] Semua tools peserta tersedia; Firefox dan clipboard sudah diuji.
- [ ] Firefox workshop memakai DNS sistem dan waktu/tanggal Ubuntu sudah benar untuk pengujian HTTPS.
- [ ] Panduan lokal dan bookmark repo GitHub tersedia.
- [ ] Referensi `index.html` memakai blog pribadi Inggris yang disetujui.
- [ ] Ruang kosong disk memadai dan snapshot kondisi awal sudah disimpan.
- [ ] VM demo hasil akhir dipisahkan dari kondisi awal peserta.

## 13. Batas persiapan dan urutan peserta

Panitia menyerahkan VM yang jaringan dan tools-nya sudah siap, dengan HTTP awal Nginx dan listener BIND9 aktif. Peserta tetap menjalankan latihan sesuai panduan: command Linux, hosts, pembuatan zone DNS, pengaturan DNS client khusus domain lab, sertifikat self-signed, konfigurasi HTTPS, pengisian blog, dan backend reverse proxy opsional.

Pada Chapter 4 dan 5B, jelaskan bahwa paket sudah dipasang panitia untuk menghemat unduhan. Perintah instalasi masih boleh dijalankan untuk memperlihatkan penggunaan APT. HTTPS port 443, jawaban DNS `netschool2026.com`, dan `/backend/` baru menjadi kriteria selesai setelah latihan terkait dikerjakan.

Materi Git tambahan dapat memakai repo `https://github.com/codingstella/personal-blog-website` di workspace `~/additional-webserver-lab/blog-project` apabila waktu tersedia. Repo tersebut adalah latihan tambahan tersendiri. Demo GitHub/Vercel dilakukan pemateri menggunakan akunnya pada sesi demo; login pribadi tidak disimpan dalam kondisi awal peserta. Website statis tersebut dapat dipratinjau dengan Python, sehingga Node.js/npm tidak menjadi kebutuhan wajib materi yang disepakati.

## Referensi resmi

1. [Oracle VirtualBox: Virtual Networking](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html)
2. [NetworkManager: pengaturan profil nmcli](https://www.networkmanager.dev/docs/api/latest/nm-settings-nmcli.html)
3. [Ubuntu: instalasi Nginx](https://ubuntu.com/server/docs/how-to/web-services/install-nginx/)
4. [Ubuntu: instalasi dan konfigurasi DNS BIND9](https://ubuntu.com/server/docs/how-to/networking/install-dns/)
5. [Oracle VirtualBox: Guest Additions](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/guestadditions.html), [paket Ubuntu 22.04](https://packages.ubuntu.com/jammy/virtualbox-guest-x11), [paket Ubuntu 24.04](https://packages.ubuntu.com/noble/virtualbox-guest-x11)
6. [Mozilla: pengaturan DNS over HTTPS Firefox](https://support.mozilla.org/en-US/kb/dns-over-https)
7. [Manual Ubuntu: sudoers dan NOPASSWD](https://manpages.ubuntu.com/manpages/noble/man5/sudoers.5.html)
8. [Manual Ubuntu: visudo](https://manpages.ubuntu.com/manpages/noble/man8/visudo.8.html)
9. [NetworkManager: nmcli](https://networkmanager.pages.freedesktop.org/NetworkManager/NetworkManager/nmcli.html)
10. [Netplan: contoh DHCP dan IP statis](https://netplan.readthedocs.io/en/stable/examples/)
11. [Netplan: penggabungan file konfigurasi](https://netplan.readthedocs.io/en/0.106/netplan-generate/)
12. [Netplan: integrasi dengan Desktop NetworkManager](https://netplan.readthedocs.io/en/stable/netplan-everywhere/)
13. [cloud-init: menonaktifkan konfigurasi jaringan](https://docs.cloud-init.io/en/latest/reference/network-config.html#disabling-network-configuration)
14. [Netplan: try dan timeout](https://netplan.readthedocs.io/en/stable/netplan-try/)

Panduan ini menyediakan perintah konfigurasi dan pemeriksaan untuk dijalankan panitia. Status jaringan pada PC aktual dinyatakan siap setelah pengujian Ubuntu, Windows, dan reboot di atas berhasil.
