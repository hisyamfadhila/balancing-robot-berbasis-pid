# Balancing Robot Berbasis PID

Proyek ini adalah program Arduino untuk robot keseimbangan dua roda yang menggunakan sensor MPU6050 dan kontrol PID. Robot membaca sudut kemiringan dari sensor, menghitung koreksi menggunakan PID, lalu menggerakkan motor agar robot dapat kembali ke posisi seimbang.

## Tujuan Proyek

Tujuan dari proyek ini adalah membuat robot balancing sederhana yang mampu berdiri dan mempertahankan keseimbangan menggunakan metode kontrol PID.

## Komponen yang Digunakan

- Mikrokontroler berbasis Arduino/ESP32
- Sensor MPU6050
- Driver motor
- 2 motor DC
- Rangka robot balancing dua roda
- Baterai
- Kabel jumper

## Library yang Dibutuhkan

Program menggunakan beberapa library berikut:

- `Wire.h`
- `Adafruit_MPU6050.h`
- `Adafruit_Sensor.h`
- `PID_v1.h`
- `LMotorController.h`

Pastikan semua library sudah terpasang di Arduino IDE sebelum melakukan upload program.

## Konfigurasi PID

Nilai PID yang digunakan pada program:

```cpp
Kp = 60
Ki = 270
Kd = 2.2
```

Setpoint awal robot:

```cpp
originalSetpoint = 172.50
```

Nilai tersebut masih dapat disesuaikan kembali sesuai kondisi mekanik robot, berat rangka, posisi sensor, kekuatan motor, dan tegangan baterai.

## Pin Motor

Konfigurasi pin motor pada program:

| Pin | Fungsi |
| --- | --- |
| 18 | ENA |
| 5 | IN1 |
| 17 | IN2 |
| 2 | ENB |
| 16 | IN3 |
| 4 | IN4 |

## Cara Kerja Program

1. Program menginisialisasi sensor MPU6050.
2. Sensor membaca nilai percepatan pada sumbu X dan Y.
3. Sudut kemiringan robot dihitung menggunakan fungsi `atan2()`.
4. Nilai sudut dijadikan input untuk kontrol PID.
5. Output PID digunakan untuk mengatur arah dan kecepatan motor.
6. Motor bergerak untuk mengoreksi kemiringan robot agar tetap seimbang.

## Cara Upload Program

1. Buka file `program.ino` menggunakan Arduino IDE.
2. Pilih board yang sesuai dengan mikrokontroler yang digunakan.
3. Pilih port yang terhubung ke board.
4. Pastikan semua library sudah terinstall.
5. Klik tombol Upload.
6. Setelah upload selesai, buka Serial Monitor dengan baud rate `115200` untuk melihat nilai sudut dan output PID.

## Hasil Pengujian

Berdasarkan hasil pengujian, robot sudah mampu berdiri dan mempertahankan keseimbangan dalam waktu yang cukup lama. Namun, robot masih dapat terjatuh setelah beberapa waktu karena nilai tuning PID belum sepenuhnya sesuai dengan karakteristik mekanik robot.

## Kesimpulan

Robot balancing berbasis PID ini berhasil menunjukkan prinsip kerja sistem kontrol keseimbangan. Sensor MPU6050 dapat membaca kemiringan robot, kemudian kontrol PID mengatur motor untuk menjaga posisi robot agar tetap tegak. Robot dapat berdiri cukup lama, tetapi kestabilannya masih belum sempurna karena tuning PID masih kurang pas. Untuk mendapatkan hasil yang lebih stabil, nilai `Kp`, `Ki`, dan `Kd` perlu disetel kembali secara bertahap sampai respons robot menjadi lebih halus dan tidak mudah jatuh.

## Saran Pengembangan

- Melakukan tuning PID secara bertahap.
- Memastikan posisi sensor MPU6050 terpasang kuat dan sejajar dengan rangka robot.
- Menggunakan baterai dengan tegangan yang stabil.
- Menyeimbangkan distribusi berat pada rangka robot.
- Mengurangi getaran mekanik pada motor dan roda.
