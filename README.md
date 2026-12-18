# FSM Simulator

Aplikasi web interaktif untuk mensimulasikan **DFA**, **NFA**, dan **ε-NFA** langkah demi langkah, langsung di browser tanpa instalasi dan tanpa proses build.

Dibuat sebagai tugas project mata kuliah **Teori Bahasa dan Otomata**.

**Demo online:** `https://USERNAME.github.io/fsm-simulator/` atau `https://NAMA-PROYEK.vercel.app`

## Fitur

### Fitur wajib
1. **Panel input definisi mesin**: himpunan state, state awal, state akhir, himpunan input, dan transisi, lengkap dengan validasi kesalahan berbahasa Indonesia.
2. **Diagram graf interaktif**: lingkaran untuk state, lingkaran ganda untuk state akhir, panah masuk untuk state awal, panah transisi berlabel simbol. Self-loop dan transisi dua arah otomatis dilengkungkan agar tidak bertumpuk.
3. **Simulator string**:
   - Tombol **Start / Reset**, **Step Forward**, **Step Backward**, dan **Run All**
   - State aktif disorot kuning saat berjalan
   - Di akhir string, status **ACCEPTED** (hijau) atau **REJECTED** (merah)

### Fitur tambahan
- Dukungan **ε-transisi** (ditulis `$`)
- Sorotan **panah transisi** yang baru dilalui
- **Deteksi otomatis tipe mesin** (DFA, DFA parsial, NFA, ε-NFA) beserta alasannya
- **Jejak eksekusi** yang bisa diklik untuk melompat ke langkah tertentu
- **Putar Otomatis / Jeda** dengan pilihan kecepatan
- **Uji massal**: menguji banyak string sekaligus dalam satu tabel hasil
- **Drag node**, **zoom**, **pan**, **Pas Layar**, dan **Auto-Layout**
- **Ekspor diagram** ke SVG dan PNG
- **Mode terang / gelap** (tersimpan di browser)

## Format input

| Kolom | Contoh | Keterangan |
|---|---|---|
| Himpunan state (Q) | `q0,q1,q2` | dipisah koma atau spasi |
| State awal (q0) | `q0` | harus anggota Q |
| State akhir (F) | `q2` | boleh lebih dari satu |
| Himpunan input (Σ) | `a,b` | jangan masukkan `$` |
| Transisi (δ) | `q0:a>q0,q1` | satu transisi per baris |

Aturan transisi:
- Format: `stateAsal:simbol>tujuan1,tujuan2`
- Gunakan `$` untuk ε (string kosong), contoh `q0:$>q1`
- Format alternatif `q0,a -> q1` juga diterima
- Baris yang diawali `#` diabaikan

Contoh NFA (string berakhiran `ab`):

```
Q  = q0,q1,q2
q0 = q0
F  = q2
Σ  = a,b

q0:a>q0,q1
q0:b>q0
q1:b>q2
```

## Cara menggunakan
1. Pilih contoh bawaan atau isi definisi mesin, lalu klik **Buat diagram**.
2. Ketik string uji, lalu klik **Start / Reset**.
3. Jalankan dengan **Step Forward**, **Step Backward**, **Run All**, atau **Putar Otomatis**.
4. Baca status **ACCEPTED** atau **REJECTED** di bawah pita input.

## Menjalankan secara lokal
Tidak perlu instalasi. Buka `index.html` langsung di browser.

Jika ingin lewat server lokal:

```bash
npx serve .
```

## Struktur proyek

```
.
├── index.html     # seluruh aplikasi (HTML + CSS + JavaScript)
├── README.md
└── screenshot/    # tangkapan layar aplikasi
    ├── 1.png
    ├── 2.png
    ├── 3.png
    ├── 4.png
    └── 5.png
```

## Teknologi
HTML, CSS, dan JavaScript murni. Diagram digambar dengan SVG. Tanpa framework dan tanpa dependensi.

## Screenshot

### Desktop
![Desktop](./screenshot/1.png)

### Mobile
![Mobile](./screenshot/2.png)
![Mobile](./screenshot/3.png)
![Mobile](./screenshot/4.png)

### Mobile (Long Screenshot)
![Mobile](./screenshot/5.png)

## Kredit
Terinspirasi dari [FSM Simulator](https://ivanzuzak.info/noam/webapps/fsm_simulator/) oleh Ivan Zuzak dan Vedrana Jankovic, bagian dari proyek [noam](https://github.com/izuzak/noam) (Apache License 2.0). Format penulisan transisi (`stateA:simbol>stateB`, `$` untuk ε) mengikuti aplikasi tersebut.

Seluruh kode di repositori ini ditulis ulang dari awal dengan antarmuka berbahasa Indonesia.

## Pembuat
Ahmad Faizal Bahri, 2495114009, Teknik Informatika 5A. Mata Kuliah Teori Bahasa dan Otomata.
