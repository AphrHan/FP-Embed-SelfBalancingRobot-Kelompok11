# 1. Judul dan Identitas Kelompok

## AMBALANCING MK2 — Self-Balancing Robot Berbasis ESP32 dengan Wireless Joystick dan Web Dashboard

**Final Project Embedded System — Kelompok 11**

| Nama lengkap anggota | NRP |
| --- | --- |
| [Nama anggota 1] | [NRP] |
| [Nama anggota 2] | [NRP] |
| [Tambahkan anggota lainnya sesuai jumlah anggota kelompok] | [NRP] |

## 2. Latar Belakang dan Tujuan

### Latar Belakang

Self-balancing robot merupakan robot beroda dua yang memiliki karakteristik sistem *inverted pendulum* (pendulum terbalik). Pada sistem ini, posisi pusat massa berada di atas sumbu roda sehingga robot secara alami tidak stabil dan dapat terjatuh ketika mengalami perubahan sudut kemiringan. Untuk mempertahankan keseimbangan, diperlukan sistem kendali umpan balik yang mampu mendeteksi kemiringan dan memberikan koreksi melalui kedua motor secara terus-menerus.

Pada proyek AMBALANCING MK2, ESP32 digunakan sebagai mikrokontroler utama untuk membaca data accelerometer dan gyroscope dari sensor MPU6050. Data sensor diolah untuk memperoleh estimasi sudut kemiringan robot, kemudian digunakan oleh PID controller untuk menentukan arah dan besarnya sinyal PWM motor. Kedua motor DC dikendalikan melalui motor driver L9110S untuk mengoreksi posisi robot. Sistem juga dilengkapi remote joystick berbasis ESP32 yang berkomunikasi melalui Wi-Fi UDP serta web dashboard untuk kalibrasi, pemantauan data, dan penyesuaian parameter kendali secara langsung tanpa mengunggah ulang firmware.

### Tujuan

- Merancang dan membangun robot dua roda yang mampu mempertahankan keseimbangan secara otomatis.
- Mengintegrasikan sensor IMU, mikrokontroler, motor driver, dan aktuator dalam sistem kendali umpan balik.
- Mengimplementasikan kendali gerakan maju, mundur, dan belok menggunakan remote joystick nirkabel.
- Menyediakan web dashboard untuk mempermudah kalibrasi, tuning parameter, dan pemantauan respons robot.
- Menguji kemampuan robot berjalan maju tanpa jatuh dengan target performa berikut.

| Parameter target | Target |
| --- | --- |
| Jarak tempuh maju tanpa jatuh | [Isi target dalam meter sesuai ketentuan pengujian] |
| Kecepatan berjalan maju | [Isi target dalam m/s] |

> Target performa di atas belum ditetapkan dalam data yang tersedia. Nilai hasil pengujian akan dilaporkan setelah pengujian lintasan selesai.

## 3. Spesifikasi Hardware dan Bill of Materials (BOM)

Sistem terdiri atas dua perangkat, yaitu robot sebagai receiver dan remote joystick sebagai transmitter. Daftar berikut disusun berdasarkan komponen yang telah disebutkan dalam perakitan serta konfigurasi firmware terbaru.

| No. | Komponen | Spesifikasi | Jumlah | Harga satuan (Rp) | Subtotal (Rp) |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Mikrokontroler | ESP32 DevKit (robot dan remote) | 2 | — | — |
| 2 | Sensor IMU | MPU6050, accelerometer dan gyroscope 6-axis | 1 | — | — |
| 3 | Motor driver | L9110S dual H-bridge | 1 | — | — |
| 4 | Motor DC | Gear motor TT kuning, batas tegangan motor yang digunakan 5 V | 2 | — | — |
| 5 | Buck converter | MP1584EN, output ditargetkan 5 V | 1* | — | — |
| 6 | Baterai robot | Sumber DC sekitar 8 V; jenis, kapasitas, dan konfigurasi sel [isi] | 1 set | — | — |
| 7 | Holder baterai | [Isi tipe dan konfigurasi holder aktual] | 1* | — | — |
| 8 | Roda | Roda motor TT; diameter [isi] | 2 | — | — |
| 9 | Sasis / body | [Isi material dan dimensi sasis aktual] | 1 set | — | — |
| 10 | Joystick analog | KY-023, dua sumbu | 1 | — | — |
| 11 | PCB dan kabel | PCB perakitan, kabel dan konektor | 1 set* | — | — |
| 12 | Sumber daya remote | [Isi jenis sumber daya yang digunakan] | 1 set* | — | — |
| | **Total biaya riil** | | | | **[Rp …]** |

*Jumlah bertanda `*` perlu dikonfirmasi berdasarkan rakitan fisik. Harga diisi berdasarkan pembelian aktual; tanda — bukan berarti harga Rp0. Komponen tambahan seperti saklar, fuse, kapasitor, atau regulator kedua hanya dimasukkan ke BOM apabila benar-benar terpasang.*

## 4. Arsitektur Sistem dan Wiring Diagram

### 4.1 Blok Diagram Sistem

Sistem menggunakan dua ESP32. ESP32 pada remote membaca sumbu X dan Y joystick serta mengirimkan perintah gerakan melalui UDP. ESP32 pada robot bertindak sebagai Wi-Fi Access Point, menerima perintah remote, membaca MPU6050 melalui I2C, menjalankan Complementary Filter dan PID controller, kemudian menghasilkan PWM untuk L9110S. Web dashboard diakses melalui jaringan Wi-Fi robot untuk kalibrasi, monitoring, tuning, dan pengaturan ARM/DISARM.

```mermaid
flowchart TD
    subgraph TX[Remote - Transmitter]
        J[Joystick KY-023] -->|ADC X dan Y| T[ESP32 Remote]
    end
    subgraph RX[Robot - Receiver]
        R[ESP32 Robot / Wi-Fi AP]
        IMU[MPU6050] -->|I2C| F[Complementary Filter]
        R -->|Target sudut dan belok| C[PID Controller]
        F -->|Estimasi sudut| C
        C --> M[PWM dan arah motor]
        M --> D[L9110S]
        D --> ML[Motor TT kiri]
        D --> MR[Motor TT kanan]
        ML --> B[Gerakan dan kemiringan robot]
        MR --> B
        B -. Umpan balik kemiringan .-> IMU
    end
    T -->|Wi-Fi UDP port 4210| R
    W[Browser / Web Dashboard] <-->|Wi-Fi HTTP| R
```

Blok pembacaan sensor, filtering, PID, dan pembangkitan PWM dijalankan pada ESP32 robot. Feedback sistem berasal dari sensor IMU; firmware yang diperiksa belum menggunakan rotary encoder sebagai feedback kecepatan roda. Control loop ditargetkan berjalan pada 200 Hz, sementara remote mengirimkan data sekitar 50 Hz. Firmware juga menyediakan pemutusan motor ketika robot terjatuh dan penetralan perintah gerakan ketika komunikasi remote terputus.

### 4.2 Wiring Diagram Robot

Skema berikut merupakan koneksi logis berdasarkan pin firmware `Ambalancing/src/main.cpp` dan komponen yang telah disebutkan. Susunan ini menggambarkan konfigurasi satu buck converter yang menyuplai jalur 5 V robot; kecukupan arus dan kesesuaian dengan PCB fisik masih perlu diperiksa.

```mermaid
flowchart LR
    BAT[Baterai sekitar 8 V] -->|Positif dan negatif| BUCK[MP1584EN]
    BUCK -->|OUT+ 5 V| V5[Jalur 5 V]
    BUCK -->|OUT- GND| G[Common ground]
    V5 -->|VIN / 5V| E[ESP32 Robot]
    V5 -->|VCC| D[L9110S]
    G --- E
    G --- D
    G --- I[MPU6050]
    E -->|3V3 ke VCC| I
    E <-->|GPIO 22 SDA / GPIO 21 SCL| I
    E -->|GPIO 25 A-IA / GPIO 26 A-IB| D
    E -->|GPIO 27 B-IA / GPIO 14 B-IB| D
    D -->|Output Motor A| L[Motor TT kiri]
    D -->|Output Motor B| R[Motor TT kanan]
```

#### Tabel pinout ESP32 robot

| Pin ESP32 | Pin komponen tujuan | Fungsi |
| --- | --- | --- |
| GPIO 25 | L9110S A-IA | Input kontrol motor A |
| GPIO 26 | L9110S A-IB | Input kontrol motor A |
| GPIO 27 | L9110S B-IA | Input kontrol motor B |
| GPIO 14 | L9110S B-IB | Input kontrol motor B |
| GPIO 22 | MPU6050 SDA | Data I2C |
| GPIO 21 | MPU6050 SCL | Clock I2C |
| 3V3 | MPU6050 VCC | Suplai sensor 3,3 V |
| VIN / 5V | MP1584EN OUT+ | Suplai ESP32 5 V |
| GND | MP1584EN OUT−, L9110S GND, MPU6050 GND | Referensi ground bersama |

> GPIO 22 digunakan sebagai SDA dan GPIO 21 sebagai SCL sesuai kode, bukan konfigurasi default I2C ESP32.

#### Pin tambahan MPU6050 dan keluaran driver

| Komponen / pin | Sambungan |
| --- | --- |
| MPU6050 AD0 | GND atau konfigurasi bawaan modul yang menghasilkan alamat `0x68` |
| MPU6050 INT, XDA, XCL | Tidak digunakan oleh firmware |
| L9110S VCC | Jalur suplai motor 5 V |
| L9110S output Motor A | Dua terminal motor TT kiri |
| L9110S output Motor B | Dua terminal motor TT kanan |

Polaritas kedua terminal motor disesuaikan dengan arah rotasi aktual dan konfigurasi inversi motor pada firmware.

### 4.3 Wiring Diagram Remote Joystick

```mermaid
flowchart LR
    P[Sumber daya remote 5 V] -->|USB / suplai sesuai board| E[ESP32 Remote]
    E -->|3V3 ke VCC| J[Joystick KY-023]
    E ---|GND| J
    J -->|VRx ke GPIO 35| E
    J -->|VRy ke GPIO 34| E
    E -. Wi-Fi UDP .-> R[ESP32 Robot]
```

| Pin joystick KY-023 | Pin ESP32 remote | Fungsi |
| --- | --- | --- |
| VCC | 3V3 | Suplai joystick |
| GND | GND | Ground |
| VRx | GPIO 35 | Belok kiri dan kanan |
| VRy | GPIO 34 | Gerakan maju dan mundur |
| SW | Tidak dihubungkan | Tombol tidak digunakan dalam firmware |

Suplai joystick menggunakan 3,3 V agar sinyal analog sesuai dengan level tegangan input ESP32. Remote memiliki sumber daya tersendiri dan tidak memerlukan sambungan kabel ke robot.

### 4.4 Power Management

Pada konfigurasi awal, sumber daya sekitar 8 V diturunkan oleh MP1584EN menjadi 5 V. Jalur keluaran 5 V bercabang menuju ESP32 dan motor driver L9110S. MPU6050 memperoleh suplai 3,3 V dari ESP32. Semua ground pada robot terhubung sebagai *common ground*.

Untuk memenuhi rancangan pemisahan daya logika dan daya motor, berikut skema pengembangan yang disarankan. Kedua jalur menggunakan regulator terpisah sehingga lonjakan arus motor tidak langsung membebani regulator logika.

```mermaid
flowchart TD
    B[Baterai sekitar 8 V] --> S[Fuse dan saklar]
    S --> BL[Regulator logika MP1584EN / 5 V]
    S --> BM[Regulator motor terpisah / 5 V]
    BL --> E[ESP32]
    E -->|3,3 V| I[MPU6050]
    BM --> D[L9110S]
    D --> M[Dua motor TT]
    E -. Sinyal PWM .-> D
    G[Common ground] --- BL
    G --- BM
    G --- E
    G --- I
    G --- D
```

Regulator motor harus dipilih berdasarkan rentang tegangan baterai, kebutuhan arus kedua motor, kemampuan pendinginan, dan penanganan lonjakan tegangan saat motor membalik arah. Output positif kedua regulator tidak disatukan. Pada konfigurasi satu regulator, jalur daya logika dan motor hanya bercabang dari sumber 5 V yang sama, sehingga belum merupakan pemisahan regulator yang independen.

> **Status:** skema dua regulator, fuse, dan saklar di atas adalah rancangan pengembangan, bukan klaim bahwa seluruh komponen tersebut telah terpasang. Sesuaikan diagram dengan wiring aktual sebelum pengumpulan laporan. Jangan menggunakan regulator yang sudah rusak atau terbakar, dan pastikan output 5 V stabil ketika motor bekerja.

### 4.5 Konfigurasi Komunikasi dan Firmware

| Parameter | Konfigurasi firmware terbaru |
| --- | --- |
| Framework | Arduino Framework melalui PlatformIO |
| Komunikasi robot–remote | Wi-Fi UDP |
| Mode Wi-Fi robot | Access Point |
| Mode Wi-Fi remote | Station |
| Alamat web dashboard | `http://192.168.4.1` |
| Port UDP robot | `4210` |
| Port UDP lokal remote | `4211` |
| Alamat I2C MPU6050 | `0x68` |
| Frekuensi kontrol | Target 200 Hz |
| Frekuensi PWM | 20 kHz |
| Resolusi PWM | 8-bit |

**Catatan integrasi:** pada ZIP firmware revisi 3, SSID robot adalah `Ambalancing_mk2`, sedangkan SSID pada source code remote masih `Ambalancing_mk1`. Kedua SSID perlu disamakan agar remote dapat terhubung. Status perubahan pada perangkat fisik belum diketahui.

---

*Draft laporan tahap awal (poin 1–4). Poin 5–8 akan dilengkapi setelah implementasi, tuning, serta pengujian akhir selesai.*
