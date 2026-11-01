# Diagnostik akuisisi FDC2214 Smart Insole

Paket pendamping Bab 7 untuk pembacaan dua FDC2214 pada satu insole (8 kanal). Firmware diagnostik mengirim data lewat USB serial.

- `main/fdc2214_test.c` memuat pengaturan kode arus, waktu konversi, waktu stabilisasi, dan konversi kontinu atau bergantian. Grafik memakai alamat I2C dan kanal fisik. Cocokkan kanal dengan label fisik pada PCB saat menyebut lokasi sensor.
- `main/i2c_scanner.c` memeriksa respons alamat perangkat pada bus.
- `sensor_live_plot.py` menampilkan raw counts dan hasil median 3 + EMA. `sensor_baseline.py` menyediakan baseline tanpa beban untuk tampilan relatif. Nilai relatif ini tidak menyatakan tekanan dalam satuan fisik.

## Menjalankan pengujian

Ekstrak ZIP. Buka ESP-IDF PowerShell di folder ini dan gunakan ESP32 sebagai target. Python untuk grafik memerlukan Tkinter dan `pyserial` (`python -m pip install pyserial`).

Contoh untuk insole kanan COM3. Untuk kiri, ganti RIGHT menjadi LEFT pada
kedua command build. Ganti COM3 sesuai Device Manager.

A. Tanpa on/off
idf.py -B build-continuous -D INSOLE_SIDE=RIGHT -D FDC2214_TEST=ON -D FDC_ISOLATED_SCAN=OFF -D FDC_DEFAULT_DRIVE=ON -D FDC_IDLE_TUNING=OFF -D FDC_FAST_UART=ON -D FDC_TARGET_HZ=50 -D FDC_I2C_HZ=400000 -D FDC_RCOUNT=2304 -D FDC_SETTLECOUNT=2048 -D FDC_READ_POLL_MS=1 build
idf.py -B build-continuous -p COM3 flash
python .\sensor_live_plot.py --port COM3 --baud 921600

B. Dengan on/off (tutup grafik A dulu)
idf.py -B build-isolated -D INSOLE_SIDE=RIGHT -D FDC2214_TEST=ON -D FDC_ISOLATED_SCAN=ON -D FDC_DEFAULT_DRIVE=ON -D FDC_IDLE_TUNING=OFF -D FDC_FAST_UART=ON -D FDC_TARGET_HZ=50 -D FDC_I2C_HZ=400000 -D FDC_RCOUNT=2304 -D FDC_SETTLECOUNT=2048 -D FDC_READ_POLL_MS=1 build
idf.py -B build-isolated -p COM3 flash
python .\sensor_live_plot.py --port COM3 --baud 921600

Untuk masing-masing mode, aktifkan Tampilkan filter agar raw dan hasil
filter terlihat pada grafik yang sama. Matikan untuk melihat raw saja.
Biarkan Grafik perubahan (%) nonaktif agar satuannya tetap counts.
Profil kompensasi periodik sengaja tidak disertakan. Tidak perlu kalibrasi fase.

Gunakan papan, kanal, daya, posisi kabel, dan urutan tekan-lepas yang sama.
Uji idle dan tekan-lepas pada kedua mode. Bandingkan besarnya perubahan
counts pada skala Y yang sama karena grafik melakukan autoscale.
Catat warning amplitudo dan laju aktual dari timestamp. 50 Hz adalah target.
Jika mau menguji arus tuning, ulangi A dan B dengan FDC_DEFAULT_DRIVE=OFF
pada kedua mode. Jangan membandingkan default di A dengan tuning di B.

Flash diagnostik mengganti firmware BLE/UDP. Setelah selesai, flash kembali
firmware produksi yang sesuai dengan insole. Paket hanya untuk grafik serial.

## Scanner I2C (opsional)

```powershell
idf.py -B build-scanner -D I2C_SCANNER_TEST=ON build
idf.py -B build-scanner -p COM3 flash monitor
```

## Dokumentasi Bab 7

Catat papan, kanal, kode arus, laju aktual, dan kondisi pengujian. Ambil grafik raw dan hasil filter pada dua mode. Simpan log atau grafik hasil pengujian dan jelaskan pekerjaan yang benar-benar dilakukan, termasuk jika menggunakan source bersama dari tim.

Untuk unggah ke GitHub, ekstrak ZIP dan masukkan isi folder sebagai source repository. Sertakan README dan `.gitignore`. Jangan tambahkan hasil build atau rekaman mentah.
