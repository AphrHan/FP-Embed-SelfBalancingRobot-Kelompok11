# 1. Judul dan Identitas Kelompok

## AMBALANCING MK3 — Self-Balancing Robot Berbasis ESP32 dengan Wireless Joystick dan Web Dashboard

**Final Project Embedded System — Kelompok 11**

| Nama lengkap anggota | NRP |
| --- | --- |
| Ahmad Hanif Al-Fatih | 5024241048 |
| Kun Alimul Ibad | 5024241026 |
| Lu'bah Al'Aini | 5024241082 |

## 2. Latar Belakang dan Tujuan

### Latar Belakang

Self-balancing robot merupakan robot beroda dua dengan karakteristik sistem *inverted pendulum* (pendulum terbalik). Pusat massa robot berada di atas sumbu roda sehingga sistem bersifat tidak stabil secara alami. Perubahan sudut kemiringan dapat menyebabkan robot terjatuh apabila tidak diimbangi dengan gerakan roda yang tepat. Sistem kendali umpan balik diperlukan untuk mengoreksi kemiringan robot secara aktif.

AMBALANCING MK3 merupakan self-balancing robot berbasis ESP32 yang menggunakan sensor MPU6050 untuk memperoleh data percepatan dan kecepatan sudut. Data sensor diolah menggunakan Complementary Filter untuk menghasilkan estimasi sudut kemiringan. PID controller menentukan arah dan besarnya koreksi motor berdasarkan sudut keseimbangan robot. Sinyal PWM dari ESP32 diteruskan melalui motor driver L9110S untuk mengendalikan dua motor DC TT.

Robot dilengkapi remote joystick berbasis ESP32 dengan komunikasi Wi-Fi UDP serta web dashboard sebagai antarmuka kalibrasi, tuning PID, dan pemantauan data secara real-time. Pada konfigurasi akhir (MK3), sistem catu daya menggunakan dua buck converter terpisah untuk bagian logika dan bagian motor.

### Tujuan

- Menghasilkan robot beroda dua dengan sistem kendali keseimbangan otomatis.
- Menerapkan pembacaan sensor IMU dan kendali PID pada ESP32.
- Mengendalikan gerakan maju, mundur, dan belok melalui remote joystick nirkabel.
- Menyediakan antarmuka web untuk kalibrasi, pengaturan parameter kendali, dan pemantauan kondisi robot.
- Mencapai kemampuan bergerak maju tanpa kehilangan keseimbangan sesuai target performa sistem.

## 3. Spesifikasi Hardware dan Bill of Materials (BOM)

Perangkat keras AMBALANCING MK3 terdiri atas unit robot dan unit remote joystick. Tabel berikut memuat komponen pada konfigurasi akhir (MK3). Unit robot mencakup sistem kendali, sensor, aktuator, catu daya, dan komponen mekanik. Unit remote terdiri atas ESP32 dan joystick analog sebagai perangkat masukan perintah gerakan.

| No. | Komponen | Spesifikasi | Jumlah | Harga satuan (Rp) | Subtotal (Rp) |
| ---: | --- | --- | ---: | ---: | ---: |
| 1 | Mikrokontroler robot | ESP32 DevKit | 1 | — | — |
| 2 | Mikrokontroler remote | ESP32 DevKit | 1 | — | — |
| 3 | Sensor IMU | MPU6050, accelerometer dan gyroscope 6-axis | 1 | — | — |
| 4 | Motor driver | L9110S Dual H-Bridge (HG7881) | 1 | — | — |
| 5 | Motor DC | TT DC Gear Motor, 3–6 V (suplai ditargetkan 5 V) | 2 | — | — |
| 6 | Buck converter logika | LM2596, target output 5 V | 1 | — | — |
| 7 | Buck converter motor | MP1584EN, target output 5 V | 1 | — | — |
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

Sistem AMBALANCING terdiri atas unit kendali robot, unit remote joystick, dan web dashboard. ESP32 pada robot berfungsi sebagai pusat pengolahan data sensor, pengendali keseimbangan, pengatur motor, serta perangkat komunikasi nirkabel. Arsitektur perangkat keras terdiri atas sistem catu daya, sensor IMU, mikrokontroler, motor driver, dan dua motor DC sebagai aktuator. Konfigurasi catu daya dikembangkan dari MK2 menjadi MK3 sebagai hasil akhir proyek.

#### 4.1.1 AMBALANCING MK2 — Konfigurasi Awal

![Wiring diagram AMBALANCING MK2]

<img width="2560" height="2043" alt="image" src="https://github.com/user-attachments/assets/27dbcd9b-1042-4225-9bf2-c8874f249562" />


*Gambar 1. Wiring diagram AMBALANCING MK2 dengan satu buck converter.*

Pada MK2, dua baterai Li-ion 18650 disusun secara seri dan dihubungkan ke satu buck converter MP1584EN. Keluaran regulator tersebut didistribusikan ke ESP32 dan motor driver L9110S melalui jalur daya 5 V yang sama. Sensor MPU6050 memperoleh suplai 3,3 V dari ESP32. Motor driver L9110S mengendalikan kedua motor DC TT berdasarkan sinyal PWM dari ESP32.

Konfigurasi ini memiliki rangkaian distribusi daya yang sederhana. Namun, penggunaan satu regulator untuk bagian logika dan motor membuat keduanya berbagi kapasitas arus yang sama. Ketika motor menarik arus besar saat mulai berputar atau melakukan koreksi keseimbangan, penurunan tegangan pada jalur suplai bersama berpotensi mengganggu kerja ESP32. Kondisi tersebut menjadi dasar pemisahan jalur daya pada MK3.

#### 4.1.2 AMBALANCING MK3 — Konfigurasi Akhir

![Wiring diagram AMBALANCING MK3]

<img width="2560" height="2043" alt="image" src="https://github.com/user-attachments/assets/049b4c62-02ef-4126-8b53-3170c4e26eb5" />


*Gambar 2. Wiring diagram AMBALANCING MK3 dengan pemisahan regulator daya logika dan daya motor.*

MK3 merupakan konfigurasi akhir perangkat keras AMBALANCING. Sistem menggunakan dua buck converter yang terhubung ke sumber baterai 2S yang sama. LM2596 digunakan untuk menyuplai ESP32 pada jalur daya logika, sedangkan MP1584EN digunakan untuk menyuplai L9110S pada jalur daya motor. MPU6050 tetap memperoleh suplai dari pin 3V3 ESP32.

Pemisahan regulator bertujuan mengurangi pengaruh lonjakan arus motor terhadap kestabilan suplai bagian logika dan sensor. Keluaran positif kedua regulator tidak disatukan, sedangkan ground tetap terhubung sebagai referensi bersama (*common ground*). Susunan sensor, mikrokontroler, motor driver, dan aktuator tetap dipertahankan sehingga perubahan arsitektur berfokus pada sistem catu daya.

#### 4.1.3 Perbandingan Arsitektur MK2 dan MK3

| Aspek | MK2 | MK3 (Konfigurasi Akhir) |
| --- | --- | --- |
| Sumber daya | Dua baterai Li-ion 18650 seri (2S) | Dua baterai Li-ion 18650 seri (2S) |
| Jumlah buck converter | 1 | 2 |
| Regulator daya logika | MP1584EN (bersama motor) | LM2596 |
| Regulator daya motor | MP1584EN (bersama logika) | MP1584EN |
| Distribusi daya | Satu keluaran 5 V untuk ESP32 dan driver | Dua keluaran 5 V yang terpisah |
| Suplai MPU6050 | 3,3 V dari ESP32 | 3,3 V dari ESP32 |
| Ground | Common ground | Common ground |
| Implikasi rancangan | Gangguan beban motor dapat memengaruhi jalur logika secara langsung | Pengaruh gangguan beban motor terhadap jalur logika diharapkan berkurang |

Perubahan MK2 ke MK3 merupakan penyempurnaan sistem distribusi daya tanpa mengubah prinsip dasar kendali keseimbangan robot. Pemisahan regulator pada MK3 tidak berarti kedua jalur terisolasi secara elektrik karena masih menggunakan baterai dan ground yang sama. Efektivitas pemisahan daya dinilai melalui pengujian tegangan dan respons robot, bukan hanya berdasarkan diagram rangkaian.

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

### 4.3 Tabel Pinout ESP32 Robot (MK3)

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

### 4.6 Power Management MK3

Sistem catu daya pada MK3 menggunakan dua baterai Li-ion 18650 yang disusun secara seri (2S). Konfigurasi tersebut menghasilkan tegangan nominal 7,4 V dan tegangan maksimum 8,4 V pada kondisi penuh untuk sel Li-ion standar 4,2 V. Tegangan baterai didistribusikan secara paralel ke input dua buck converter dengan fungsi yang berbeda.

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

SSID dan kata sandi pada firmware remote harus sesuai dengan konfigurasi access point robot agar komunikasi UDP dapat berlangsung.
