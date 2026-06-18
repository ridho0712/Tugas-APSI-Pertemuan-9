# Tugas Pertemuan 9

1. Activity Diagram (Alur Logika Transaksi)
Diagram ini berfokus pada langkah-langkah berurutan dan titik keputusan (decision nodes) dari sudut pandang alur pemenuhan pesanan (order fulfillment).

# Alur Pembayaran: Dimulai dari pelanggan checkout. Sistem langsung menahan stok selama 30 menit. Terdapat percabangan (simbol belah ketupat):
  -Jika Gagal/Expired: Stok dikembalikan (release), status menjadi "Dibatalkan", dan notifikasi dikirim. Proses selesai.
  -Jika Berhasil: Stok dipotong permanen, status berubah menjadi "Siap Dikemas", dan masuk ke antrean staf gudang.

# Alur Pengemasan & Batas Waktu Operasional: Staf gudang memproses pesanan dan mencetak label. Di sini terdapat logika operasional penting:
  -Jika diproses sebelum/tepat pukul 15:00: Staf langsung menekan tombol Request Pickup ke kurir hari itu juga.
  -Jika diproses lewat pukul 15:00: Pesanan dimasukkan ke antrean pengiriman untuk hari berikutnya.

# Alur Logistik: Kurir merespons permintaan penjemputan, menghasilkan nomor resi, yang kemudian diteruskan ke pelanggan dalam bentuk tautan pelacakan (tracking link).

2. BPMN Diagram (Pemodelan Proses Bisnis)
Business Process Model and Notation (BPMN) ini mirip dengan Activity Diagram, tetapi memberikan konteks yang jauh lebih spesifik terkait perpindahan tanggung jawab antar entitas dan pertukaran pesan antar sistem (swimlanes/pools).

# Pembagian Jalur (Lanes): Terbagi jelas antara Pelanggan, Sistem OMS (hijau), Payment Gateway (kuning), Staf Gudang (merah), dan Sistem Logistik (pink).

# Peristiwa (Events) dan Komunikasi:
  -Terlihat jelas bahwa Payment Gateway mengirimkan Webhook ("Payment Success" atau "Payment Failed") ke Sistem OMS. Ini adalah representasi teknis dari integrasi API real-time.
  -Terlihat bahwa ada komunikasi data keluar dari Sistem OMS ("Kirim Request ke Logistik") menuju Sistem Logistik.
  -Sistem logistik merespons dengan proses internal mereka (Terima & Konfirmasi -> Pickup -> Generate Resi -> Kirim Resi ke OMS).

# Diagram ini sangat berguna bagi para developer (Software Engineer) karena menunjukkan di mana tepatnya integrasi API pihak ketiga (Gateway dan Logistik) terjadi.

3. ERD (Entity Relationship Diagram)
Diagram ini merepresentasikan struktur database (basis data) di balik layar yang menyimpan seluruh informasi dari sistem OMS ini.

  -Entitas Utama (Tabel): Terdapat 10 tabel utama (Pelanggan, Pesanan, Detail_Pesanan, Produk, Stok, Transaksi_Pembayaran, Label_Pengiriman, Pickup_Request, User, Audit_Log).
  -Kunci Utama (Primary Key): Hampir semua tabel menggunakan tipe data UUID (Universally Unique Identifier) sebagai kunci utamanya (seperti customer_id, order_id). Ini menunjukkan praktik keamanan dan skalabilitas database modern yang baik.
  -Keamanan Data (<<encrypted>>): Terlihat bahwa data sensitif pelanggan seperti no_telepon, alamat, dan shipping_address memiliki penanda encrypted. Ini sangat selaras dengan Kebutuhan Non-Fungsional (Keamanan Data Pribadi) yang dirancang di awal.

# Relasi Data:
  -Satu Pelanggan dapat membuat banyak Pesanan (1 to Many).
  -Satu Pesanan dipecah menjadi banyak Detail_Pesanan untuk mengetahui barang apa saja yang dibeli.
  -Setiap Produk terhubung 1-to-1 dengan tabel Stok, memisahkan master data barang dari data ketersediaan barang yang sering berubah secara real-time.
  -Adanya tabel Audit_Log yang mencatat segala aktivitas CRUD (Create, Read, Update, Delete) dari User (Admin/Staf) untuk keperluan pelacakan keamanan sistem.

4. Use Case Diagram (Interaksi Aktor dengan Sistem)
Diagram ini menggambarkan "siapa bisa melakukan apa" di dalam Sistem Otomatisasi Manajemen Pesanan (OMS). Terdapat batasan sistem (kotak persegi panjang) yang memisahkan aktor di luar sistem dengan fitur di dalam sistem.

# Aktor Manusia:
  -Pelanggan: Memiliki akses untuk membuat pesanan, melakukan pembayaran, dan melacak status pesanannya.
  -Staf Gudang: Berinteraksi dengan sistem operasional untuk melihat pesanan yang siap dikemas, mencetak label, memindai (scan) barcode, dan meminta (request) penjemputan ke kurir.
  -Admin Keuangan & Administrator Sistem: Memiliki fungsi manajerial dan pemantauan, seperti melihat laporan rekonsiliasi, mengelola master data, hak akses, dan memonitor kinerja sistem.

# Aktor Sistem Eksternal:
  -Sistem Payment Gateway: Bertugas mengirimkan konfirmasi ke dalam sistem OMS apakah pembayaran berhasil atau gagal.
  -Sistem Logistik/Kurir: Bertugas mengirimkan nomor resi kembali ke dalam sistem OMS.

# Relasi Khusus (<<include>> dan <<extend>>):
  -Saat pelanggan Buat Pesanan, sistem secara otomatis memanggil fungsi Kelola Stok untuk menahan (booking) stok (<<include>>).
  -Fungsi Kelola Stok juga otomatis dipicu saat pembayaran berhasil (potong stok) atau gagal (release stok).
  -Fungsi Lacak Status Pesanan dapat diperluas (<<extend>>) dengan memunculkan notifikasi status kepada pelanggan.
