A. Deskripsi Komponen

Proyek ini menggunakan WeMos D1 Mini sebagai mikrokontroler utama. Sensor pertama adalah DHT22 yang berfungsi mengukur suhu dan kelembapan. Sensor kedua adalah flame sensor yang digunakan untuk mendeteksi keberadaan api sebagai sistem peringatan dini. Semua komponen bekerja bersama untuk memberikan pemantauan lingkungan secara real-time.

B. Alur Kerja Sistem IoT

Saat perangkat dinyalakan, WeMos D1 Mini akan terhubung ke jaringan WiFi. Setelah koneksi berhasil, sistem mulai membaca data dari kedua sensor, yaitu suhu dan kelembapan dari DHT22 serta status ada atau tidaknya api dari flame sensor. Data yang terbaca ditampilkan pada Serial Monitor dan dapat dikirimkan ke platform IoT seperti ThingSpeak atau Blynk untuk dipantau dari jarak jauh. Proses ini berjalan secara berulang dalam interval tertentu sehingga pengguna dapat memantau kondisi lingkungan secara real-time.
