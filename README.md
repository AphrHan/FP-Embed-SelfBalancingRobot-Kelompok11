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
| 1 | Mikrokontroler robot | ESP32 DevKit | 1 | 80.0000 | 80.000 |
| 2 | Mikrokontroler remote | ESP32 DevKit | 1 | 80.000 | 80.000 |
| 3 | Sensor IMU | MPU6050, accelerometer dan gyroscope 6-axis | 1 | 48.700 | 48.700 |
| 4 | Motor driver | L9110S Dual H-Bridge (HG7881) | 1 | 12.500 | 12.500 |
| 5 | Motor DC & Roda | TT DC Gear Motor, 3–6 V (suplai ditargetkan 5 V) | 2 | 10.600 | 21.200 |
| 6 | Buck converter logika | LM2596, target output 5 V | 1 | 12.500 | 12.500 |
| 7 | Buck converter motor | MP1584EN, target output 5 V | 1 | 7.500 | 7.500 |
| 8 | Baterai robot | Li-ion 18650, 3,7 V per sel, konfigurasi seri (2S) | 2 | 18.000 | 36.000 |
| 9 | Holder baterai | Holder untuk dua sel 18650 | 1 set | 9.800 | 9.800 |
| 10 | Sasis / body | [Material dan dimensi sasis] | 1 (3d Print) | — | — |
| 11 | Joystick analog | KY-023, dua sumbu | 1 (Meminjam) | — | — |
| 12 | Kabel dan Jumper | Kabel penghubung komponen | 3 set | 30.000 | 30.000 |
| | **Total biaya riil** | | | | **[Rp 338.200]** |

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

## 5. Implementasi Metode (Inti Teknis)

### 5.1 Data Akuisisi dan Filtering

AMBALANCING MK3 menggunakan sensor MPU6050 sebagai perangkat akuisisi data yang terdiri atas accelerometer dan gyroscope. Sensor tersebut berkomunikasi dengan ESP32 melalui protokol I2C untuk memperoleh data percepatan dan kecepatan sudut secara real-time.

Accelerometer digunakan untuk memperoleh sudut kemiringan berdasarkan percepatan gravitasi, sedangkan gyroscope digunakan untuk mengukur kecepatan perubahan sudut robot. Accelerometer memiliki kelemahan berupa noise akibat getaran dan percepatan gerak robot, sementara gyroscope memiliki kelemahan berupa drift apabila dilakukan integrasi dalam jangka waktu tertentu.

Untuk mengatasi kedua permasalahan tersebut, sistem menggunakan Complementary Filter yang menggabungkan data accelerometer dan gyroscope sehingga menghasilkan estimasi sudut yang lebih stabil.

Persamaan Complementary Filter yang digunakan adalah:

$$
\theta_t = \alpha(\theta_{t-1}+\omega_t\Delta t)+(1-\alpha)\theta_{acc}
$$

Keterangan:

- $\theta_t$ : sudut hasil filtering saat ini.
- $\theta_{t-1}$ : sudut hasil filtering sebelumnya.
- $\omega_t$ : kecepatan sudut dari gyroscope.
- $\Delta t$ : interval waktu pembacaan sensor.
- $\theta_{acc}$ : sudut hasil pembacaan accelerometer.
- $\alpha$ : koefisien Complementary Filter.

Pada firmware acuan, koefisien Complementary Filter yang digunakan adalah 0,98 dengan target frekuensi kontrol sebesar 200 Hz atau interval 5 ms.

Selain Complementary Filter, sistem menggunakan Low-Pass Filter pada data gyroscope untuk mengurangi noise yang dapat memengaruhi komponen derivative pada PID controller.

$$
\omega_{filtered}=\beta\omega_t+(1-\beta)\omega_{filtered,prev}
$$

Koefisien Low-Pass Filter pada firmware acuan adalah 0,5.

### 5.2 Kalibrasi Titik Keseimbangan

Kalibrasi dilakukan untuk menentukan sudut referensi ketika robot berada pada titik keseimbangan mekanisnya. Nilai tersebut disimpan sebagai `uprightOffset`, yang digunakan untuk mengoreksi sudut hasil filtering.

$$
\theta_{corrected}=\theta_{filtered}-\theta_{offset}
$$

Dengan adanya kalibrasi ini, posisi keseimbangan robot direpresentasikan sebagai sudut 0°, meskipun posisi pemasangan sensor MPU6050 tidak menghasilkan pembacaan sudut mentah sebesar 0°.

Kalibrasi dilakukan melalui web dashboard dengan menonaktifkan motor menggunakan fitur DISARM, memosisikan robot pada titik keseimbangannya, kemudian menetapkan posisi tersebut sebagai referensi sudut.

### 5.3 Sistem Kontrol PID

Sistem kendali AMBALANCING MK3 menggunakan Proportional-Integral-Derivative (PID) Controller untuk mempertahankan keseimbangan robot secara otomatis.

PID controller bekerja dengan menghitung selisih antara sudut target dan sudut aktual robot. Selisih tersebut digunakan untuk menentukan besarnya koreksi yang diberikan kepada kedua motor DC.

Persamaan error sudut adalah:

$$
e(t)=\theta_{target}-\theta_{corrected}
$$

Persamaan umum PID controller adalah:

$$
u(t)=K_pe(t)+K_i\int e(t)dt+K_d\frac{de(t)}{dt}
$$

Pada implementasi firmware, komponen derivative menggunakan data kecepatan sudut dari gyroscope yang telah melalui proses filtering.

$$
u(t)=K_pe(t)+K_i\int e(t)dt-K_d\omega_{filtered}
$$

Masing-masing komponen memiliki fungsi sebagai berikut:

| Komponen | Fungsi |
| --- | --- |
| Proportional (Kp) | Memberikan koreksi berdasarkan besarnya error sudut robot. |
| Integral (Ki) | Mengoreksi error yang terakumulasi terhadap waktu. |
| Derivative (Kd) | Memberikan redaman berdasarkan kecepatan perubahan sudut untuk mengurangi osilasi. |

Keluaran PID dibatasi pada rentang -255 hingga 255 sebelum diteruskan ke sistem pengendalian motor. Tanda keluaran menentukan arah koreksi, sedangkan besar keluarannya menentukan duty cycle PWM.

Ketika robot mengalami kemiringan, kedua motor bergerak untuk memindahkan titik tumpu roda ke arah yang diperlukan sehingga robot dapat kembali mendekati titik keseimbangannya.

### 5.4 Motor Deadband Compensation

Motor DC TT memiliki karakteristik deadzone, yaitu kondisi ketika motor belum mampu berputar meskipun telah menerima sinyal PWM dengan nilai tertentu. Kondisi tersebut disebabkan oleh gesekan mekanis, karakteristik gearbox, dan beban motor.

Untuk mengatasi permasalahan tersebut, firmware menerapkan motor deadband compensation dengan menetapkan nilai PWM minimum pada arah positif dan negatif.

Kompensasi ini memungkinkan motor memberikan respons terhadap keluaran PID yang relatif kecil. Pengaturan PWM minimum dilakukan melalui web dashboard agar karakteristik aktuator dapat disesuaikan dengan kebutuhan keseimbangan robot.

Nilai PWM minimum harus disesuaikan secara tepat karena nilai yang terlalu rendah dapat menyebabkan keterlambatan respons motor, sedangkan nilai yang terlalu tinggi dapat menghasilkan koreksi yang terlalu agresif dan meningkatkan osilasi.

### 5.5 PID Tuning

Proses PID tuning dilakukan menggunakan metode manual tuning atau trial and error dengan memperhatikan respons robot terhadap perubahan parameter kendali.

Pengaturan parameter dilakukan secara real-time melalui web dashboard sehingga proses tuning tidak memerlukan pengunggahan ulang firmware ke ESP32.

Proses tuning dilakukan dengan menyesuaikan nilai Kp untuk mendapatkan kekuatan koreksi yang sesuai, kemudian menyesuaikan Kd untuk meredam osilasi akibat perubahan sudut. Komponen integral dievaluasi untuk menghindari akumulasi error yang dapat memperbesar overshoot.

Berdasarkan data pengujian tuning akhir, diperoleh konfigurasi sebagai berikut:

| Parameter | Nilai |
| --- | --- |
| Kp | 40 |
| Ki | Kontribusi integral 0 pada seluruh sampel |
| Kd | [Isi nilai Kd pada dashboard final] |
| Setpoint sudut | 0° |
| Upright Offset | [Isi hasil kalibrasi final] |
| Minimum PWM positif | [Isi parameter final] |
| Minimum PWM negatif | [Isi parameter final] |
| Complementary Filter | 0,98 berdasarkan firmware acuan |
| Gyroscope Low-Pass Filter | 0,5 berdasarkan firmware acuan |
| Control Loop | Target 200 Hz |
| Resolusi PWM | 8-bit |
| Batas keluaran PID | -255 hingga 255 |

Nilai Kp sebesar 40 diperoleh berdasarkan hubungan antara error sudut dan komponen proportional pada data eksperimen. Seluruh sampel pengujian menunjukkan kontribusi integral sebesar nol sehingga respons kendali pada pengujian tersebut didominasi oleh komponen proportional dan derivative.

### 5.6 Implementasi Wireless Controller dan Web Dashboard

Sistem menggunakan dua ESP32 yang berkomunikasi melalui Wi-Fi dengan protokol UDP. ESP32 pada remote membaca nilai analog dari joystick KY-023, kemudian mengirimkan perintah gerakan kepada ESP32 pada robot.

Perintah joystick digunakan untuk menyesuaikan target sudut dan arah belok robot, sedangkan PID controller tetap bekerja secara otomatis untuk mempertahankan keseimbangan.

ESP32 pada robot juga berfungsi sebagai web server yang menyediakan web dashboard untuk melakukan:

- Monitoring sudut kemiringan robot secara real-time.
- Pengaturan parameter Kp, Ki, dan Kd.
- Kalibrasi titik keseimbangan.
- Pengaturan minimum PWM motor.
- Aktivasi dan deaktivasi motor melalui fitur ARM/DISARM.
- Penyimpanan parameter kendali.
- Perekaman dan pengunduhan data pengujian dalam format CSV.

Firmware juga dilengkapi dengan mekanisme fall detection untuk menghentikan motor ketika kemiringan robot melampaui batas keselamatan serta communication failsafe untuk menetralkan perintah gerakan ketika komunikasi dengan remote terputus.

## 6. Hasil Pengujian dan Data Eksperimen

Pengujian dilakukan untuk mengetahui kemampuan AMBALANCING MK3 dalam mempertahankan keseimbangan serta memberikan respons terhadap perubahan sudut dan gangguan eksternal.

Data pengujian direkam melalui sistem telemetry firmware dalam format CSV. Pengujian terdiri atas dua kondisi, yaitu pengujian keseimbangan dalam kondisi diam dan pengujian pemulihan keseimbangan setelah diberikan gangguan.

Masing-masing rekaman terdiri atas 300 sampel dengan interval pencatatan 10 ms atau frekuensi pencatatan nominal 100 Hz.

Parameter yang direkam meliputi:

- Waktu pengujian.
- Sudut aktual robot.
- Setpoint sudut.
- Output PID.
- Komponen proportional, integral, dan derivative.
- Kecepatan sudut gyroscope.
- PWM motor kiri dan kanan.

### 6.1 Pengujian Data Akuisisi dan Filtering

Complementary Filter digunakan untuk menghasilkan estimasi sudut yang menjadi masukan utama PID controller. Sudut hasil pengolahan sensor direpresentasikan melalui kolom `sudut_deg` pada data telemetry.

Data tersebut digunakan untuk mengevaluasi perubahan sudut robot terhadap setpoint keseimbangan sebesar 0°.

CSV pengujian memuat data sudut aktual dan kecepatan sudut gyroscope, tetapi tidak memuat data sudut mentah accelerometer dan sudut hasil filtering sebagai dua kolom terpisah. Oleh karena itu, evaluasi kuantitatif perbandingan raw angle dan filtered angle memerlukan rekaman sensor tambahan.

### 6.2 Pengujian Keseimbangan dalam Kondisi Diam

Pengujian kondisi diam dilakukan dengan target sudut sebesar 0° untuk mengetahui kemampuan robot dalam mempertahankan keseimbangan tanpa perintah perpindahan.

![Grafik Respons Sudut Kondisi Diam](assets/sudut_kondisi_diam.png)

Berdasarkan grafik, sudut robot mengalami osilasi di sekitar setpoint. Selama interval awal pengujian, robot mampu memberikan koreksi terhadap perubahan kemiringan dengan sebagian besar sampel berada dalam rentang ±5°.

Pada detik ke-2,74, sudut robot mencapai -6,12° dan keluaran PID mencapai batas maksimum sebesar 255. Setelah kondisi tersebut, kemiringan robot terus meningkat hingga mencapai -26,81° pada akhir rekaman.

![Grafik Respons PID dan PWM Kondisi Diam](assets/pwm_kondisi_diam.png)

Grafik keluaran PID dan PWM menunjukkan bahwa sistem memberikan koreksi yang semakin besar ketika robot mengalami peningkatan error sudut. Namun, ketika keluaran mencapai batas maksimum, kemampuan koreksi motor tidak lagi mencukupi untuk mengembalikan robot menuju titik keseimbangan pada interval yang direkam.

Hasil perhitungan pengujian kondisi diam adalah sebagai berikut:

| Parameter | Hasil |
| --- | ---: |
| Jumlah sampel | 300 |
| Rentang waktu rekaman | 0–2,99 s |
| Setpoint | 0° |
| Sudut minimum | -26,81° |
| Sudut maksimum | 4,98° |
| Mean Absolute Error (MAE) | 2,79° |
| Root Mean Square Error (RMSE) | 4,65° |
| Persentase sudut dalam rentang ±5° | 90,33% |
| Persentase saturasi PID | 9,00% |

Data eksperimen: [CSV Pengujian Kondisi Diam](assets/data_kondisi_diam.csv).

### 6.3 Pengujian Pemulihan Gangguan

Pengujian pemulihan gangguan dilakukan untuk mengetahui respons sistem kendali ketika robot mengalami perubahan sudut akibat gangguan eksternal.

![Grafik Respons Sudut Pemulihan Gangguan](assets/sudut_pemulihan_gangguan.png)

Berdasarkan grafik, robot mengalami perubahan sudut yang lebih besar dibandingkan dengan pengujian kondisi diam.

Pada detik ke-1,85, sudut robot mencapai -12,36°. PID controller kemudian memberikan koreksi sehingga sudut robot kembali mendekati setpoint. Pada detik ke-2,02, sudut robot mencapai 0,22°.

Perubahan tersebut menunjukkan bahwa sistem mampu memberikan respons pemulihan terhadap gangguan. Namun, robot masih mengalami overshoot dan belum mampu mempertahankan keseimbangan secara konsisten setelah pemulihan tersebut.

Pada detik ke-2,83, keluaran PID kembali mencapai batas maksimum sebesar 255. Kemiringan robot kemudian meningkat hingga mencapai -29,74° pada akhir rekaman.

![Grafik Respons PID dan PWM Pemulihan Gangguan](assets/pwm_pemulihan_gangguan.png)

Hasil perhitungan pengujian pemulihan gangguan adalah sebagai berikut:

| Parameter | Hasil |
| --- | ---: |
| Jumlah sampel | 300 |
| Rentang waktu rekaman | 0–2,99 s |
| Setpoint | 0° |
| Sudut minimum | -29,74° |
| Sudut maksimum | 5,54° |
| Mean Absolute Error (MAE) | 3,79° |
| Root Mean Square Error (RMSE) | 5,98° |
| Persentase sudut dalam rentang ±5° | 81,33% |
| Persentase saturasi PID | 15,67% |

Data eksperimen: [CSV Pengujian Pemulihan Gangguan](assets/data_pemulihan_gangguan.csv).

### 6.4 Perbandingan Hasil Pengujian

Evaluasi performa keseimbangan dilakukan menggunakan Mean Absolute Error (MAE) dan Root Mean Square Error (RMSE).
Semakin kecil nilai MAE dan RMSE, semakin kecil penyimpangan sudut aktual terhadap setpoint keseimbangan.

| Parameter | Kondisi Diam | Pemulihan Gangguan |
| --- | ---: | ---: |
| Jumlah sampel | 300 | 300 |
| MAE | 2,79° | 3,79° |
| RMSE | 4,65° | 5,98° |
| Sudut absolut maksimum | 26,81° | 29,74° |
| Sudut dalam rentang ±5° | 90,33% | 81,33% |
| Jumlah sampel saturasi PID | 27 | 47 |
| Persentase saturasi PID | 9,00% | 15,67% |

Hasil pengujian menunjukkan bahwa robot memiliki respons keseimbangan yang lebih baik pada kondisi diam dibandingkan dengan kondisi setelah diberikan gangguan. Gangguan eksternal meningkatkan besarnya error sudut dan frekuensi saturasi keluaran PID.

Meskipun demikian, sistem mampu memberikan koreksi dan membawa sudut robot kembali mendekati setpoint pada sebagian interval pengujian. Hal tersebut menunjukkan bahwa algoritma kendali mampu menjalankan fungsi koreksi keseimbangan, tetapi masih memiliki keterbatasan dalam menangani gangguan yang relatif besar.

### 6.5 Pengujian Performa Robot

Berdasarkan video hasil tuning, robot mampu mempertahankan posisi tegak secara mandiri dan melakukan perpindahan pada permukaan datar selama beberapa detik tanpa bantuan langsung dari pengguna.

Pada bagian awal video, robot masih beberapa kali diberikan bantuan untuk mencapai titik keseimbangan. Setelah dilepaskan, robot mampu melakukan koreksi melalui kedua roda dan mempertahankan keseimbangan sambil bergerak.

| Jenis pengujian | Hasil | Status |
| --- | --- | --- |
| Balancing dalam kondisi diam | Sebagian besar sampel berada dalam rentang ±5° | Berhasil sebagian |
| Pemulihan gangguan | Sudut kembali dari -12,36° menuju 0,22° | Berhasil melakukan pemulihan sementara |
| Balancing mandiri | Robot mampu berdiri tanpa dipegang selama beberapa detik | Berhasil dalam interval demonstrasi |
| Perpindahan robot | Robot mampu bergerak sambil mempertahankan keseimbangan sementara | Berhasil dalam interval demonstrasi |

Pengujian performa lintasan secara kuantitatif disajikan melalui tabel berikut:

| Percobaan | Jarak tempuh (m) | Waktu tempuh (s) | Kecepatan rata-rata (m/s) | Status |
| --- | --- | --- | --- | --- |
| 1 | [Isi data] | [Isi data] | [Isi data] | [Berhasil/Jatuh] |
| 2 | [Isi data] | [Isi data] | [Isi data] | [Berhasil/Jatuh] |
| 3 | [Isi data] | [Isi data] | [Isi data] | [Berhasil/Jatuh] |

Kecepatan rata-rata robot dihitung menggunakan persamaan:

$$
v=\frac{s}{t}
$$

Keterangan:

- $v$ : kecepatan rata-rata robot (m/s).
- $s$ : jarak tempuh robot (m).
- $t$ : waktu tempuh robot (s).

Data jarak dan kecepatan tidak dapat ditentukan secara akurat dari CSV yang hanya memuat parameter sudut dan kontrol motor.

## 7. Analisis Kendala dan Evaluasi

### 7.1 Permasalahan Sistem Catu Daya

Pada konfigurasi AMBALANCING MK2, sistem menggunakan satu buck converter MP1584EN untuk menyuplai ESP32 dan motor driver secara bersamaan.

Penggunaan satu regulator menyebabkan bagian logika dan motor bergantung pada jalur tegangan yang sama. Ketika motor membutuhkan arus yang lebih besar, terdapat kemungkinan terjadinya penurunan tegangan yang memengaruhi kestabilan sistem.

Selama pengujian, ditemukan kondisi ketika motor tidak dapat bergerak secara normal menggunakan baterai, tetapi dapat bergerak setelah ESP32 memperoleh suplai melalui USB. Pemeriksaan catu daya juga menunjukkan tegangan sekitar 4 V pada salah satu kondisi pengujian, lebih rendah daripada target suplai 5 V.

Permasalahan tersebut menjadi dasar evaluasi sistem distribusi daya dan pengembangan arsitektur AMBALANCING MK3.

Pada MK3, sistem catu daya menggunakan dua buck converter dengan fungsi yang berbeda:

- LM2596 untuk menyuplai ESP32 dan bagian logika.
- MP1584EN untuk menyuplai motor driver L9110S dan kedua motor DC.

Pemisahan tersebut bertujuan untuk mengurangi pengaruh perubahan beban motor terhadap kestabilan suplai ESP32. Kedua jalur daya tetap menggunakan common ground sebagai referensi tegangan sistem.

### 7.2 Permasalahan Deadzone Motor

Motor DC TT memiliki batas minimum PWM untuk mengatasi gesekan awal dan mulai berputar. Kondisi tersebut menyebabkan motor tidak selalu memberikan respons yang sesuai terhadap keluaran PID yang relatif kecil.

Untuk mengatasi permasalahan tersebut, firmware menerapkan motor deadband compensation sehingga keluaran kendali dapat disesuaikan dengan karakteristik motor.

Namun, kompensasi PWM minimum juga dapat menyebabkan perubahan keluaran motor yang cukup besar ketika robot berada di sekitar setpoint. Oleh karena itu, penyesuaian minimum PWM menjadi bagian penting dalam proses tuning untuk memperoleh respons yang cukup cepat tanpa menghasilkan osilasi berlebihan.

### 7.3 Osilasi dan Saturasi PID

Salah satu kendala utama dalam sistem keseimbangan robot adalah osilasi akibat koreksi motor terhadap perubahan sudut.

Ketika robot mengalami kemiringan, PID controller memberikan perintah kepada motor untuk mengembalikan posisi robot menuju setpoint. Apabila respons motor terlalu agresif, robot dapat mengalami overshoot. Sebaliknya, apabila respons motor terlalu lambat, robot dapat terjatuh sebelum koreksi selesai dilakukan.

Berdasarkan data eksperimen, saturasi PID terjadi pada 9% sampel pengujian kondisi diam dan 15,67% sampel pengujian pemulihan gangguan.

Pada kedua pengujian, terdapat kondisi ketika keluaran PID dan PWM motor telah mencapai batas maksimum sebesar 255, tetapi sudut robot tetap menjauhi setpoint.

Kondisi tersebut menunjukkan bahwa sistem mencapai batas keluaran kendali yang tersedia. Keterbatasan torsi motor, kemampuan motor driver, kondisi catu daya, serta dinamika mekanis robot merupakan beberapa faktor yang dapat memengaruhi kemampuan pemulihan keseimbangan.

Penyesuaian parameter proportional dan derivative dilakukan untuk memperoleh respons koreksi yang lebih sesuai dan mengurangi osilasi.

### 7.4 Pengaruh Mekanis dan Distribusi Massa

Self-balancing robot memiliki karakteristik inverted pendulum yang dipengaruhi oleh posisi pusat gravitasi, distribusi massa, momen inersia, dan kemampuan aktuator.

Distribusi massa yang tidak seimbang dapat menyebabkan robot memiliki kecenderungan bergerak atau terjatuh ke arah tertentu. Selain itu, kemampuan motor dalam mengoreksi kemiringan dipengaruhi oleh massa robot dan beban yang diterima kedua roda.

Kalibrasi upright offset digunakan untuk menentukan titik keseimbangan mekanis robot sehingga setpoint kendali sesuai dengan kondisi fisik sistem.

### 7.5 Evaluasi Logika Firmware

Sistem kendali AMBALANCING MK3 menggunakan sudut kemiringan dan kecepatan sudut sebagai feedback utama. Pendekatan ini memungkinkan robot memberikan koreksi berdasarkan perubahan orientasi tubuh robot.

Namun, sistem belum menggunakan rotary encoder untuk memperoleh feedback kecepatan roda. Akibatnya, firmware tidak dapat mengukur secara langsung kecepatan translasi robot ketika sudutnya telah mendekati setpoint.

Kondisi tersebut dapat menyebabkan robot tetap memiliki momentum gerak meskipun posisi tubuhnya telah mendekati titik keseimbangan.

Pengembangan sistem kendali menggunakan feedback kecepatan roda dan metode Cascade PID dapat menjadi alternatif untuk meningkatkan kestabilan robot ketika bergerak. Metode tersebut merupakan rekomendasi pengembangan dan belum menjadi bagian dari implementasi yang diuji.

### 7.6 Evaluasi Keseluruhan Sistem

| Kendala | Analisis | Solusi atau evaluasi |
| --- | --- | --- |
| Penurunan tegangan suplai | Beban motor berpotensi memengaruhi suplai logika | Pemisahan regulator pada MK3 |
| Motor tidak langsung merespons PWM kecil | Karakteristik deadzone motor TT | Motor deadband compensation |
| Noise sensor IMU | Getaran dan perubahan percepatan robot | Complementary Filter dan Low-Pass Filter |
| Osilasi keseimbangan | Respons koreksi motor belum optimal | Real-time PID tuning |
| Ketidaksesuaian titik tegak | Perbedaan orientasi sensor dan titik keseimbangan mekanis | Kalibrasi upright offset |
| Saturasi keluaran kendali | Keluaran PID mencapai batas PWM maksimum | Evaluasi PID, aktuator, dan catu daya |
| Momentum gerakan robot | Belum terdapat feedback kecepatan roda | Rekomendasi penggunaan encoder dan Cascade PID |

Secara keseluruhan, pengembangan AMBALANCING MK2 menjadi MK3 menghasilkan arsitektur distribusi daya yang lebih terpisah antara bagian logika dan aktuator. Integrasi sistem filtering, PID controller, motor compensation, dan web dashboard memungkinkan proses pengujian serta evaluasi robot dilakukan secara lebih terstruktur berdasarkan data telemetry.

## 8. Kesimpulan dan Video Demonstrasi

### 8.1 Kesimpulan

Berdasarkan implementasi dan hasil pengujian, AMBALANCING MK3 berhasil mengintegrasikan ESP32, sensor MPU6050, motor driver L9110S, dan dua motor DC TT menjadi sistem self-balancing robot dengan mekanisme kendali umpan balik.

Penggunaan Complementary Filter dan Low-Pass Filter menghasilkan estimasi sudut dan kecepatan sudut yang digunakan oleh PID controller untuk menentukan koreksi keseimbangan. Sistem juga dilengkapi dengan wireless joystick controller dan web dashboard yang memungkinkan kalibrasi, monitoring, serta penyesuaian parameter kendali secara real-time.

Pengembangan arsitektur dari MK2 menjadi MK3 dilakukan melalui pemisahan suplai daya logika dan motor menggunakan LM2596 dan MP1584EN untuk mengurangi pengaruh perubahan beban motor terhadap sistem kendali.

Berdasarkan hasil pengujian, robot memperoleh Mean Absolute Error sebesar 2,79° pada kondisi diam dan 3,79° pada kondisi pemulihan gangguan. Persentase sudut yang berada dalam rentang ±5° mencapai 90,33% pada pengujian kondisi diam dan 81,33% pada pengujian pemulihan gangguan.

Robot juga mampu mempertahankan keseimbangan secara mandiri selama beberapa detik dan melakukan pemulihan sudut setelah mengalami gangguan. Meskipun demikian, sistem masih memiliki keterbatasan ketika menghadapi perubahan sudut yang besar dan kondisi saturasi motor.

Dengan demikian, proyek AMBALANCING MK3 telah menunjukkan kemampuan dasar self-balancing robot berbasis sistem embedded, sekaligus menyediakan sistem monitoring dan tuning yang mendukung evaluasi performa secara langsung.

### 8.2 Video Demonstrasi

Video berikut merupakan dokumentasi hasil tuning terbaik AMBALANCING MK3 yang menunjukkan kemampuan robot dalam memberikan koreksi keseimbangan, berdiri secara mandiri, dan melakukan perpindahan pada permukaan datar.

**[Video Demonstrasi AMBALANCING MK3](assets/video_tuning_final.mp4)**

Video tersebut memperlihatkan implementasi sistem kendali keseimbangan secara langsung sebagai hasil integrasi perangkat keras dan firmware AMBALANCING MK3.
