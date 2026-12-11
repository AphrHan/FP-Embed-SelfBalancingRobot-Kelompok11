# 1. Judul dan Identitas Kelompok

## AMBALANCING MK2 — Self-Balancing Robot Berbasis ESP32 dengan Wireless Joystick dan Web Dashboard

**Final Project Embedded System — Kelompok 11**

| Nama lengkap anggota | NRP |
| --- | --- |
| [Nama anggota 1] | [NRP] |
| [Nama anggota 2] | [NRP] |
| [Nama anggota lainnya] | [NRP] |

## 2. Latar Belakang dan Tujuan

### Latar Belakang

Self-balancing robot merupakan robot beroda dua dengan karakteristik sistem *inverted pendulum* (pendulum terbalik). Pusat massa robot berada di atas sumbu roda sehingga sistem bersifat tidak stabil secara alami. Perubahan sudut kemiringan dapat menyebabkan robot terjatuh apabila tidak diimbangi dengan gerakan roda yang tepat. Sistem kendali umpan balik diperlukan untuk mengoreksi kemiringan robot secara aktif.

AMBALANCING MK2 merupakan self-balancing robot berbasis ESP32 yang menggunakan sensor MPU6050 untuk memperoleh data percepatan dan kecepatan sudut. Data sensor diolah menggunakan Complementary Filter untuk menghasilkan estimasi sudut kemiringan. PID controller menentukan arah dan besarnya koreksi motor berdasarkan sudut keseimbangan robot. Sinyal PWM dari ESP32 diteruskan melalui motor driver L9110S untuk mengendalikan dua motor DC TT.

Robot dilengkapi remote joystick berbasis ESP32 dengan komunikasi Wi-Fi UDP serta web dashboard sebagai antarmuka kalibrasi, tuning PID, dan pemantauan data secara real-time. Sistem catu daya menggunakan dua buck converter terpisah untuk bagian logika dan bagian motor.

### Tujuan

- Menghasilkan robot beroda dua dengan sistem kendali keseimbangan otomatis.
- Menerapkan pembacaan sensor IMU dan kendali PID pada ESP32.
- Mengendalikan gerakan maju, mundur, dan belok melalui remote joystick nirkabel.
- Menyediakan antarmuka web untuk kalibrasi, pengaturan parameter kendali, dan pemantauan kondisi robot.
- Mencapai kemampuan bergerak maju tanpa kehilangan keseimbangan sesuai target performa sistem.

| Parameter performa | Target |
| --- | --- |
| Jarak tempuh maju tanpa jatuh | [Target jarak dalam meter] |
| Kecepatan berjalan maju | [Target kecepatan dalam m/s] |

## 3. Spesifikasi Hardware dan Bill of Materials (BOM)

Perangkat keras AMBALANCING MK2 terdiri atas unit robot dan unit remote joystick. Unit robot mencakup sistem kendali, sensor, aktuator, catu daya, dan komponen mekanik. Unit remote terdiri atas ESP32 dan joystick analog sebagai perangkat masukan perintah gerakan.

| No. | Komponen | Spesifikasi | Jumlah | Harga satuan (Rp) | Subtotal (Rp) |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Mikrokontroler robot | ESP32 DevKit | 1 | — | — |
| 2 | Mikrokontroler remote | ESP32 DevKit | 1 | — | — |
| 3 | Sensor IMU | MPU6050, accelerometer dan gyroscope 6-axis | 1 | — | — |
| 4 | Motor driver | L9110S Dual H-Bridge (HG7881) | 1 | — | — |
| 5 | Motor DC | TT DC Gear Motor, 3–6 V (suplai ditargetkan 5 V) | 2 | — | — |
| 6 | Buck converter logika | LM2596, output 5 V | 1 | — | — |
| 7 | Buck converter motor | MP1584EN, output 5 V | 1 | — | — |
| 8 | Baterai robot | Li-ion 18650, 3,7 V per sel, konfigurasi seri (2S) | 2 | — | — |
| 9 | Holder baterai | Holder untuk dua sel 18650 | 1 set | — | — |
| 10 | Roda | Roda motor TT | 2 | — | — |
| 11 | Sasis / body | [Material dan dimensi sasis] | 1 set | — | — |
| 12 | Joystick analog | KY-023, dua sumbu | 1 | — | — |
| 13 | Kabel dan konektor | Kabel penghubung komponen | 1 set | — | — |
| 14 | Sumber daya remote | [Jenis dan spesifikasi sumber daya remote] | 1 set | — | — |
| | **Total biaya riil** | | | | **[Rp …]** |

## 4. Arsitektur Sistem dan Wiring Diagram

### 4.1 Arsitektur Sistem

Sistem AMBALANCING MK2 terdiri atas unit kendali robot, unit remote joystick, dan web dashboard. ESP32 pada robot berfungsi sebagai pusat pengolahan data sensor, pengendali keseimbangan, pengatur motor, serta perangkat komunikasi nirkabel.

![Arsitektur Sistem dan Wiring Diagram AMBALANCING MK2](assets/wiring_robot.png)

*Gambar 1. Arsitektur perangkat keras dan wiring diagram AMBALANCING MK2.*

Rangkaian robot terdiri atas dua baterai 18650 yang terhubung secara seri, buck converter LM2596 dan MP1584EN, ESP32 DevKit, sensor MPU6050, motor driver L9110S, serta dua motor DC TT. LM2596 menyuplai bagian logika, sedangkan MP1584EN menyuplai bagian motor melalui L9110S.

### 4.2 Blok Diagram Sistem

Aliran data dan kendali pada robot ditunjukkan oleh blok diagram berikut.

```mermaid
flowchart TD
    J[Joystick KY-023] --> T[ESP32 Remote]
    T -->|Wi-Fi UDP| R[ESP32 Robot]
    W[Web Dashboard] <-->|Wi-Fi HTTP| R
    S[MPU6050] -->|I2C| F[Complementary Filter]
    F --> C[PID Controller]
    R -->|Target sudut| C
    C -->|PWM dan arah| D[L9110S]
    D --> A[Motor TT kiri]
    D --> B[Motor TT kanan]
    A --> M[Gerakan robot]
    B --> M
    M -. Umpan balik kemiringan .-> S
```

MPU6050 memberikan data accelerometer dan gyroscope kepada ESP32 melalui antarmuka I2C. Estimasi sudut dari Complementary Filter menjadi masukan PID controller untuk menentukan sinyal koreksi. L9110S menerima sinyal PWM dan mengatur kedua motor DC. Perubahan kemiringan robot kembali terukur oleh MPU6050 sehingga terbentuk sistem kendali umpan balik tertutup (*closed-loop control*).

### 4.3 Tabel Pinout ESP32 Robot

| Pin ESP32 | Komponen tujuan | Fungsi |
| --- | --- | --- |
| GPIO 25 | L9110S A-IA | Kontrol motor A |
| GPIO 26 | L9110S A-IB | Kontrol motor A |
| GPIO 27 | L9110S B-IA | Kontrol motor B |
| GPIO 14 | L9110S B-IB | Kontrol motor B |
| GPIO 22 | MPU6050 SDA | Jalur data I2C |
| GPIO 21 | MPU6050 SCL | Jalur clock I2C |
| 3V3 | MPU6050 VCC | Suplai sensor 3,3 V |
| VIN / 5V | LM2596 OUT+ | Suplai ESP32 5 V |
| GND | LM2596 OUT− dan MPU6050 GND | Referensi ground sistem |

Konfigurasi I2C menggunakan GPIO 22 sebagai SDA dan GPIO 21 sebagai SCL sesuai konfigurasi firmware robot.

### 4.4 Koneksi Motor Driver dan Motor

| Pin L9110S | Koneksi |
| --- | --- |
| A-IA | GPIO 25 ESP32 |
| A-IB | GPIO 26 ESP32 |
| B-IA | GPIO 27 ESP32 |
| B-IB | GPIO 14 ESP32 |
| VCC | MP1584EN OUT+ (5 V) |
| GND | MP1584EN OUT− / common ground |
| Output Motor A | Motor TT kiri |
| Output Motor B | Motor TT kanan |

L9110S berfungsi sebagai penghubung antara sinyal kendali ESP32 dan aktuator. Kedua kanal H-bridge mengendalikan arah putaran serta kecepatan motor melalui sinyal PWM. Pengaturan arah motor mengikuti konfigurasi inversi pada firmware.

### 4.5 Koneksi Sensor MPU6050

| Pin MPU6050 | Koneksi ke ESP32 |
| --- | --- |
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO 22 |
| SCL | GPIO 21 |
| AD0 | Konfigurasi default modul (alamat I2C `0x68`) |
| INT | Tidak digunakan |
| XDA | Tidak digunakan |
| XCL | Tidak digunakan |

MPU6050 merupakan sensor umpan balik utama untuk mendeteksi kemiringan dan kecepatan sudut robot.

### 4.6 Power Management

Sistem catu daya menggunakan dua baterai Li-ion 18650 yang disusun secara seri (2S). Konfigurasi tersebut menghasilkan tegangan nominal 7,4 V dan tegangan maksimum 8,4 V pada kondisi penuh untuk sel Li-ion standar 4,2 V. Tegangan baterai didistribusikan secara paralel ke input dua buck converter dengan fungsi yang berbeda.

LM2596 merupakan regulator pada jalur daya logika dengan tegangan keluaran yang ditargetkan sebesar 5 V untuk ESP32. Sensor MPU6050 memperoleh tegangan 3,3 V dari pin 3V3 ESP32. MP1584EN merupakan regulator pada jalur daya motor dengan tegangan keluaran yang ditargetkan sebesar 5 V untuk L9110S dan kedua motor DC TT.

| Jalur daya | Sumber | Tegangan nominal / target | Beban |
| --- | --- | --- | --- |
| Daya utama | Dua baterai 18650 seri | 7,4 V nominal | LM2596 dan MP1584EN |
| Daya logika | LM2596 | 5 V | ESP32 |
| Daya sensor | Pin 3V3 ESP32 | 3,3 V | MPU6050 |
| Daya motor | MP1584EN | 5 V | L9110S dan dua motor TT |

Kedua buck converter memiliki jalur keluaran positif yang terpisah dan referensi ground bersama (*common ground*) melalui negatif sumber daya. Pemisahan regulator bertujuan mengurangi pengaruh lonjakan arus dan gangguan tegangan dari motor terhadap suplai ESP32 dan sensor. Tegangan pada tabel merupakan nilai nominal dan target rancangan, bukan hasil pengukuran berbeban.

### 4.7 Arsitektur Komunikasi dan Remote Joystick

ESP32 pada robot beroperasi sebagai Wi-Fi Access Point sekaligus web server. ESP32 pada remote joystick beroperasi sebagai station dan mengirimkan perintah gerakan melalui protokol UDP. Sumbu X joystick KY-023 menentukan arah belok, sedangkan sumbu Y menentukan gerakan maju dan mundur.

| Pin KY-023 | Pin ESP32 remote | Fungsi |
| --- | --- | --- |
| VCC | 3V3 | Suplai joystick |
| GND | GND | Ground |
| VRx | GPIO 35 | Kontrol belok kiri dan kanan |
| VRy | GPIO 34 | Kontrol maju dan mundur |
| SW | Tidak digunakan | — |

| Parameter komunikasi | Konfigurasi |
| --- | --- |
| Komunikasi robot–remote | Wi-Fi UDP |
| Mode Wi-Fi robot | Access Point |
| Mode Wi-Fi remote | Station |
| Port UDP robot | `4210` |
| Alamat web dashboard | `http://192.168.4.1` |

Web dashboard menyediakan antarmuka kalibrasi titik tegak, pengaturan parameter PID, pengaturan motor, monitoring data sensor, serta kontrol ARM/DISARM. Antarmuka ini memungkinkan pengaturan sistem secara real-time tanpa perubahan langsung pada source code maupun pengunggahan ulang firmware.
