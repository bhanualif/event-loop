# 🧩 Tugas 1 — Event Loop Order

## 📘 Deskripsi
Tugas ini meminta kita untuk membuat fungsi `orderLogs(logger)` yang memanggil `logger` sebanyak tiga kali dengan urutan output **"A,C,B"**.  
Kita harus menggunakan `setTimeout(0)` untuk menunda pemanggilan log `B`, agar urutannya menunjukkan cara kerja **Event Loop (macro task & micro task)** di JavaScript.

---

## 💻 Kode Lengkap
```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Tugas 1 — Event Loop Order</title>
</head>
<body>
  <script>
    // ===== Tugas 1 — Event Loop Order =====
    // Buat fungsi orderLogs(logger) yang memanggil logger sebanyak tiga kali
    // sehingga output akhirnya menjadi string "A,C,B"
    // Gunakan setTimeout (0 ms) untuk menunda B.

    function orderLogs(logger){
      // 1. Jalankan log 'A' terlebih dahulu secara sinkron
      logger('A');

      // 2. Gunakan setTimeout untuk menunda eksekusi 'B'
      // setTimeout dengan delay 0 akan dieksekusi setelah semua kode sinkron selesai
      setTimeout(() => logger('B'), 0);

      // 3. Jalankan log 'C' secara sinkron (langsung setelah 'A')
      logger('C');
    }

    // ====== Test Harness (JANGAN DIUBAH) ======
    const logs = [];
    const logger = (msg) => logs.push(msg);

    orderLogs(logger);

    // Tunggu sedikit biar setTimeout jalan
    setTimeout(() => {
      console.log(logs.join(',')); // harusnya output: "A,C,B"
    }, 10);
  </script>
</body>
</html>

🧠 Penjelasan
Urutan Eksekusi:

logger('A')

Dipanggil secara sinkron → langsung muncul pertama.

setTimeout(..., 0)

Menjadikan logger('B') sebagai macro task di event loop.

Walaupun 0 ms, tetap tidak langsung dieksekusi, tapi menunggu stack kosong.

logger('C')

Masih sinkron, dijalankan langsung setelah A.

Setelah semua kode sinkron selesai, event loop memproses task queue (macro task), baru logger('B') dijalankan.

🔄 Ilustrasi Event Loop
Urutan	Jenis Task	Kode yang Jalan	Waktu Eksekusi
1	Sinkron	logger('A')	Langsung
2	Sinkron	logger('C')	Langsung
3	Asinkron (Macro Task)	logger('B') (dari setTimeout)	Setelah stack kosong

Output akhir:

A,C,B
