<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Kepanjangan Dari MCB?", "id": "Miniature Circuit Breaker." },
  { "en": "Apa Fungsi Utama MCB?", "id": "Melindungi Rangkaian Listrik Dari Arus Berlebih." },
  { "en": "MCB Melindungi Dari Apa Saja?", "id": "Beban Lebih Dan Hubung Singkat." },
  { "en": "Apa Itu Beban Lebih (Overload)?", "id": "Arus Melebihi Batas Normal Terlalu Lama." },
  { "en": "Apa Itu Hubung Singkat (Short Circuit)?", "id": "Kontak Langsung Antara Fasa Dan Netral." },
  { "en": "Apa Komponen Utama Proteksi Beban Lebih?", "id": "Strip Bimetal (Thermal Trip)." },
  { "en": "Apa Komponen Utama Proteksi Hubung Singkat?", "id": "Koil Magnetik Atau Solenoid (Magnetic Trip)." },
  { "en": "Bagaimana Prinsip Kerja Bimetal?", "id": "Melengkung Saat Panas Akibat Arus Berlebih." },
  { "en": "Bagaimana Prinsip Kerja Koil Magnetik?", "id": "Menciptakan Medan Magnet Kuat Saat Hubung Singkat." },
  { "en": "Apa Yang Terjadi Saat MCB Trip?", "id": "MCB Memutuskan Aliran Arus Listrik." },
  { "en": "Bagaimana Cara Mereset MCB?", "id": "Naikkan Kembali Tuas Operasi Ke Posisi On." },
  { "en": "Apa Itu Tuas Operasi?", "id": "Saklar Untuk Menghidupkan Dan Mematikan MCB." },
  { "en": "Apa Warna Indikator Posisi On?", "id": "Biasanya Berwarna Merah." },
  { "en": "Apa Warna Indikator Posisi Off?", "id": "Biasanya Berwarna Hijau." },
  { "en": "Apa Itu Rating Arus (In)?", "id": "Arus Maksimal Yang Dapat Dilewatkan Terus Menerus." },
  { "en": "Apa Satuan Rating Arus MCB?", "id": "Ampere (A)." },
  { "en": "Contoh Rating Arus MCB Rumah?", "id": "2A 4A 6A 10A." },
  { "en": "Apa Itu Rating Tegangan (Un)?", "id": "Tegangan Maksimal Di Mana MCB Bekerja." },
  { "en": "Apa Satuan Rating Tegangan?", "id": "Volt (V)." },
  { "en": "Apa Itu Kapasitas Pemutusan (Breaking Capacity)?", "id": "Arus Hubung Singkat Maksimal Yang Dapat Diputus." },
  { "en": "Apa Satuan Kapasitas Pemutusan?", "id": "Kiloampere (kA)." },
  { "en": "Mengapa Kapasitas Pemutusan Penting?", "id": "Untuk Keamanan Agar MCB Tidak Meledak." },
  { "en": "Apa Itu Terminal MCB?", "id": "Tempat Menghubungkan Kabel Listrik." },
  { "en": "Ada Berapa Terminal Pada MCB Satu Kutub?", "id": "Dua Terminal (Masuk Dan Keluar)." },
  { "en": "Apa Itu Busbar Sisir?", "id": "Penghubung Untuk Memparalelkan Beberapa MCB." },
  { "en": "Apa Itu Ruang Pemadam Busur Api?", "id": "Bagian Untuk Memadamkan Percikan Api." },
  { "en": "Mengapa Busur Api Harus Dipadamkan?", "id": "Mencegah Kebakaran Dan Kerusakan Kontak." },
  { "en": "Apa Itu Kutub (Pole) MCB?", "id": "Jumlah Rangkaian Yang Dapat Diproteksi." },
  { "en": "Apa Itu MCB Satu Kutub (1P)?", "id": "Melindungi Satu Kabel Fasa." },
  { "en": "Di Mana MCB 1P Digunakan?", "id": "Untuk Rangkaian Lampu Dan Stop Kontak." },
  { "en": "Apa Itu MCB Dua Kutub (2P)?", "id": "Memutuskan Fasa Dan Netral Bersamaan." },
  { "en": "Di Mana MCB 2P Digunakan?", "id": "Untuk Beban Fasa Tunggal Yang Memerlukan Isolasi." },
  { "en": "Apa Itu MCB Tiga Kutub (3P)?", "id": "Melindungi Tiga Kabel Fasa." },
  { "en": "Di Mana MCB 3P Digunakan?", "id": "Untuk Motor Listrik Tiga Fasa." },
  { "en": "Apa Itu MCB Empat Kutub (4P)?", "id": "Memutuskan Tiga Fasa Dan Netral." },
  { "en": "Apa Beda MCB Dan Saklar Biasa?", "id": "MCB Memiliki Fitur Proteksi Otomatis." },
  { "en": "Apa Beda MCB Dan Sekering (Fuse)?", "id": "MCB Dapat Direset Sekering Harus Diganti." },
  { "en": "Manakah Yang Lebih Cepat Merespon Hubung Singkat?", "id": "MCB Merespon Jauh Lebih Cepat." },
  { "en": "Manakah Yang Lebih Mahal?", "id": "MCB Memiliki Biaya Awal Lebih Mahal." },
  { "en": "Manakah Yang Lebih Praktis?", "id": "MCB Lebih Praktis Untuk Digunakan Kembali." },
  { "en": "Apa Itu Kurva Karakteristik MCB?", "id": "Grafik Hubungan Arus Dan Waktu Trip." },
  { "en": "Ada Berapa Jenis Kurva MCB?", "id": "Tipe B Tipe C Dan Tipe D." },
  { "en": "Apa Karakteristik Kurva Tipe B?", "id": "Trip Magnetik Tiga Hingga Lima Kali In." },
  { "en": "Untuk Apa MCB Tipe B Digunakan?", "id": "Beban Resistif Seperti Pemanas Dan Lampu." },
  { "en": "Apa Karakteristik Kurva Tipe C?", "id": "Trip Magnetik Lima Hingga Sepuluh Kali In." },
  { "en": "Untuk Apa MCB Tipe C Digunakan?", "id": "Beban Induktif Ringan Seperti Pompa Air." },
  { "en": "Apa Karakteristik Kurva Tipe D?", "id": "Trip Magnetik Sepuluh Hingga Dua Puluh Kali In." },
  { "en": "Untuk Apa MCB Tipe D Digunakan?", "id": "Beban Induktif Berat Seperti Mesin Las." },
  { "en": "Bagaimana Cara Memilih Rating Arus MCB?", "id": "Harus Sedikit Di Atas Arus Beban Penuh." },
  { "en": "Apa Yang Terjadi Jika Rating MCB Terlalu Kecil?", "id": "MCB Akan Sering Trip Tanpa Sebab." },
  { "en": "Apa Yang Terjadi Jika Rating MCB Terlalu Besar?", "id": "Kabel Bisa Terbakar Sebelum MCB Trip." },
  { "en": "Apakah MCB Perlu Perawatan?", "id": "Hampir Bebas Perawatan Tetapi Perlu Diuji." },
  { "en": "Bagaimana Cara Menguji MCB?", "id": "Dengan Menekan Tombol Test Jika Ada." },
  { "en": "Apa Itu Standar IEC 60898-1?", "id": "Standar Internasional Untuk MCB Rumah Tangga." },
  { "en": "Apa Itu Standar SNI?", "id": "Standar Nasional Indonesia." },
  { "en": "Mengapa Harus Menggunakan MCB Ber-SNI?", "id": "Untuk Menjamin Keamanan Dan Kualitas Produk." },
  { "en": "Di Mana MCB Biasanya Dipasang?", "id": "Di Dalam Panel Listrik Atau Box MCB." },
  { "en": "Apa Itu Rel DIN?", "id": "Rel Logam Standar Untuk Memasang MCB." },
  { "en": "Apakah MCB Boleh Dipasang Terbalik?", "id": "Tidak Boleh Arah Aliran Harus Sesuai." },
  { "en": "Apa Tanda Arah Aliran Pada MCB?", "id": "Biasanya Ada Tanda 'Line' Dan 'Load'." },
  { "en": "Apa Arti 'Line'?", "id": "Terminal Untuk Kabel Masukan Dari Sumber." },
  { "en": "Apa Arti 'Load'?", "id": "Terminal Untuk Kabel Keluaran Menuju Beban." },
  { "en": "Berapa Lama Umur Pakai MCB?", "id": "Bisa Bertahan Puluhan Tahun Jika Normal." },
  { "en": "Apa Yang Bisa Merusak MCB?", "id": "Sering Trip Akibat Hubung Singkat." },
  { "en": "Apakah MCB Melindungi Dari Sengatan Listrik?", "id": "Tidak Itu Fungsi ELCB Atau RCCB." },
  { "en": "Apa Itu Kelas Energi MCB?", "id": "Menunjukkan Batasan Energi Yang Dilewatkan." },
  { "en": "Kelas Energi Mana Yang Terbaik?", "id": "Kelas 3 Adalah Yang Paling Baik." },
  { "en": "Mengapa Pembatasan Energi Penting?", "id": "Mengurangi Kerusakan Pada Peralatan Saat Hubung Singkat." },
  { "en": "Apakah Posisi Pemasangan MCB Penting?", "id": "Ya Harus Dipasang Secara Vertikal." },
  { "en": "Apa Material Casing MCB?", "id": "Bahan Thermoplastik Yang Tahan Panas." },
  { "en": "Apakah MCB Tahan Air?", "id": "Tidak Harus Dipasang Di Tempat Kering." },
  { "en": "Bagaimana Cara Mengganti MCB?", "id": "Matikan Sumber Listrik Utama Terlebih Dahulu." },
  { "en": "Apa Itu Diskriminasi Atau Selektivitas?", "id": "Hanya MCB Terdekat Gangguan Yang Trip." },
  { "en": "Mengapa Selektivitas Penting?", "id": "Agar Gangguan Satu Rangkaian Tidak Memadamkan Semua." },
  { "en": "Bagaimana Mencapai Selektivitas?", "id": "Menggunakan Rating MCB Yang Berbeda Tingkat." },
  { "en": "Apa Itu MCB DC?", "id": "MCB Khusus Untuk Rangkaian Arus Searah." },
  { "en": "Apa Beda MCB AC Dan DC?", "id": "MCB DC Lebih Sulit Memadamkan Busur Api." },
  { "en": "Di Mana MCB DC Digunakan?", "id": "Pada Sistem Panel Surya Dan Baterai." },
  { "en": "Bolehkah MCB AC Dipakai Untuk DC?", "id": "Tidak Direkomendasikan Karena Tidak Aman." },
  { "en": "Apa Simbol Skematik Untuk MCB?", "id": "Persegi Panjang Dengan Garis Diagonal." },
  { "en": "Apa Simbol Untuk Proteksi Termal?", "id": "Setengah Lingkaran Terbuka." },
  { "en": "Apa Simbol Untuk Proteksi Magnetik?", "id": "Setengah Kotak." },
  { "en": "Apa Itu Suhu Operasi Ambien?", "id": "Suhu Lingkungan Sekitar MCB." },
  { "en": "Bagaimana Suhu Mempengaruhi Kinerja MCB?", "id": "Suhu Tinggi Dapat Membuat MCB Cepat Trip." },
  { "en": "Apa Itu Derating Akibat Suhu?", "id": "Penyesuaian Rating Arus Akibat Suhu Tinggi." },
  { "en": "Bagaimana Ketinggian Mempengaruhi MCB?", "id": "Udara Tipis Mengurangi Kemampuan Pendinginan." },
  { "en": "Apa Itu Kontak MCB?", "id": "Bagian Yang Membuka Dan Menutup Rangkaian." },
  { "en": "Apa Material Kontak MCB?", "id": "Paduan Perak Untuk Konduktivitas Baik." },
  { "en": "Mengapa Kontak Harus Tahan Aus?", "id": "Karena Sering Terkena Busur Api." },
  { "en": "Apa Itu Mekanisme Trip-Free?", "id": "MCB Tetap Trip Meskipun Tuas Ditahan." },
  { "en": "Mengapa Mekanisme Trip-Free Penting?", "id": "Untuk Menjamin Keamanan Operasi." },
  { "en": "Apa Itu Arus Let-Through?", "id": "Energi Yang Lewat Sebelum Arus Diputus." },
  { "en": "Siapa Yang Boleh Memasang MCB?", "id": "Instalatir Listrik Yang Berkompeten." },
  { "en": "Apa Alat Untuk Mengencangkan Terminal MCB?", "id": "Obeng Dengan Torsi Yang Sesuai." },
  { "en": "Mengapa Terminal Harus Kencang?", "id": "Terminal Longgar Menyebabkan Panas Dan Terbakar." },
  { "en": "Bisakah MCB Diperbaiki?", "id": "Tidak MCB Adalah Unit Tertutup." },
  { "en": "Apa Yang Harus Dilakukan Jika MCB Rusak?", "id": "Harus Diganti Dengan Yang Baru." },
  { "en": "Apa Kepanjangan MCCB?", "id": "Moulded Case Circuit Breaker." },
  { "en": "Apa Beda Utama MCB Dan MCCB?", "id": "MCCB Untuk Arus Lebih Besar Dan Bisa Diatur." },
  { "en": "Apa Kepanjangan ELCB?", "id": "Earth Leakage Circuit Breaker." },
  { "en": "Apa Fungsi Utama ELCB?", "id": "Melindungi Manusia Dari Sengatan Listrik." },
  { "en": "Apa Kepanjangan RCCB?", "id": "Residual Current Circuit Breaker." },
  { "en": "Apakah RCCB Sama Dengan ELCB?", "id": "RCCB Adalah Tipe ELCB Yang Lebih Baru." },
  { "en": "Apakah RCCB Punya Proteksi Beban Lebih?", "id": "Tidak Harus Dipasang Bersama MCB." },
  { "en": "Apa Kepanjangan RCBO?", "id": "Residual Current Breaker With Overcurrent Protection." },
  { "en": "Apa Fungsi RCBO?", "id": "Gabungan Fungsi MCB Dan RCCB." },
  { "en": "Manakah Yang Paling Lengkap Proteksinya?", "id": "RCBO." },
  { "en": "Arus Inrush Apa Yang Ditangani Kurva B?", "id": "Arus Inrush Sangat Rendah Atau Tidak Ada." },
  { "en": "Arus Inrush Apa Yang Ditangani Kurva C?", "id": "Arus Inrush Sedang Dari Motor Kecil." },
  { "en": "Arus Inrush Apa Yang Ditangani Kurva D?", "id": "Arus Inrush Sangat Tinggi Dari Trafo." },
  { "en": "Kurva Mana Yang Paling Umum Untuk Rumah?", "id": "Kurva Tipe C." },
  { "en": "Apa Arti Angka 4500 Pada MCB?", "id": "Kapasitas Pemutusan 4500 Ampere Atau 4.5 kA." },
  { "en": "Apa Arti Angka 6000 Pada MCB?", "id": "Kapasitas Pemutusan 6000 Ampere Atau 6 kA." },
  { "en": "Kapasitas Pemutusan Mana Yang Umum Untuk Rumah?", "id": "4.5 kA Atau 6 kA." },
  { "en": "Di Mana MCB Dengan Kapasitas Pemutusan 10 kA Digunakan?", "id": "Pada Aplikasi Industri Dan Komersial." },
  { "en": "Apa Arti Icn Pada MCB?", "id": "Kapasitas Pemutusan Nominal Sesuai IEC 60898." },
  { "en": "Apa Arti Icu Pada MCB?", "id": "Kapasitas Pemutusan Ultimit Sesuai IEC 60947-2." },
  { "en": "Manakah Yang Ratingnya Lebih Tinggi Icn Atau Icu?", "id": "Icu Biasanya Memiliki Rating Lebih Tinggi." },
  { "en": "Standar Mana Yang Untuk Aplikasi Industri?", "id": "IEC 60947-2." },
  { "en": "Apa Itu Tombol Tes Pada MCB?", "id": "Untuk Memverifikasi Fungsi Mekanisme Trip." },
  { "en": "Seberapa Sering Tombol Tes Harus Ditekan?", "id": "Dianjurkan Setiap Enam Bulan Sekali." },
  { "en": "Apa Yang Terjadi Jika Tombol Tes Ditekan?", "id": "MCB Seharusnya Langsung Trip Ke Posisi Off." },
  { "en": "Berapa Lebar Standar Satu Kutub MCB?", "id": "Sekitar 18 Milimeter Di Rel DIN." },
  { "en": "Apa Arti 1 Modul Pada Panel Listrik?", "id": "Lebar Standar Untuk Satu Kutub MCB." },
  { "en": "Mengapa Ukuran Kabel Harus Sesuai Rating MCB?", "id": "Agar Kabel Tidak Meleleh Sebelum MCB Trip." },
  { "en": "Apa Yang Dilindungi MCB Sebenarnya?", "id": "Melindungi Kabel Dan Instalasi Listrik." },
  { "en": "Bisakah MCB Melindungi Peralatan Elektronik Sensitif?", "id": "Tidak Secara Langsung." },
  { "en": "Apa Itu Trip Nuisance (Palsu)?", "id": "MCB Trip Tanpa Adanya Gangguan Nyata." },
  { "en": "Apa Penyebab Trip Nuisance?", "id": "Rating Terlalu Kecil Atau Arus Inrush." },
  { "en": "Bagaimana Cara Mencegah Terminal Longgar?", "id": "Menggunakan Obeng Torsi Sesuai Spesifikasi." },
  { "en": "Apa Bahaya Terminal Yang Terlalu Kencang?", "id": "Dapat Merusak Terminal Atau Bodi MCB." },
  { "en": "Apakah MCB Boleh Basah?", "id": "Tidak Dapat Menyebabkan Hubung Singkat Internal." },
  { "en": "Apa Itu IP Rating?", "id": "Tingkat Proteksi Terhadap Debu Dan Air." },
  { "en": "Apa IP Rating Umum Untuk MCB?", "id": "IP20 (Terlindungi Dari Jari)." },
  { "en": "Bagaimana Cara Membersihkan MCB?", "id": "Gunakan Kain Kering Matikan Listrik Dahulu." },
  { "en": "Apakah Getaran Mempengaruhi MCB?", "id": "Getaran Berlebih Dapat Menyebabkan Trip Palsu." },
  { "en": "Apa Itu Aksesori MCB?", "id": "Komponen Tambahan Seperti Kontak Bantu." },
  { "en": "Apa Fungsi Kontak Bantu (Auxiliary Contact)?", "id": "Memberikan Sinyal Status MCB (On/Off/Trip)." },
  { "en": "Apa Fungsi Shunt Trip?", "id": "Memungkinkan MCB Ditripkan Dari Jarak Jauh." },
  { "en": "Apa Fungsi Undervoltage Release?", "id": "Mentripkan MCB Jika Tegangan Turun Drastis." },
  { "en": "Bisakah MCB Dipakai Sebagai Saklar Rutin?", "id": "Tidak Dianjurkan Dapat Mengurangi Umur Pakai." },
  { "en": "Apa Itu Siklus Operasi Mekanis?", "id": "Jumlah Maksimal Operasi On-Off Mekanis." },
  { "en": "Apa Itu Siklus Operasi Elektris?", "id": "Jumlah Maksimal Pemutusan Beban Penuh." },
  { "en": "Manakah Yang Jumlahnya Lebih Kecil?", "id": "Siklus Operasi Elektris Jauh Lebih Kecil." },
  { "en": "Apa Yang Dimaksud Dengan Current Limiting?", "id": "Kemampuan MCB Membatasi Arus Puncak Hubung Singkat." },
  { "en": "Mengapa Current Limiting Itu Baik?", "id": "Mengurangi Stres Termal Dan Mekanis Pada Kabel." },
  { "en": "Bagaimana MCB Melakukan Current Limiting?", "id": "Dengan Trip Sangat Cepat Kurang Dari Setengah Siklus." },
  { "en": "Apa Tanda Visual MCB Pernah Mengalami Hubung Singkat?", "id": "Bisa Ada Bekas Hitam Dekat Kontak." },
  { "en": "Haruskah MCB Diganti Setelah Memutus Hubung Singkat Besar?", "id": "Ya Sangat Direkomendasikan Untuk Keamanan." },
  { "en": "Apa Itu Proteksi Backup?", "id": "MCB Hulu Melindungi MCB Hilir." },
  { "en": "Kapan Proteksi Backup Dibutuhkan?", "id": "Jika Gangguan Melebihi Kapasitas MCB Hilir." },
  { "en": "Dapatkah MCB Dari Merek Berbeda Digabungkan?", "id": "Bisa Tapi Selektivitas Tidak Terjamin." },
  { "en": "Apa Warna Tuas Yang Sering Digunakan?", "id": "Hitam Abu-Abu Atau Warna Sesuai Rating." },
  { "en": "Apakah Warna Tuas MCB Standar?", "id": "Tidak Ada Standar Internasional Yang Mengikat." },
  { "en": "Apa Bunyi Yang Terdengar Saat MCB Trip?", "id": "Bunyi 'Klik' Yang Keras Dan Tegas." },
  { "en": "Apa Yang Harus Dilakukan Sebelum Mereset MCB?", "id": "Cari Dan Perbaiki Penyebab Gangguan." },
  { "en": "Mengapa MCB Terasa Hangat Saat Disentuh?", "id": "Wajar Jika Hangat Bukan Panas Berlebih." },
  { "en": "Kapan Rasa Hangat Menjadi Tanda Bahaya?", "id": "Jika Terlalu Panas Dan Tercium Bau Gosong." },
  { "en": "Apa Penyebab MCB Terlalu Panas?", "id": "Terminal Longgar Atau Beban Berlebih Konstan." },
  { "en": "Apa Itu Box MCB?", "id": "Kotak Pelindung Tempat Memasang MCB." },
  { "en": "Apa Material Box MCB?", "id": "Plastik Atau Logam." },
  { "en": "Apa Itu MCB Plug-In?", "id": "MCB Yang Dipasang Dengan Menancapkan." },
  { "en": "Apa Itu MCB Bolt-On?", "id": "MCB Yang Dipasang Dengan Baut." },
  { "en": "Manakah Yang Lebih Umum Untuk Rumah?", "id": "MCB Tipe DIN Rail." },
  { "en": "Apa Itu Arus Sisa (Residual Current)?", "id": "Perbedaan Arus Antara Fasa Dan Netral." },
  { "en": "Arus Sisa Menandakan Apa?", "id": "Adanya Kebocoran Arus Ke Tanah." },
  { "en": "Berapa Sensitivitas Arus Sisa RCCB Untuk Manusia?", "id": "30 Miliampere (mA) Atau Kurang." },
  { "en": "Mengapa MCB Tidak Bisa Mendeteksi Arus Sisa?", "id": "Karena Arus Bocornya Terlalu Kecil." },
  { "en": "Apa Itu Grouping MCB?", "id": "Mengelompokkan Beberapa Rangkaian Dalam Satu Panel." },
  { "en": "Apa Keuntungan Grouping?", "id": "Memudahkan Pelacakan Dan Perawatan." },
  { "en": "Dapatkah MCB Dipasang Secara Horizontal?", "id": "Tidak Direkomendasikan Oleh Sebagian Besar Pabrikan." },
  { "en": "Mengapa Posisi Vertikal Lebih Baik?", "id": "Membantu Pemadaman Busur Api Secara Konveksi." },
  { "en": "Apa Yang Dimaksud Dengan Trip Termal?", "id": "Trip Akibat Panas Dari Strip Bimetal." },
  { "en": "Apa Yang Dimaksud Dengan Trip Magnetik?", "id": "Trip Akibat Medan Magnet Dari Koil." },
  { "en": "Manakah Yang Lebih Lambat Bekerja?", "id": "Trip Termal Bekerja Lebih Lambat." },
  { "en": "Manakah Yang Bekerja Instan?", "id": "Trip Magnetik Bekerja Sangat Cepat." },
  { "en": "Apa Itu Mekanisme Latching?", "id": "Mekanisme Pengunci Yang Menahan Kontak Tertutup." },
  { "en": "Bagaimana Bimetal Mentripkan MCB?", "id": "Mendorong Dan Melepaskan Mekanisme Latching." },
  { "en": "Bagaimana Solenoid Mentripkan MCB?", "id": "Pin Solenoid Menendang Mekanisme Latching." },
  { "en": "Apakah MCB Boleh Dilewati Arus Dua Arah?", "id": "Tidak Kebanyakan Dirancang Untuk Satu Arah." },
  { "en": "Apa Itu MCB Selektif?", "id": "MCB Dengan Waktu Tunda Trip." },
  { "en": "Di Mana MCB Selektif Digunakan?", "id": "Sebagai Pembatas Utama Untuk Mencapai Selektivitas." },
  { "en": "Apa Itu Tegangan Impuls (Uimp)?", "id": "Kemampuan MCB Menahan Tegangan Kejut Petir." },
  { "en": "Apa Itu Tingkat Polusi (Pollution Degree)?", "id": "Menunjukkan Ketahanan MCB Terhadap Lingkungan." },
  { "en": "Apa Penyebab Paling Umum Kegagalan MCB?", "id": "Pemasangan Yang Salah Atau Kualitas Buruk." },
  { "en": "Apa Itu Lockout Device Untuk MCB?", "id": "Alat Untuk Mengunci Tuas MCB Di Posisi Off." },
  { "en": "Kapan Lockout Device Digunakan?", "id": "Saat Perawatan Untuk Mencegah Orang Lain Menghidupkan." },
  { "en": "Apa Itu Standar UL 489?", "id": "Standar Amerika Untuk Moulded-Case Circuit Breaker." },
  { "en": "Apakah MCB Bisa Aus?", "id": "Ya Kontak Dan Mekanismenya Bisa Aus." },
  { "en": "Bagaimana Cara Memilih Merek MCB Yang Baik?", "id": "Pilih Merek Terkenal Yang Sudah Teruji." },
  { "en": "Apa Peran MCB Dalam Sistem Listrik Modern?", "id": "Sebagai Perangkat Proteksi Fundamental Yang Wajib." },
  { "en": "Apa Itu Kurva Tipe K?", "id": "Trip Magnetik Delapan Hingga Dua Belas Kali In." },
  { "en": "Untuk Apa MCB Tipe K Digunakan?", "id": "Beban Dengan Arus Inrush Sangat Tinggi." },
  { "en": "Apa Itu Kurva Tipe Z?", "id": "Trip Magnetik Dua Hingga Tiga Kali In." },
  { "en": "Untuk Apa MCB Tipe Z Digunakan?", "id": "Melindungi Perangkat Semikonduktor Yang Sangat Sensitif." },
  { "en": "Manakah Kurva Yang Paling Sensitif?", "id": "Kurva Tipe Z Adalah Yang Paling Sensitif." },
  { "en": "Berapa Waktu Reaksi Trip Termal?", "id": "Bisa Beberapa Detik Hingga Beberapa Menit." },
  { "en": "Berapa Waktu Reaksi Trip Magnetik?", "id": "Sangat Cepat Kurang Dari 0.01 Detik." },
  { "en": "Apa Fungsi Pegas (Spring) Di Dalam MCB?", "id": "Memberi Gaya Untuk Membuka Kontak Cepat." },
  { "en": "Apa Fungsi Plat Pembagi Busur Api?", "id": "Memecah Dan Mendinginkan Busur Api Listrik." },
  { "en": "Apa Arti Simbol Gelombang (~) Pada MCB?", "id": "Menandakan Untuk Penggunaan Arus Bolak-Balik (AC)." },
  { "en": "Apa Arti Simbol Garis Lurus Dan Putus-Putus?", "id": "Menandakan Untuk Penggunaan Arus Searah (DC)." },
  { "en": "Apa Arti Simbol Kotak Dalam Kotak?", "id": "Peralatan Kelas II Dengan Isolasi Ganda." },
  { "en": "Apakah MCB Adalah Peralatan Kelas II?", "id": "Ya Kebanyakan MCB Adalah Kelas II." },
  { "en": "Apa Artinya Jika Kontak MCB Meleleh (Welding)?", "id": "Kontak Gagal Terbuka Karena Panas Berlebih." },
  { "en": "Apa Penyebab Kontak MCB Meleleh?", "id": "Arus Gangguan Melebihi Kapasitas Pemutusan." },
  { "en": "Bisakah MCB Gagal Trip?", "id": "Ya Karena Kerusakan Mekanis Internal." },
  { "en": "Apa Tanda-Tanda MCB Akan Gagal?", "id": "Sering Trip Tanpa Sebab Atau Sulit Direset." },
  { "en": "Apa Itu Kaskade (Cascading) Atau Proteksi Backup?", "id": "MCB Hulu Membantu Kemampuan Pemutusan MCB Hilir." },
  { "en": "Apa Keuntungan Kaskade?", "id": "Bisa Menggunakan MCB Hilir Rating Lebih Rendah." },
  { "en": "Apa Syarat Untuk Melakukan Kaskade?", "id": "Harus Mengikuti Tabel Koordinasi Pabrikan." },
  { "en": "Apa Itu Selektivitas Total?", "id": "Hanya MCB Terdekat Gangguan Yang Trip." },
  { "en": "Apa Itu Selektivitas Parsial?", "id": "Selektivitas Hanya Terjamin Sampai Arus Tertentu." },
  { "en": "Bagaimana Cara Kerja Selektivitas Energi?", "id": "Berdasarkan Perbedaan Energi Let-Through I²t." },
  { "en": "Apa Itu Nilai I²t?", "id": "Ukuran Energi Termal Selama Gangguan." },
  { "en": "Mengapa Nilai I²t Penting Untuk Proteksi Kabel?", "id": "Memastikan Energi Tidak Melebihi Ketahanan Kabel." },
  { "en": "Apa Beda MCB Dan Gawai Proteksi Motor (MPCB)?", "id": "MPCB Punya Proteksi Kegagalan Fasa." },
  { "en": "Apa Itu Proteksi Kegagalan Fasa?", "id": "Melindungi Motor Jika Satu Fasa Hilang." },
  { "en": "Apakah MCB 3P Melindungi Dari Kegagalan Fasa?", "id": "Tidak Secara Langsung." },
  { "en": "Apa Itu MCB Hidrolik-Magnetik?", "id": "MCB Yang Tidak Terpengaruh Suhu Ambien." },
  { "en": "Bagaimana Cara Kerja MCB Hidrolik-Magnetik?", "id": "Menggunakan Solenoid Dengan Inti Peredam Cairan." },
  { "en": "Di Mana MCB Jenis Ini Digunakan?", "id": "Pada Lingkungan Dengan Suhu Ekstrem." },
  { "en": "Apakah MCB Menghasilkan Panas?", "id": "Ya Akibat Resistansi Internal (Rugi Daya)." },
  { "en": "Bagaimana Menghitung Rugi Daya MCB?", "id": "Arus Kuadrat Dikali Resistansi Internal." },
  { "en": "Mengapa Perlu Ada Jarak Antar MCB?", "id": "Untuk Disipasi Panas Yang Lebih Baik." },
  { "en": "Apa Rekomendasi Jarak Antar MCB?", "id": "Tergantung Panduan Pemasangan Dari Pabrikan." },
  { "en": "Apa Itu Arus Trip Terjamin?", "id": "Arus Minimum Yang Pasti Mentripkan MCB." },
  { "en": "Apa Itu Arus Non-Trip Terjamin?", "id": "Arus Maksimum Yang Tidak Akan Mentripkan MCB." },
  { "en": "Berapa Kali Rating Arus Untuk Trip Termal?", "id": "Sekitar 1.13 Hingga 1.45 Kali In." },
  { "en": "Bagaimana Cara Membedakan MCB Asli Dan Palsu?", "id": "Periksa Kualitas Cetakan Logo Dan Sertifikasi." },
  { "en": "Apa Bahaya Menggunakan MCB Palsu?", "id": "Gagal Berfungsi Saat Dibutuhkan Menyebabkan Kebakaran." },
  { "en": "Apakah MCB Bisa Dipasang Miring?", "id": "Tidak Direkomendasikan Dapat Mempengaruhi Kinerja." },
  { "en": "Apa Itu Titik Kalibrasi Suhu MCB?", "id": "Suhu Di Mana Rating Arus Ditetapkan." },
  { "en": "Berapa Suhu Kalibrasi Standar?", "id": "Biasanya 30 Atau 40 Derajat Celcius." },
  { "en": "Apa Yang Harus Dilakukan Jika Suhu Ambien 50 Derajat?", "id": "Gunakan Faktor Koreksi Untuk Menurunkan Rating." },
  { "en": "Apa Itu MCB Dengan Jendela Indikator?", "id": "Menunjukkan Status Kontak Internal Secara Langsung." },
  { "en": "Apa Warna Jendela Indikator Jika Kontak Terbuka?", "id": "Hijau." },
  { "en": "Apa Warna Jendela Indikator Jika Kontak Tertutup?", "id": "Merah." },
  { "en": "Apa Beda Indikator Jendela Dan Posisi Tuas?", "id": "Indikator Jendela Lebih Akurat." },
  { "en": "Apa Itu RoHS Compliant?", "id": "Produk Bebas Bahan Berbahaya Tertentu." },
  { "en": "Apakah MCB Modern RoHS Compliant?", "id": "Ya Sebagian Besar Sudah Memenuhi." },
  { "en": "Berapa Torsi Pengencangan Terminal Standar?", "id": "Sekitar 2 Hingga 2.5 Newton Meter." },
  { "en": "Apa Itu Kabel Fleksibel (Serabut)?", "id": "Kabel Dengan Banyak Kawat Halus." },
  { "en": "Apa Itu Kabel Solid (Pejal)?", "id": "Kabel Dengan Satu Kawat Tunggal." },
  { "en": "Apakah Terminal MCB Bisa Untuk Kedua Jenis Kabel?", "id": "Ya Tetapi Kabel Serabut Butuh Penanganan Khusus." },
  { "en": "Apa Itu Ferrule (Skun Kabel)?", "id": "Selongsong Logam Untuk Ujung Kabel Serabut." },
  { "en": "Mengapa Kabel Serabut Membutuhkan Ferrule?", "id": "Agar Terjepit Sempurna Dan Tidak Rusak." },
  { "en": "Apa Batas Maksimal Ukuran Kabel Untuk MCB?", "id": "Tergantung Desain Terminal Biasanya 25mm²." },
  { "en": "Apa Itu Derating Akibat Pengelompokan?", "id": "Penurunan Rating Arus Karena MCB Berdekatan." },
  { "en": "Mengapa Pengelompokan Menyebabkan Derating?", "id": "Akumulasi Panas Dari MCB Di Sekitarnya." },
  { "en": "Apa Itu Kandang Terminal (Terminal Shroud)?", "id": "Penutup Pelindung Untuk Mencegah Kontak Langsung." },
  { "en": "Apa Itu Tingkat Ketahanan Kejut (Shock Resistance)?", "id": "Kemampuan MCB Menahan Guncangan Mekanis." },
  { "en": "Apa Itu Tingkat Ketahanan Getaran (Vibration Resistance)?", "id": "Kemampuan Menahan Getaran Tanpa Trip Palsu." },
  { "en": "Di Mana Ketahanan Getaran Penting?", "id": "Panel Di Kendaraan Kereta Api Atau Mesin." },
  { "en": "Apa Itu Fenomena Kontak 'Kissing'?", "id": "Kontak Hanya Bersentuhan Ringan Tidak Sempurna." },
  { "en": "Apa Akibat Kontak 'Kissing'?", "id": "Menghasilkan Panas Berlebih Dan Kerusakan Kontak." },
  { "en": "Bagaimana Desain MCB Mencegah Ini?", "id": "Dengan Mekanisme Toggle Aksi Cepat." },
  { "en": "Apa Itu Frekuensi Operasi?", "id": "Frekuensi Jaringan Listrik Tempat MCB Bekerja." },
  { "en": "Berapa Frekuensi Standar Di Indonesia?", "id": "Lima Puluh Hertz (50 Hz)." },
  { "en": "Apakah MCB 50 Hz Bisa Dipakai Di 60 Hz?", "id": "Bisa Tapi Karakteristik Magnetik Sedikit Berubah." },
  { "en": "Apa Itu Aplikasi SWD?", "id": "Cocok Untuk Switching Beban Fluorescent." },
  { "en": "Apa Itu Aplikasi HID?", "id": "Cocok Untuk Switching Lampu High-Intensity Discharge." },
  { "en": "Apa Itu Sertifikasi KEMA?", "id": "Sertifikasi Dari Lembaga Uji Independen." },
  { "en": "Mengapa Sertifikasi Pihak Ketiga Penting?", "id": "Memastikan Produk Memenuhi Standar Secara Objektif." },
  { "en": "Apa Itu Tegangan Operasional Minimum?", "id": "Tegangan Terendah Di Mana MCB Berfungsi." },
  { "en": "Apa Itu Isolasi Ganda (Double Insulation)?", "id": "Memiliki Dua Lapis Isolasi Untuk Keamanan." },
  { "en": "Apakah MCB Membutuhkan Kabel Grounding?", "id": "Tidak Karena Biasanya Berdesain Isolasi Ganda." },
  { "en": "Apa Itu MCB Tipe Datacenter?", "id": "MCB Dengan Ambang Trip Yang Sangat Presisi." },
  { "en": "Mengapa Presisi Penting Untuk Datacenter?", "id": "Untuk Menghindari Trip Palsu Yang Mahal." },
  { "en": "Apa Itu Hot-Swappable MCB?", "id": "MCB Yang Bisa Diganti Saat Sirkuit Bertegangan." },
  { "en": "Di Mana Hot-Swappable MCB Digunakan?", "id": "Aplikasi Kritis Seperti Telekomunikasi." },
  { "en": "Apa Itu Kapasitor Peredam (Snubber)?", "id": "Rangkaian Untuk Meredam Lonjakan Tegangan." },
  { "en": "Apakah MCB Memiliki Sirkuit Snubber?", "id": "Tidak Itu Untuk Perangkat Elektronik." },
  { "en": "Apa Itu Trip Akibat Simpatik (Sympathetic Tripping)?", "id": "MCB Sehat Trip Akibat Gangguan Di Sirkuit Lain." },
  { "en": "Apa Penyebab Trip Simpatik?", "id": "Lonjakan Arus Kapasitif Atau Transien." },
  { "en": "Bagaimana Cara Mengatasi Trip Simpatik?", "id": "Menggunakan MCB Dengan Kurva Yang Tepat." },
  { "en": "Apa Itu Proteksi Overload Elektronik?", "id": "Menggunakan Sensor Elektronik Bukan Bimetal." },
  { "en": "Di Perangkat Mana Ini Ditemukan?", "id": "Pada MCCB Dan ACB (Air Circuit Breaker)." },
  { "en": "Manakah Yang Lebih Akurat Bimetal Atau Elektronik?", "id": "Proteksi Elektronik Jauh Lebih Akurat." },
  { "en": "Apa Itu Penutupan Kembali Otomatis (Auto-Reclosing)?", "id": "Fitur Untuk Mereset MCB Secara Otomatis." },
  { "en": "Di Mana Auto-Reclosing Digunakan?", "id": "Pada Jaringan Distribusi Udara." },
  { "en": "Mengapa Tidak Digunakan Di Rumah?", "id": "Sangat Berbahaya Jika Gangguan Belum Diatasi." },
  { "en": "Bagaimana Cara Memilih Kurva Yang Benar?", "id": "Analisis Karakteristik Arus Inrush Beban." },
  { "en": "Apa Langkah Pertama Dalam Troubleshooting MCB Trip?", "id": "Identifikasi Sirkuit Mana Yang Terpengaruh." },
  { "en": "Apa Itu Diagram Satu Garis (Single-Line Diagram)?", "id": "Penyederhanaan Gambar Sistem Tenaga Listrik." },
  { "en": "Bagaimana MCB Digambarkan Dalam Diagram Satu Garis?", "id": "Dengan Simbol Skematik Standar." },
  { "en": "Apa Peran MCB Dalam Keselamatan Kebakaran?", "id": "Mencegah Panas Berlebih Pada Kabel." },
  { "en": "Apa Arti Ics Pada MCB?", "id": "Kapasitas Pemutusan Servis (Service Breaking Capacity)." },
  { "en": "Apa Beda Ics Dan Icu?", "id": "Ics Adalah Kapasitas Trip Berulang Kali." },
  { "en": "Bagaimana Hubungan Nilai Ics Dan Icu?", "id": "Ics Biasanya Persentase Dari Icu (Contoh: 75%)." },
  { "en": "Manakah Yang Lebih Mencerminkan Kinerja Nyata?", "id": "Ics Karena MCB Harus Bisa Direset." },
  { "en": "Mengapa Kontak MCB Menggunakan Paduan Perak?", "id": "Konduktivitas Tinggi Dan Tahan Busur Api." },
  { "en": "Apa Yang Terjadi Jika Kontak Terbuat Dari Tembaga Murni?", "id": "Akan Cepat Oksidasi Dan Rusak." },
  { "en": "Apakah MCB 10A Selalu Trip Tepat Pada 10A?", "id": "Tidak Trip Termal Membutuhkan Waktu." },
  { "en": "Berapa Arus Yang Dibutuhkan Untuk Trip Instan?", "id": "Tergantung Kurva (Contoh: >50A Untuk Tipe C)." },
  { "en": "Bolehkah Menahan Tuas MCB Agar Tidak Trip?", "id": "Tidak Ada Gunanya Karena Mekanisme Trip-Free." },
  { "en": "Apa Efek Debu Konduktif Pada MCB?", "id": "Dapat Menyebabkan Jejak Arus Dan Kebakaran." },
  { "en": "Apa Efek Udara Lembab Pada MCB?", "id": "Dapat Menyebabkan Korosi Pada Bagian Internal." },
  { "en": "Apa Itu Trip Akibat Arus Bocor?", "id": "Bukan Fungsi MCB Tapi Fungsi RCCB/RCBO." },
  { "en": "Bisakah MCB Trip Karena Petir?", "id": "Ya Lonjakan Tegangan Bisa Memicu Trip." },
  { "en": "Apa Itu Pelindung Lonjakan Arus (SPD)?", "id": "Melindungi Peralatan Dari Sambaran Petir." },
  { "en": "Apakah SPD Menggantikan MCB?", "id": "Tidak Keduanya Memiliki Fungsi Proteksi Berbeda." },
  { "en": "Apa Tanda Peringatan Sebelum MCB Gagal Total?", "id": "Bodi Retak Perubahan Warna Atau Bau Gosong." },
  { "en": "Apakah Sering Trip Memperpendek Umur MCB?", "id": "Ya Terutama Trip Akibat Hubung Singkat." },
  { "en": "Bagaimana Trip Beban Lebih Mempengaruhi MCB?", "id": "Menyebabkan Kelelahan Termal Pada Bimetal." },
  { "en": "Bagaimana Cara Kerja Undervoltage Release (UVR)?", "id": "Solenoid Melepas Latch Saat Tegangan Hilang." },
  { "en": "Untuk Apa UVR Digunakan?", "id": "Mencegah Mesin Restart Otomatis Setelah Listrik Padam." },
  { "en": "Bagaimana Cara Kerja Shunt Trip (SHT)?", "id": "Memberi Sinyal Tegangan Untuk Mentripkan MCB." },
  { "en": "Contoh Aplikasi Shunt Trip?", "id": "Tombol Emergency Stop Mematikan Sirkuit." },
  { "en": "Apakah Aksesori Ini Dipasang Di Pabrik?", "id": "Bisa Dipasang Di Pabrik Atau Di Lapangan." },
  { "en": "Apa Itu Kontak Alarm (Signal Contact)?", "id": "Kontak Terpisah Yang Menunjukkan MCB Trip." },
  { "en": "Apa Beda Kontak Alarm Dan Kontak Bantu?", "id": "Kontak Alarm Hanya Aktif Saat Trip." },
  { "en": "Apa Itu Handle Motor (Motor Operator)?", "id": "Mekanisme Untuk Membuka Menutup MCB Dari Jauh." },
  { "en": "Di Mana Handle Motor Digunakan?", "id": "Pada Sistem Otomasi Industri." },
  { "en": "Apa Itu Padlocking Device?", "id": "Nama Lain Untuk Lockout Device." },
  { "en": "Apa Maksud 10.000 Siklus Pada MCB?", "id": "Jumlah Umur Pakai Mekanis Yang Diharapkan." },
  { "en": "Apa Itu Through-Fault Current?", "id": "Arus Gangguan Yang Mengalir Melalui MCB." },
  { "en": "Bagaimana MCB Tahan Terhadap Gaya Elektrodinamis?", "id": "Dengan Casing Kuat Dan Mekanisme Solid." },
  { "en": "Apa Itu Gaya Elektrodinamis?", "id": "Gaya Tolak-Menolak Akibat Arus Hubung Singkat." },
  { "en": "Apa Itu Uji Tipe (Type Test)?", "id": "Pengujian Lengkap Pada Sampel Desain Baru." },
  { "en": "Apa Itu Uji Rutin (Routine Test)?", "id": "Pengujian Pada Setiap Unit MCB Yang Diproduksi." },
  { "en": "Contoh Uji Rutin?", "id": "Verifikasi Kalibrasi Trip Dan Uji Operasi." },
  { "en": "Bagaimana Pabrikan Mengkalibrasi Trip Termal?", "id": "Dengan Mengatur Sekrup Kalibrasi Pada Bimetal." },
  { "en": "Apakah Kalibrasi Bisa Diubah Pengguna?", "id": "Tidak MCB Disegel Untuk Mencegah Perubahan." },
  { "en": "Apa Itu Resistansi Isolasi?", "id": "Ukuran Kemampuan Isolasi Menahan Arus Bocor." },
  { "en": "Berapa Resistansi Isolasi Minimum Untuk MCB?", "id": "Beberapa Megaohm (MΩ)." },
  { "en": "Apa Alat Untuk Mengukur Resistansi Isolasi?", "id": "Insulation Tester Atau Megohmmeter." },
  { "en": "Apa Itu Tegangan Tahan Dielektrik?", "id": "Tegangan Maksimum Yang Dapat Diterapkan Tanpa Rusak." },
  { "en": "Apa Itu Sudut Fasa Arus Gangguan?", "id": "Sudut Antara Tegangan Dan Arus Saat Gangguan." },
  { "en": "Bagaimana Sudut Fasa Mempengaruhi Kapasitas Pemutusan?", "id": "Kapasitas Pemutusan Diuji Pada Faktor Daya Rendah." },
  { "en": "Apa Yang Dimaksud Dengan 'Arcing Time'?", "id": "Durasi Busur Api Ada Selama Pemutusan." },
  { "en": "Apa Yang Dimaksud Dengan 'Total Clearing Time'?", "id": "Waktu Total Dari Awal Gangguan Hingga Padam." },
  { "en": "Manakah Yang Lebih Cepat Kurva B Atau C?", "id": "Kurva B Lebih Cepat Untuk Trip Magnetik." },
  { "en": "Bisakah MCB Tipe C Dipakai Untuk Lampu LED?", "id": "Bisa Tapi Tipe B Kadang Lebih Baik." },
  { "en": "Mengapa Lampu LED Punya Arus Inrush?", "id": "Karena Sirkuit Kapasitif Pada Drivernya." },
  { "en": "Apa Itu Pemutus Sirkuit Udara (ACB)?", "id": "Breaker Besar Untuk Arus Sangat Tinggi." },
  { "en": "Apa Itu Pemutus Sirkuit Vakum (VCB)?", "id": "Breaker Untuk Tegangan Menengah." },
  { "en": "Manakah Yang Paling Mirip Dengan MCB?", "id": "MCCB Adalah Versi Yang Lebih Besar." },
  { "en": "Apa Itu Proteksi Termal Yang Dapat Diatur?", "id": "Fitur Pada MCCB Bukan MCB." },
  { "en": "Apa Itu Proteksi Magnetik Yang Dapat Diatur?", "id": "Fitur Pada MCCB Bukan MCB." },
  { "en": "Mengapa MCB Tidak Dapat Diatur?", "id": "Untuk Kesederhanaan Dan Biaya Rendah." },
  { "en": "Apa Itu Penutup Terminal (Terminal Cover)?", "id": "Aksesori Untuk Menambah Proteksi IP Rating." },
  { "en": "Apa Itu Fase Barier (Phase Barrier)?", "id": "Penyekat Antar Kutub Untuk Mencegah Flashover." },
  { "en": "Kapan Fase Barier Digunakan?", "id": "Pada Tegangan Lebih Tinggi Atau Aplikasi Kritis." },
  { "en": "Apa Itu Flashover?", "id": "Loncatan Api Listrik Antar Fasa." },
  { "en": "Apakah Getaran Dapat Merusak MCB?", "id": "Ya Dapat Melonggarkan Koneksi Internal." },
  { "en": "Bagaimana Cara Tahu Kapasitas Pemutusan MCB?", "id": "Angka Di Dalam Kotak Pada Bodi MCB." },
  { "en": "Apa Arti 'C16' Pada MCB?", "id": "Kurva Tipe C Dengan Rating Arus 16 Ampere." },
  { "en": "Apa Arti 'B6' Pada MCB?", "id": "Kurva Tipe B Dengan Rating Arus 6 Ampere." },
  { "en": "Apa Itu Batas Suhu Penyimpanan MCB?", "id": "Suhu Ekstrem Saat MCB Tidak Digunakan." },
  { "en": "Berapa Batas Suhu Penyimpanan Umum?", "id": "Sekitar -25 Hingga +70 Derajat Celcius." },
  { "en": "Apakah Sinar Matahari Langsung Merusak MCB?", "id": "Ya Sinar UV Dapat Merusak Casing Plastik." },
  { "en": "Bagaimana Bahan Kimia Korosif Mempengaruhi MCB?", "id": "Dapat Merusak Terminal Dan Mekanisme Internal." },
  { "en": "Apa Itu Finger-Proof Terminal?", "id": "Desain Terminal Yang Mencegah Kontak Jari." },
  { "en": "Apa Itu Standar Keselamatan LOTO?", "id": "Lockout/Tagout Untuk Prosedur Perawatan." },
  { "en": "Bagaimana MCB Mendukung Standar LOTO?", "id": "Dengan Adanya Lubang Untuk Pemasangan Gembok." },
  { "en": "Apa Maksudnya Saat Tuas MCB Berada Di Tengah?", "id": "Menandakan MCB Telah Trip." },
  { "en": "Bagaimana Cara Mereset MCB Yang Trip?", "id": "Tarik Tuas Ke Bawah (Off) Dulu." },
  { "en": "Mengapa Harus Ditarik Ke Bawah Dulu?", "id": "Untuk Menyetel Ulang Mekanisme Latching Internal." },
  { "en": "Apa Itu Cadangan Keamanan (Safety Margin) MCB?", "id": "Desain Yang Melebihi Persyaratan Minimum." },
  { "en": "Dapatkah MCB Dipasang Pada Permukaan Kayu?", "id": "Harus Di Dalam Box Pelindung Yang Sesuai." },
  { "en": "Apa Itu End Plate Pada Rel DIN?", "id": "Penahan Di Ujung Untuk Mencegah MCB Bergeser." },
  { "en": "Apa Itu Busbar Pin Type?", "id": "Busbar Dengan Pin Untuk Koneksi Bawah MCB." },
  { "en": "Apa Itu Busbar Fork Type?", "id": "Busbar Dengan Bentuk Garpu Untuk Terminal Sekrup." },
  { "en": "Manakah Yang Lebih Cepat Dipasang?", "id": "Busbar Tipe Pin Lebih Cepat." },
  { "en": "Apa Itu Derating Akibat Frekuensi?", "id": "Penyesuaian Karakteristik Untuk Frekuensi Berbeda." },
  { "en": "Apakah MCB AC Bisa Dipakai Untuk Frekuensi 400 Hz?", "id": "Tidak Harus Menggunakan MCB Khusus." },
  { "en": "Apa Itu Aplikasi Kelautan (Marine Application)?", "id": "Aplikasi Di Kapal Dengan Getaran Tinggi." },
  { "en": "Apa Syarat MCB Untuk Aplikasi Kelautan?", "id": "Harus Tahan Getaran Dan Korosi." },
  { "en": "Apa Itu Sertifikasi GL DNV Atau Lloyds?", "id": "Sertifikasi Internasional Untuk Industri Kelautan." },
  { "en": "Berapa Jumlah Maksimal Kabel Per Terminal?", "id": "Biasanya Satu Atau Dua Tergantung Desain." },
  { "en": "Apakah Boleh Menggabungkan Ukuran Kabel Berbeda?", "id": "Tidak Direkomendasikan Sama Sekali." },
  { "en": "Mengapa Tidak Boleh Menggabungkan Ukuran Kabel?", "id": "Karena Penjepitan Menjadi Tidak Sempurna." },
  { "en": "Apa Itu Titik Trip (Tripping Point)?", "id": "Kombinasi Arus Dan Waktu Yang Menyebabkan Trip." },
  { "en": "Apakah Titik Trip Selalu Tepat Sama?", "id": "Tidak Ada Toleransi Manufaktur." },
  { "en": "Apa Itu Kurva Toleransi (Tolerance Band)?", "id": "Area Di Mana MCB Dapat Trip." },
  { "en": "Bagaimana Kelembaban Tinggi Mempengaruhi Isolasi?", "id": "Dapat Menurunkan Nilai Resistansi Isolasi." },
  { "en": "Apa Itu Kondensasi?", "id": "Terbentuknya Embun Akibat Perubahan Suhu." },
  { "en": "Bahaya Apa Yang Disebabkan Kondensasi Dalam Panel?", "id": "Dapat Menyebabkan Hubung Singkat Dan Korosi." },
  { "en": "Apa Itu Pemanas Panel (Panel Heater)?", "id": "Pemanas Kecil Untuk Mencegah Kondensasi." },
  { "en": "Apa Itu Trip Akibat Ground Fault?", "id": "Istilah Lain Untuk Kebocoran Arus Ke Tanah." },
  { "en": "Manakah Yang Memberi Indikasi Penyebab Trip?", "id": "Beberapa MCCB Elektronik Canggih." },
  { "en": "MCB Tipe Apa Untuk Stop Kontak Umum?", "id": "Tipe C Dengan Rating 10A Atau 16A." },
  { "en": "MCB Tipe Apa Untuk Rangkaian Lampu?", "id": "Tipe B Atau C Dengan Rating 4A Atau 6A." },
  { "en": "MCB Tipe Apa Untuk AC (Air Conditioner)?", "id": "Tipe C Sesuai Daya AC." },
  { "en": "MCB Tipe Apa Untuk Pompa Air Kecil?", "id": "Tipe C Untuk Arus Inrush Motor." },
  { "en": "MCB Tipe Apa Untuk Microwave Oven?", "id": "Tipe C Karena Ada Trafo Di Dalamnya." },
  { "en": "Mengapa MCB Utama Trip Tapi Cabang Tidak?", "id": "Selektivitas Gagal Atau Gangguan Sangat Besar." },
  { "en": "Mengapa MCB Trip Saat Hujan?", "id": "Kemungkinan Ada Kebocoran Arus Akibat Air." },
  { "en": "Perangkat Apa Yang Seharusnya Trip Saat Ada Kebocoran Air?", "id": "ELCB Atau RCCB." },
  { "en": "Mengapa MCB Baru Langsung Trip?", "id": "Mungkin Ada Hubung Singkat Di Rangkaian." },
  { "en": "Apa Itu Earth Bar Di Panel Listrik?", "id": "Titik Kumpul Untuk Semua Kabel Pentanahan (Ground)." },
  { "en": "Apa Itu Neutral Bar Di Panel Listrik?", "id": "Titik Kumpul Untuk Semua Kabel Netral." },
  { "en": "Apakah Earth Bar Dan Neutral Bar Boleh Digabung?", "id": "Hanya Boleh Di Satu Titik Pada Sistem TN-C-S." },
  { "en": "Apa Itu Pemisahan Fungsional Dalam Panel?", "id": "Memisahkan Bagian Bertegangan Untuk Keamanan." },
  { "en": "Apa Yang Dimaksud Beban Kritis?", "id": "Beban Yang Tidak Boleh Padam." },
  { "en": "Bagaimana Melindungi Beban Kritis?", "id": "Menggunakan UPS Dan Sirkuit Khusus." },
  { "en": "Bolehkah Satu MCB Melayani Banyak Ruangan?", "id": "Bisa Tapi Bukan Praktik Yang Baik." },
  { "en": "Mengapa Satu Sirkuit Per Ruangan Lebih Baik?", "id": "Memudahkan Isolasi Gangguan." },
  { "en": "Apa Itu Tegangan Sentuh (Touch Voltage)?", "id": "Tegangan Berbahaya Pada Bodi Peralatan." },
  { "en": "Bagaimana MCB Membantu Mengurangi Bahaya Tegangan Sentuh?", "id": "Dengan Memutus Cepat Saat Terjadi Gangguan." },
  { "en": "Apa Itu Sistem Pentanahan TT?", "id": "Sumber Dan Bodi Peralatan Ditanahkan Terpisah." },
  { "en": "Perangkat Proteksi Apa Yang Wajib Di Sistem TT?", "id": "RCCB Wajib Digunakan." },
  { "en": "Apa Itu Sistem Pentanahan TN?", "id": "Sumber Ditanahkan Dan Bodi Terhubung Ke Netral." },
  { "en": "Bagaimana Proteksi Bekerja Di Sistem TN?", "id": "Gangguan Tanah Menjadi Hubung Singkat Memicu MCB." },
  { "en": "Apa Beda Sistem TN-S Dan TN-C?", "id": "TN-S Memiliki Konduktor PE Dan N Terpisah." },
  { "en": "Manakah Yang Lebih Umum Di Instalasi Modern?", "id": "Sistem TN-S Atau TN-C-S." },
  { "en": "Apa Itu Ikatan Ekuipotensial (Equipotential Bonding)?", "id": "Menghubungkan Semua Bagian Logam Untuk Menyamakan Potensial." },
  { "en": "Mengapa Ikatan Ekuipotensial Penting?", "id": "Mengurangi Risiko Tegangan Sentuh." },
  { "en": "Apa Itu Smart MCB?", "id": "MCB Dengan Kemampuan Komunikasi Dan Kontrol." },
  { "en": "Fitur Apa Yang Dimiliki Smart MCB?", "id": "Monitoring Energi Kontrol Jarak Jauh Notifikasi." },
  { "en": "Bagaimana Smart MCB Berkomunikasi?", "id": "Melalui Wi-Fi Modbus Atau Protokol Lain." },
  { "en": "Apakah Smart MCB Lebih Aman?", "id": "Menawarkan Keamanan Melalui Monitoring Proaktif." },
  { "en": "Apa Kerugian Smart MCB?", "id": "Harga Jauh Lebih Mahal." },
  { "en": "Bagian Mana Dari IEC 60898 Yang Mengatur Uji Beban Lebih?", "id": "Bagian Tentang Verifikasi Karakteristik Trip." },
  { "en": "Bagian Mana Dari Standar Yang Mengatur Uji Ketahanan?", "id": "Bagian Tentang Uji Mekanis Dan Elektris." },
  { "en": "Apa Itu Endurance Test?", "id": "Nama Lain Untuk Uji Siklus Operasi." },
  { "en": "Apa Itu Uji Kenaikan Suhu (Temperature Rise Test)?", "id": "Memastikan MCB Tidak Terlalu Panas." },
  { "en": "Berapa Batas Kenaikan Suhu Terminal?", "id": "Biasanya Sekitar 60-70 Kelvin Di Atas Suhu Ambien." },
  { "en": "Mengapa Pembatasan Kenaikan Suhu Penting?", "id": "Mencegah Kerusakan Isolasi Kabel." },
  { "en": "Bolehkah Menggunakan Pelumas Pada Mekanisme MCB?", "id": "Tidak Dilarang Dapat Menarik Debu." },
  { "en": "Bagaimana Cara Memilih Box MCB Yang Tepat?", "id": "Pilih Ukuran Sesuai Jumlah Modul." },
  { "en": "Apa Itu Box MCB Inbow?", "id": "Box Yang Ditanam Di Dalam Dinding." },
  { "en": "Apa Itu Box MCB Outbow?", "id": "Box Yang Dipasang Di Permukaan Dinding." },
  { "en": "Manakah Yang Lebih Rapi Tampilannya?", "id": "Box MCB Tipe Inbow." },
  { "en": "Apa Itu Gland Kabel?", "id": "Komponen Untuk Memasukkan Kabel Ke Panel." },
  { "en": "Apa Fungsi Gland Kabel?", "id": "Melindungi Kabel Dan Menjaga IP Rating." },
  { "en": "Apa Yang Terjadi Jika MCB Terkena Cat?", "id": "Dapat Mengganggu Gerakan Tuas Dan Pendinginan." },
  { "en": "Bolehkah Mengecat Bodi MCB?", "id": "Tidak Boleh Sama Sekali." },
  { "en": "Apa Itu Titik Trip Ambient Compensated?", "id": "Titik Trip Yang Tidak Terlalu Terpengaruh Suhu." },
  { "en": "Apakah Semua MCB Termal Ambient Compensated?", "id": "Tidak Hanya Desain Tertentu." },
  { "en": "Apa Itu Sirkuit Cincin (Ring Circuit)?", "id": "Sirkuit Stop Kontak Yang Membentuk Loop." },
  { "en": "Di Mana Sirkuit Cincin Populer?", "id": "Di Inggris Dan Beberapa Negara Lain." },
  { "en": "MCB Berapa Yang Digunakan Untuk Sirkuit Cincin?", "id": "Biasanya 32A." },
  { "en": "Apa Itu Sirkuit Radial?", "id": "Sirkuit Yang Berakhir Di Titik Terjauh." },
  { "en": "Manakah Yang Lebih Umum Di Indonesia?", "id": "Sirkuit Tipe Radial." },
  { "en": "Apa Itu Tegangan Operasional (Ue)?", "id": "Tegangan Di Mana MCB Dirancang Untuk Bekerja." },
  { "en": "Apa Itu Tegangan Isolasi (Ui)?", "id": "Tegangan Maksimum Untuk Uji Dielektrik." },
  { "en": "Manakah Yang Nilainya Lebih Tinggi Ue Atau Ui?", "id": "Ui Selalu Lebih Tinggi Dari Ue." },
  { "en": "Apa Itu Faktor Puncak Beban?", "id": "Rasio Arus Puncak Dan Arus RMS." },
  { "en": "Bagaimana Faktor Puncak Mempengaruhi MCB?", "id": "Faktor Puncak Tinggi Bisa Menyebabkan Trip Palsu." },
  { "en": "Apakah MCB Bisa Rusak Karena Tegangan Rendah?", "id": "Tidak Langsung Tapi Beban Bisa Menarik Arus Lebih." },
  { "en": "Bagaimana Tegangan Rendah Menyebabkan Arus Tinggi?", "id": "Beban Motor Mencoba Mempertahankan Daya." },
  { "en": "Berapa Tahanan Internal Rata-Rata MCB?", "id": "Sangat Rendah Dalam Orde Miliohm." },
  { "en": "Apakah MCB Menurunkan Tegangan?", "id": "Ya Ada Penurunan Tegangan Sangat Kecil." },
  { "en": "Apa Itu Aplikasi Fotovoltaik (PV)?", "id": "Aplikasi Terkait Tenaga Surya." },
  { "en": "Mengapa Butuh MCB Khusus Untuk PV?", "id": "Karena Karakteristik Arus DC Dari Panel Surya." },
  { "en": "Apa Itu Proteksi Arus Balik (Reverse Current)?", "id": "Proteksi Saat Arus Mengalir Kembali Ke Panel." },
  { "en": "Apa Itu Dioda Bypass?", "id": "Melindungi Sel Surya Dari Efek Bayangan." },
  { "en": "Apa Itu Dioda Blocking?", "id": "Mencegah Arus Balik Pada String Panel." },
  { "en": "Manakah Yang Berfungsi Mirip MCB?", "id": "Sekering String (String Fuse) Atau MCB DC." },
  { "en": "Apa Itu Sistem Off-Grid?", "id": "Sistem Tenaga Listrik Mandiri Tanpa Jaringan." },
  { "en": "Apa Itu Sistem On-Grid?", "id": "Sistem Tenaga Surya Terhubung Ke Jaringan PLN." },
  { "en": "Apa Itu Gangguan Busur Api DC (DC Arc Fault)?", "id": "Busur Api Yang Sulit Padam Di Sirkuit DC." },
  { "en": "Perangkat Apa Yang Melindungi Dari DC Arc Fault?", "id": "Arc Fault Circuit Interrupter (AFCI)." },
  { "en": "Apakah MCB DC Bisa Mendeteksi DC Arc Fault?", "id": "Tidak Membutuhkan Perangkat Khusus." },
  { "en": "Apa Penyebab Umum Kegagalan Instalasi Listrik?", "id": "Koneksi Longgar Dan Proteksi Yang Salah." },
  { "en": "Bagaimana Cara Memverifikasi MCB Masih Baik?", "id": "Uji Resistansi Isolasi Dan Uji Trip." },
  { "en": "Apa Itu Alat Uji Trip MCB?", "id": "Alat Yang Menginjeksikan Arus Untuk Menguji Waktu Trip." },
  { "en": "Kapan Pengujian Ini Diperlukan?", "id": "Untuk Instalasi Kritis Atau Setelah Perbaikan." },
  { "en": "Apa Itu Label Sirkuit Pada Panel?", "id": "Label Yang Menjelaskan Setiap MCB Melayani Apa." },
  { "en": "Mengapa Label Sirkuit Sangat Penting?", "id": "Untuk Keamanan Dan Kemudahan Troubleshooting." },
  { "en": "Apa Itu 'Point of Use' Protection?", "id": "Proteksi Yang Ditempatkan Dekat Dengan Beban." },
  { "en": "Apa Contoh 'Point of Use' Protection?", "id": "Sekering Di Dalam Steker Atau Peralatan." },
  { "en": "Manakah Yang Memberikan Proteksi Kabel Terbaik?", "id": "MCB Yang Dipilih Dengan Benar." },
  { "en": "Bagaimana Mengetahui Arus Beban Penuh (FLA) Motor?", "id": "Lihat Pada Papan Nama (Nameplate) Motor." },
  { "en": "Haruskah Rating MCB Sama Dengan FLA Motor?", "id": "Tidak Harus Lebih Besar Untuk Mengakomodasi Arus Start." },
  { "en": "Aturan Umum Rating MCB Untuk Motor?", "id": "Sekitar 250% Dari Arus Beban Penuh." },
  { "en": "Perangkat Apa Lagi Yang Dibutuhkan Motor?", "id": "Kontaktor Dan Thermal Overload Relay (TOR)." },
  { "en": "Apa Fungsi Thermal Overload Relay?", "id": "Memberikan Proteksi Beban Lebih Yang Akurat." },
  { "en": "Manakah Yang Lebih Sensitif Terhadap Beban Lebih Motor?", "id": "Thermal Overload Relay." },
  { "en": "Jadi Apa Fungsi MCB Di Sirkuit Motor?", "id": "Hanya Untuk Proteksi Hubung Singkat." },
  { "en": "Apa Itu Koordinasi Tipe 2?", "id": "Starter Motor Tidak Rusak Setelah Gangguan." },
  { "en": "Apa Itu Koordinasi Tipe 1?", "id": "Starter Motor Mungkin Rusak Dan Perlu Diganti." },
  { "en": "Bagaimana Cara Mengetahui Suhu Terminal MCB?", "id": "Menggunakan Kamera Termal Atau Termometer Inframerah." },
  { "en": "Berapa Suhu Terminal Yang Dianggap Normal?", "id": "Biasanya Tidak Melebihi 75 Derajat Celcius." },
  { "en": "Apa Itu Analisis Akar Masalah (Root Cause Analysis)?", "id": "Metode Menemukan Penyebab Utama Suatu Masalah." },
  { "en": "Hukum Fisika Apa Dibalik Trip Termal?", "id": "Prinsip Koefisien Ekspansi Termal Berbeda." },
  { "en": "Hukum Fisika Apa Dibalik Trip Magnetik?", "id": "Hukum Ampere Dan Gaya Lorentz." },
  { "en": "Hukum Fisika Apa Dibalik Pemadaman Busur Api?", "id": "Prinsip Deionisasi Gas Panas." },
  { "en": "Apa Itu Deionisasi?", "id": "Proses Menghilangkan Muatan Dari Partikel Gas." },
  { "en": "Mengapa Busur Api DC Lebih Sulit Dipadamkan?", "id": "Karena Tidak Ada Titik Nol Alami." },
  { "en": "Apa Itu Titik Nol Pada Arus AC?", "id": "Saat Di Mana Arus Membalik Arah." },
  { "en": "Bagaimana Titik Nol AC Membantu Memadamkan Api?", "id": "Memberi Kesempatan Untuk Mendinginkan Busur Api." },
  { "en": "Apa Kesalahan Umum Pengguna Saat MCB Trip?", "id": "Langsung Mereset Tanpa Memeriksa Beban." },
  { "en": "Bolehkah Menumpuk Banyak Sambungan Di Satu Stop Kontak?", "id": "Tidak Itu Dapat Menyebabkan Beban Lebih." },
  { "en": "Apa Itu 'Octopus Connection'?", "id": "Istilah Untuk Sambungan Bertumpuk Yang Berbahaya." },
  { "en": "Kapan Biaya Sekering Lebih Murah Jangka Panjang?", "id": "Sangat Jarang Terjadi Di Aplikasi Umum." },
  { "en": "Apa Biaya Tersembunyi Dari Penggunaan Sekering?", "id": "Biaya Penggantian Dan Waktu Henti (Downtime)." },
  { "en": "Bagaimana Jumlah MCB Mempengaruhi Ukuran Panel?", "id": "Lebih Banyak MCB Membutuhkan Panel Lebih Besar." },
  { "en": "Apa Itu Load Balancing Dalam Panel Tiga Fasa?", "id": "Membagi Beban Fasa Tunggal Secara Merata." },
  { "en": "Mengapa Load Balancing Penting?", "id": "Untuk Mencegah Beban Lebih Pada Satu Fasa." },
  { "en": "Apa Yang Terjadi Jika Beban Tidak Seimbang?", "id": "Arus Tinggi Mengalir Di Kabel Netral." },
  { "en": "Apa Itu Harmonisa Triplen?", "id": "Harmonisa Kelipatan Tiga (3 9 Dst)." },
  { "en": "Bagaimana Harmonisa Triplen Membebani Netral?", "id": "Arusnya Saling Menjumlahkan Di Kabel Netral." },
  { "en": "Apa Itu Kabel Netral Yang Terlalu Panas?", "id": "Tanda Adanya Beban Harmonik Yang Tinggi." },
  { "en": "Apakah MCB Melindungi Dari Harmonisa?", "id": "Tidak Secara Langsung." },
  { "en": "Bagaimana Cara Mengatasi Masalah Harmonisa?", "id": "Menggunakan Filter Harmonik Atau Trafo K-Factor." },
  { "en": "Apa Itu Uji Injeksi Primer?", "id": "Menguji MCB Dengan Mengalirkan Arus Aktual." },
  { "en": "Apa Itu Uji Injeksi Sekunder?", "id": "Menguji Unit Trip Elektronik Secara Terpisah." },
  { "en": "Manakah Yang Digunakan Untuk Menguji MCB?", "id": "Uji Injeksi Primer." },
  { "en": "Apa Itu Toleransi Manufaktur Pada MCB?", "id": "Variasi Kecil Yang Diizinkan Dalam Kinerja." },
  { "en": "Mengapa Ada Toleransi Manufaktur?", "id": "Karena Ketidaksempurnaan Dalam Proses Produksi Massal." },
  { "en": "Apakah Dua MCB Identik Akan Trip Bersamaan?", "id": "Belum Tentu Karena Adanya Toleransi." },
  { "en": "Apa Itu Kalibrasi Ulang MCB?", "id": "Tidak Mungkin Dilakukan Di Lapangan." },
  { "en": "Bagaimana Cara Memastikan Kualitas Lot MCB?", "id": "Dengan Melakukan Pengujian Sampel Acak." },
  { "en": "Apa Itu Kurva Batas Kabel (Cable Limit Curve)?", "id": "Batas Energi Termal Yang Dapat Diterima Kabel." },
  { "en": "Bagaimana Seharusnya Posisi Kurva MCB Terhadap Kurva Kabel?", "id": "Kurva MCB Harus Selalu Di Bawah Kurva Kabel." },
  { "en": "Apa Arti I²t < K²S²?", "id": "Rumus Proteksi Kabel Dari Energi Termal." },
  { "en": "Apa Itu 'K' Dalam Rumus Proteksi Kabel?", "id": "Faktor Material Untuk Konduktor Dan Isolasi." },
  { "en": "Apa Itu 'S' Dalam Rumus Proteksi Kabel?", "id": "Luas Penampang Konduktor Kabel." },
  { "en": "Apakah MCB Dapat Melindungi Dari Kebakaran Listrik?", "id": "Ya Dengan Mencegah Panas Berlebih Pada Kabel." },
  { "en": "Apa Itu Arc Fault?", "id": "Percikan Api Berbahaya Akibat Koneksi Longgar." },
  { "en": "Apakah MCB Dapat Mendeteksi Arc Fault?", "id": "Tidak Itu Fungsi Dari AFDD." },
  { "en": "Apa Kepanjangan AFDD?", "id": "Arc Fault Detection Device." },
  { "en": "Bagaimana AFDD Mendeteksi Arc Fault?", "id": "Mendeteksi Tanda Tangan Frekuensi Tinggi Dari Busur Api." },
  { "en": "Di Negara Mana AFDD Wajib Digunakan?", "id": "Di Amerika Serikat Dan Beberapa Negara Eropa." },
  { "en": "Manakah Penyebab Utama Kebakaran Listrik Di Rumah?", "id": "Sambungan Longgar Dan Arc Fault." },
  { "en": "Apa Itu MCB Tahan Guncangan (Shock-Proof)?", "id": "Desain Yang Tahan Terhadap Guncangan Mekanis." },
  { "en": "Apa Itu IP (Ingress Protection) Code?", "id": "Standar Tingkat Proteksi Terhadap Benda Padat Dan Cair." },
  { "en": "Apa Arti Angka Pertama Pada IP Rating?", "id": "Proteksi Terhadap Benda Padat (Debu)." },
  { "en": "Apa Arti Angka Kedua Pada IP Rating?", "id": "Proteksi Terhadap Benda Cair (Air)." },
  { "en": "Apa IP Rating Untuk Panel Listrik Luar Ruangan?", "id": "Minimal IP65 Atau Lebih Tinggi." },
  { "en": "Apa Itu Kontak Oksidasi?", "id": "Lapisan Tipis Yang Menghambat Aliran Arus." },
  { "en": "Bagaimana Desain MCB Mengatasi Oksidasi Kontak?", "id": "Dengan Aksi Gesekan Saat Membuka Dan Menutup." },
  { "en": "Apa Itu Aksi Mengelap (Wiping Action)?", "id": "Gerakan Kontak Yang Membersihkan Permukaannya." },
  { "en": "Berapa Gaya Kontak Yang Dibutuhkan MCB?", "id": "Cukup Kuat Untuk Memastikan Resistansi Rendah." },
  { "en": "Apa Yang Terjadi Jika Gaya Kontak Terlalu Lemah?", "id": "Resistansi Kontak Tinggi Dan Panas Berlebih." },
  { "en": "Apa Itu Thermal Runaway?", "id": "Siklus Panas Yang Merusak Diri Sendiri." },
  { "en": "Bisakah Thermal Runaway Terjadi Pada Terminal MCB?", "id": "Ya Jika Koneksi Sangat Longgar." },
  { "en": "Apa Itu Pengujian Umur Dipercepat (Accelerated Life Test)?", "id": "Menguji Produk Dalam Kondisi Ekstrem." },
  { "en": "Tujuan Dari Pengujian Umur Dipercepat?", "id": "Memprediksi Umur Pakai Produk Dalam Waktu Singkat." },
  { "en": "Material Plastik Apa Yang Umum Untuk Casing MCB?", "id": "Polikarbonat Atau PBT Yang Tahan Api." },
  { "en": "Apa Itu Uji Bara Api (Glow Wire Test)?", "id": "Menguji Ketahanan Material Plastik Terhadap Api." },
  { "en": "Mengapa Casing MCB Harus Tahan Api?", "id": "Untuk Mencegah Penyebaran Api Saat Terjadi Gangguan." },
  { "en": "Apa Beda MCB Dan SPD (Surge Protection Device)?", "id": "MCB Untuk Arus Lebih SPD Untuk Tegangan Lebih." },
  { "en": "Bisakah SPD Bekerja Tanpa MCB?", "id": "Tidak SPD Membutuhkan Proteksi Arus Lebih Sendiri." },
  { "en": "Apa Itu Indikator Bendera Trip?", "id": "Indikator Visual Kecil Yang Menunjukkan Status Trip." },
  { "en": "Apakah Semua MCB Punya Indikator Bendera?", "id": "Tidak Hanya Model Atau Merek Tertentu." },
  { "en": "Apa Itu Kandang Jari (Finger-Safe) Desain?", "id": "Desain Yang Mencegah Kontak Jari Dengan Terminal." },
  { "en": "Apa Standar Untuk Desain Finger-Safe?", "id": "IP2X." },
  { "en": "Apa Itu Diagram Waktu-Arus?", "id": "Nama Lain Untuk Kurva Karakteristik MCB." },
  { "en": "Bagaimana Cara Membaca Diagram Waktu-Arus?", "id": "Sumbu Vertikal Waktu Sumbu Horizontal Arus." },
  { "en": "Apa Itu Bagian Asimtot Vertikal Kurva?", "id": "Menunjukkan Level Trip Magnetik Instan." },
  { "en": "Apa Itu Bagian Melengkung Dari Kurva?", "id": "Menunjukkan Karakteristik Trip Termal Invers." },
  { "en": "Apa Arti 'Invers' Pada Trip Termal?", "id": "Semakin Besar Arus Semakin Cepat Waktu Trip." },
  { "en": "Apa Itu Selektivitas Kronometrik?", "id": "Selektivitas Berdasarkan Pengaturan Waktu Tunda." },
  { "en": "Apa Itu Selektivitas Amperometrik?", "id": "Selektivitas Berdasarkan Pengaturan Level Arus." },
  { "en": "Jenis Selektivitas Apa Yang Digunakan MCB?", "id": "Kombinasi Keduanya Secara Inheren." },
  { "en": "Bisakah MCB 1P+N Menggantikan MCB 2P?", "id": "Tidak Selalu Tergantung Kebutuhan Isolasi." },
  { "en": "Apa Beda 1P+N Dan 2P?", "id": "1P+N Hanya Melindungi Fasa Netral Ikut Terputus." },
  { "en": "Di Mana MCB 1P+N Umum Digunakan?", "id": "Di Eropa Untuk Instalasi Fasa Tunggal." },
  { "en": "Manakah Yang Lebih Aman 1P+N Atau 2P?", "id": "2P Memberikan Isolasi Penuh Yang Lebih Aman." },
  { "en": "Apa Itu Koneksi Terowongan (Tunnel Terminal)?", "id": "Desain Terminal Umum Pada MCB." },
  { "en": "Apa Itu Pelat Tekan (Pressure Plate) Terminal?", "id": "Bagian Yang Menjepit Kabel Di Dalam Terminal." },
  { "en": "Mengapa Bentuk Pelat Tekan Penting?", "id": "Untuk Memastikan Penjepitan Merata Tanpa Merusak Kabel." },
  { "en": "Apa Itu Standar Lingkungan ISO 14001?", "id": "Standar Manajemen Lingkungan Untuk Pabrikan." },
  { "en": "Apa Itu Standar Kualitas ISO 9001?", "id": "Standar Manajemen Kualitas Untuk Proses Produksi." },
  { "en": "Mengapa Standar ISO Penting Bagi Pengguna?", "id": "Menunjukkan Komitmen Pabrikan Terhadap Kualitas." },
  { "en": "Berapa Jumlah Operasi Mekanis Minimum Sesuai Standar?", "id": "Biasanya Sekitar 20.000 Siklus." },
  { "en": "Berapa Jumlah Operasi Listrik Minimum Sesuai Standar?", "id": "Biasanya Sekitar 10.000 Siklus." },
  { "en": "Apa Itu Pengujian Getaran Sinusoidal?", "id": "Menguji Ketahanan MCB Terhadap Getaran Konstan." },
  { "en": "Apa Itu Pengujian Kejut (Shock Test)?", "id": "Menguji Ketahanan Terhadap Guncangan Tiba-Tiba." },
  { "en": "Bagaimana Cara Kerja Mekanisme Aksi Cepat (Snap Action)?", "id": "Menyimpan Energi Di Pegas Lalu Melepasnya Cepat." },
  { "en": "Mengapa Aksi Cepat Penting Untuk Kontak?", "id": "Mengurangi Waktu Busur Api Saat Membuka." },
  { "en": "Apa Pengaruh Aksi Cepat Saat Menutup?", "id": "Mengurangi Kontak 'Bouncing' Atau Bergetar." },
  { "en": "Apa Itu Kontak Bouncing?", "id": "Pantulan Kecil Saat Kontak Pertama Kali Bertemu." },
  { "en": "Mengapa Kontak Bouncing Buruk?", "id": "Menyebabkan Busur Api Kecil Dan Aus." },
  { "en": "Apa Itu MCB Cerdas (Intelligent MCB)?", "id": "Istilah Pemasaran Untuk Smart MCB." },
  { "en": "Apa Masa Depan Proteksi Sirkuit?", "id": "Integrasi Proteksi Dengan Kontrol Dan Monitoring." },
  { "en": "Apa Arti Perubahan Warna Pada Bodi MCB?", "id": "Tanda Peringatan Adanya Pemanasan Berlebih." },
  { "en": "Apa Artinya Jika Tuas MCB Terasa Longgar?", "id": "Indikasi Kerusakan Pada Mekanisme Internal." },
  { "en": "Apakah MCB Bisa Trip Karena Frekuensi Rendah?", "id": "Tidak Langsung Tapi Beban Motor Bisa Menarik Arus Lebih." },
  { "en": "Apakah MCB Akan Trip Saat Brownout?", "id": "Tidak Kecuali Arus Beban Meningkat Drastis." },
  { "en": "Kapan Sekering Lebih Baik Dari MCB?", "id": "Untuk Proteksi Semikonduktor Yang Sangat Cepat." },
  { "en": "Mengapa Sekering Lebih Cepat Untuk Semikonduktor?", "id": "Memiliki Nilai Energi Let-Through (I²t) Sangat Rendah." },
  { "en": "Apa Itu Koordinasi Antara MCB Dan Sekering?", "id": "Memastikan Urutan Trip Yang Benar." },
  { "en": "Bagaimana Aturan Koordinasi MCB Dan Sekering?", "id": "Total I²t MCB Hilir Harus Lebih Kecil." },
  { "en": "Apa Itu Standar Tinggi Pemasangan Panel MCB?", "id": "Harus Mudah Dijangkau Dalam Kondisi Darurat." },
  { "en": "Berapa Ketinggian Maksimal Tuas MCB Dari Lantai?", "id": "Biasanya Sekitar 1.7 Hingga 2 Meter." },
  { "en": "Mengapa Panel MCB Tidak Boleh Terhalang?", "id": "Untuk Akses Cepat Saat Terjadi Keadaan Darurat." },
  { "en": "Apa Itu Ruang Kerja Aman Di Depan Panel?", "id": "Area Bebas Hambatan Untuk Teknisi Bekerja." },
  { "en": "Apa Itu Total Biaya Kepemilikan (TCO)?", "id": "Biaya Awal Ditambah Biaya Operasional Seumur Hidup." },
  { "en": "Manakah Yang Punya TCO Lebih Rendah Sekering Atau MCB?", "id": "MCB Hampir Selalu Lebih Rendah." },
  { "en": "Bagaimana Kepadatan Panel Mempengaruhi Kinerja MCB?", "id": "Panel Padat Membutuhkan Ventilasi Lebih Baik." },
  { "en": "Apa Itu Efek Tumpukan Panas (Heat Stacking)?", "id": "Panas Dari MCB Bawah Memanaskan MCB Atas." },
  { "en": "Bagaimana Mencegah Heat Stacking?", "id": "Memberi Jarak Atau Menggunakan Panel Lebih Besar." },
  { "en": "Apa Itu Label Peringatan Tegangan Tinggi?", "id": "Stiker Untuk Mengingatkan Bahaya Listrik." },
  { "en": "Di Mana Label Ini Ditempatkan?", "id": "Di Pintu Panel Listrik." },
  { "en": "Apa Itu Pengujian Kontinuitas?", "id": "Memastikan Sambungan Listrik Sempurna Tanpa Putus." },
  { "en": "Kapan Uji Kontinuitas Diperlukan?", "id": "Setelah Pemasangan Dan Saat Troubleshooting." },
  { "en": "Alat Apa Yang Digunakan Untuk Uji Kontinuitas?", "id": "Multimeter Atau Ohmmeter." },
  { "en": "Apa Itu Loop Impedansi Gangguan Tanah (Zs)?", "id": "Total Impedansi Jalur Gangguan Ke Tanah." },
  { "en": "Mengapa Nilai Zs Penting?", "id": "Menentukan Apakah Arus Gangguan Cukup Untuk Trip." },
  { "en": "Apa Yang Terjadi Jika Zs Terlalu Tinggi?", "id": "MCB Mungkin Gagal Trip Saat Gangguan Tanah." },
  { "en": "Bagaimana Cara Mengukur Zs?", "id": "Menggunakan Alat Uji Instalasi Khusus." },
  { "en": "Apa Itu Arus Hubung Singkat Prospektif (PSCC)?", "id": "Arus Maksimal Yang Bisa Terjadi Saat Hubung Singkat." },
  { "en": "Mengapa PSCC Harus Diketahui?", "id": "Untuk Memilih Kapasitas Pemutusan MCB Yang Tepat." },
  { "en": "Apa Yang Terjadi Jika Kapasitas Pemutusan Lebih Kecil Dari PSCC?", "id": "MCB Bisa Meledak Saat Terjadi Gangguan." },
  { "en": "Bagaimana Cara Mengukur PSCC?", "id": "Menggunakan Alat Uji Instalasi." },
  { "en": "Apa Itu 'Let-Go Current'?", "id": "Arus Minimum Di Mana Seseorang Tidak Bisa Melepas Genggaman." },
  { "en": "Berapa Nilai Let-Go Current Rata-Rata?", "id": "Sekitar 10 Hingga 20 Miliampere." },
  { "en": "Manakah Yang Melindungi Dari Arus Let-Go?", "id": "RCCB Atau ELCB." },
  { "en": "Apa Itu Fibrilasi Ventrikel?", "id": "Detak Jantung Tidak Teratur Mematikan Akibat Listrik." },
  { "en": "Berapa Arus Yang Dapat Menyebabkan Fibrilasi?", "id": "Sekitar 50 Hingga 100 Miliampere." },
  { "en": "Apa Itu Busbar Terisolasi?", "id": "Busbar Yang Dilapisi Bahan Isolator." },
  { "en": "Mengapa Busbar Perlu Diisolasi?", "id": "Untuk Mencegah Kontak Tidak Sengaja." },
  { "en": "Bolehkah Lubang Dibuat Pada Casing MCB?", "id": "Tidak Akan Merusak Integritas Struktural." },
  { "en": "Apa Itu Penandaan Kabel (Cable Marker)?", "id": "Label Untuk Mengidentifikasi Fungsi Setiap Kabel." },
  { "en": "Apa Itu Diagram Pengawatan (Wiring Diagram)?", "id": "Gambar Detail Koneksi Kabel Dalam Panel." },
  { "en": "Mengapa Diagram Pengawatan Penting?", "id": "Sangat Membantu Saat Perawatan Dan Perbaikan." },
  { "en": "Apa Itu Kunci Panel (Panel Lock)?", "id": "Kunci Untuk Mencegah Akses Tidak Sah." },
  { "en": "Siapa Yang Boleh Memegang Kunci Panel?", "id": "Hanya Personel Yang Berwenang." },
  { "en": "Apa Itu Resistansi Lengkung (Arc Resistance)?", "id": "Kemampuan Material Menahan Jejak Karbon." },
  { "en": "Mengapa Resistansi Lengkung Penting Untuk MCB?", "id": "Mencegah Hubung Singkat Internal Akibat Busur Api." },
  { "en": "Apa Itu Jejak Karbon (Carbon Tracking)?", "id": "Jalur Konduktif Yang Terbentuk Pada Isolator." },
  { "en": "Bahan Apa Yang Tahan Terhadap Jejak Karbon?", "id": "Bahan Thermosetting Seperti Bakelite." },
  { "en": "Apakah MCB Bisa Menjadi Sumber Api?", "id": "Bisa Jika Kualitasnya Buruk Atau Longgar." },
  { "en": "Apa Itu Uji Tekan Bola (Ball Pressure Test)?", "id": "Menguji Ketahanan Material Plastik Terhadap Panas." },
  { "en": "Apa Itu RoHS 2?", "id": "Versi Terbaru Dari Direktif RoHS." },
  { "en": "Apakah Ada Tanggal Kadaluarsa Pada MCB?", "id": "Tidak Ada Tapi Kinerja Menurun Seiring Waktu." },
  { "en": "Bagaimana Cara Mengetahui Tahun Produksi MCB?", "id": "Biasanya Ada Kode Produksi Pada Bodi." },
  { "en": "Apakah MCB Tua Harus Diganti?", "id": "Direkomendasikan Jika Sudah Lebih Dari 20-30 Tahun." },
  { "en": "Apa Keuntungan Mengganti MCB Tua?", "id": "Mendapatkan Teknologi Dan Keamanan Terbaru." },
  { "en": "Apa Itu Trip Shunt?", "id": "Istilah Lain Untuk Shunt Trip." },
  { "en": "Apa Itu Faktor Permintaan (Demand Factor)?", "id": "Rasio Permintaan Maksimum Terhadap Total Beban." },
  { "en": "Bagaimana Faktor Permintaan Mempengaruhi Ukuran MCB Utama?", "id": "Memungkinkan Ukuran MCB Utama Lebih Kecil." },
  { "en": "Apa Itu Beban Kontinu?", "id": "Beban Yang Beroperasi Lebih Dari Tiga Jam." },
  { "en": "Bagaimana Aturan Rating MCB Untuk Beban Kontinu?", "id": "Rating MCB Harus 125% Dari Beban." },
  { "en": "Apa Itu 'Tap Rule' Dalam Kode Listrik?", "id": "Aturan Proteksi Untuk Sambungan Kabel Kecil." },
  { "en": "Apa Itu Pelindung Termal Internal?", "id": "Sensor Panas Di Dalam Peralatan." },
  { "en": "Apakah Pelindung Termal Menggantikan MCB?", "id": "Tidak Itu Adalah Proteksi Tambahan." },
  { "en": "Apa Itu Indeks Pelacakan Komparatif (CTI)?", "id": "Ukuran Ketahanan Isolasi Terhadap Jejak Karbon." },
  { "en": "Berapa Nilai CTI Yang Baik?", "id": "Nilai Yang Lebih Tinggi Lebih Baik." },
  { "en": "Bagaimana Cara Menentukan Arus Nominal Sirkuit?", "id": "Berdasarkan Jumlah Dan Jenis Beban." },
  { "en": "Apa Itu Penurunan Kualitas Isolasi (Insulation Degradation)?", "id": "Proses Rusaknya Isolasi Seiring Waktu." },
  { "en": "Apa Itu Pengujian Tangen Delta?", "id": "Mengukur Faktor Disipasi Untuk Menilai Isolasi." },
  { "en": "Apakah Uji Tangen Delta Dilakukan Pada MCB?", "id": "Tidak Umumnya Untuk Peralatan Tegangan Tinggi." },
  { "en": "Apa Itu Pemeliharaan Berbasis Kondisi (CBM)?", "id": "Pemeliharaan Dilakukan Berdasarkan Kondisi Aktual." },
  { "en": "Contoh CBM Pada Panel Listrik?", "id": "Inspeksi Termal Secara Berkala." },
  { "en": "Manakah Yang Lebih Sulit Dipadamkan Busur Api AC Atau DC?", "id": "Busur Api DC Jauh Lebih Sulit." },
  { "en": "Mengapa Butuh Celah Kontak Lebih Besar Untuk DC?", "id": "Untuk Membantu Meregangkan Dan Memadamkan Busur Api." },
  { "en": "Apa Itu Tiupan Magnetik (Magnetic Blowout)?", "id": "Menggunakan Magnet Untuk Meniup Busur Api." },
  { "en": "Di Mana Tiupan Magnetik Digunakan?", "id": "Pada Kontaktor Dan Pemutus Sirkuit DC." },
  { "en": "Apa Itu Sertifikasi CE?", "id": "Tanda Bahwa Produk Memenuhi Standar Uni Eropa." },
  { "en": "Apa Itu Tanda UKCA?", "id": "Tanda Kesesuaian Produk Untuk Pasar Inggris." },
  { "en": "Bagaimana Cara Kerja Trip Hidrolik-Magnetik?", "id": "Arus Menggerakkan Piston Dalam Cairan Silikon." },
  { "en": "Apa Keuntungan Trip Hidrolik-Magnetik?", "id": "Waktu Tunda Akurat Dan Tidak Terpengaruh Suhu." },
  { "en": "Apa Kerugian Trip Hidrolik-Magnetik?", "id": "Lebih Kompleks Dan Mahal." },
  { "en": "Apa Itu Solid State Trip Unit?", "id": "Unit Trip Berbasis Mikroprosesor." },
  { "en": "Di Mana Solid State Trip Unit Ditemukan?", "id": "Pada MCCB Dan ACB Modern." },
  { "en": "Apa Itu Pengaturan Long Time Delay (LTD)?", "id": "Mengatur Karakteristik Trip Beban Lebih." },
  { "en": "Apa Itu Pengaturan Short Time Delay (STD)?", "id": "Mengatur Tunda Waktu Untuk Gangguan Kecil." },
  { "en": "Apa Itu Pengaturan Instantaneous (INST)?", "id": "Mengatur Level Trip Magnetik Instan." },
  { "en": "Manakah Dari Pengaturan Ini Yang Ada Di MCB?", "id": "Tidak Ada Semuanya Sudah Tetap." },
  { "en": "Apa Itu Zone Selective Interlocking (ZSI)?", "id": "Komunikasi Antar Breaker Untuk Meningkatkan Selektivitas." },
  { "en": "Bagaimana Cara ZSI Bekerja?", "id": "Breaker Hilir Mengirim Sinyal Blokir Ke Hulu." },
  { "en": "Apa Manfaat ZSI?", "id": "Mengurangi Waktu Pemutusan Tanpa Mengorbankan Koordinasi." },
  { "en": "Apa Itu Maintenance Mode Switch?", "id": "Pengaturan Untuk Menurunkan Level Trip Saat Perawatan." },
  { "en": "Mengapa Perlu Menurunkan Level Trip Saat Perawatan?", "id": "Untuk Mengurangi Bahaya Busur Api (Arc Flash)." },
  { "en": "Apa Itu Energi Busur Api?", "id": "Jumlah Energi Termal Yang Dilepaskan." },
  { "en": "Bagaimana Cara Mengurangi Energi Busur Api?", "id": "Mempercepat Waktu Pemutusan Gangguan." },
  { "en": "Apa Peran MCB Dalam Mitigasi Busur Api?", "id": "MCB Pembatas Arus Sangat Efektif." },
  { "en": "Mengapa Bimetal Menggunakan Dua Logam Berbeda?", "id": "Karena Memiliki Koefisien Ekspansi Termal Berbeda." },
  { "en": "Logam Apa Yang Umum Digunakan Di Bimetal?", "id": "Baja Dan Tembaga Atau Kuningan." },
  { "en": "RCBO Vs MCB+RCCB Mana Yang Lebih Hemat Ruang?", "id": "RCBO Jauh Lebih Hemat Ruang." },
  { "en": "RCBO Vs MCB+RCCB Mana Yang Lebih Mudah Di-Troubleshoot?", "id": "Kombinasi MCB+RCCB." },
  { "en": "Mengapa Kombinasi MCB+RCCB Lebih Mudah?", "id": "Bisa Tahu Penyebab Trip (Beban Lebih Atau Bocor)." },
  { "en": "Apa Itu Sertifikat Laik Operasi (SLO)?", "id": "Sertifikat Kelayakan Dan Keamanan Instalasi Listrik." },
  { "en": "Lembaga Apa Yang Mengeluarkan SLO Di Indonesia?", "id": "Lembaga Inspeksi Teknik (LIT) Yang Terakreditasi." },
  { "en": "Apa Itu Wiring Duct (Trunking) Dalam Panel?", "id": "Saluran Plastik Untuk Merapikan Kabel." },
  { "en": "Apa Itu Terminal Blok?", "id": "Komponen Untuk Menyambung Dan Mendistribusikan Kabel." },
  { "en": "MCB B10 Trip Apa Kemungkinan Penyebabnya?", "id": "Beban Resistif Sedikit Berlebih Atau Hubung Singkat." },
  { "en": "MCB C32 Trip Apa Kemungkinan Penyebabnya?", "id": "Motor Macet Atau Hubung Singkat Besar." },
  { "en": "Apa Langkah Pertama Jika MCB Terus Menerus Trip?", "id": "Lepaskan Semua Beban Dari Sirkuit." },
  { "en": "Jika MCB Masih Trip Tanpa Beban Apa Artinya?", "id": "Ada Hubung Singkat Pada Kabel Instalasi." },
  { "en": "Siapa Penemu Prinsip Dasar Circuit Breaker?", "id": "Charles Grafton Page Pada Abad Ke-19." },
  { "en": "Kapan MCB Modern Mulai Populer?", "id": "Setelah Perang Dunia II Menggantikan Sekering." },
  { "en": "Apa Itu 'Prospective Touch Voltage'?", "id": "Tegangan Sentuh Maksimal Yang Bisa Timbul." },
  { "en": "Bagaimana Sistem Proteksi Menjaga Tegangan Sentuh Tetap Aman?", "id": "Dengan Memutuskan Arus Gangguan Sangat Cepat." },
  { "en": "Apa Itu Waktu Pemutusan (Disconnection Time)?", "id": "Waktu Maksimal Untuk Memutus Sirkuit Saat Gangguan." },
  { "en": "Berapa Waktu Pemutusan Untuk Sirkuit Stop Kontak?", "id": "Biasanya 0.4 Detik Pada Sistem TN." },
  { "en": "Berapa Waktu Pemutusan Untuk Sirkuit Distribusi?", "id": "Bisa Hingga 5 Detik." },
  { "en": "Apa Itu 'Nuisance Tripping'?", "id": "Istilah Bahasa Inggris Untuk Trip Palsu." },
  { "en": "Bagaimana Inverter Gelombang Kotak Mempengaruhi Beban?", "id": "Dapat Menyebabkan Pemanasan Berlebih Pada Motor." },
  { "en": "Bisakah MCB Digunakan Untuk Melindungi Speaker?", "id": "Tidak Proteksi Speaker Menggunakan Sekering Khusus." },
  { "en": "Apa Itu Pengujian Kekuatan Mekanis?", "id": "Memastikan Bodi MCB Tahan Benturan." },
  { "en": "Apa Itu Pengujian Ketahanan Korosi?", "id": "Menguji Komponen Logam Dalam Kabut Garam." },
  { "en": "Bagaimana Cara Membaca Katalog Teknik MCB?", "id": "Pahami Setiap Parameter Dan Kurva Karakteristik." },
  { "en": "Apa Itu Kurva I-t (Arus-Waktu)?", "id": "Nama Lain Untuk Kurva Karakteristik Trip." },
  { "en": "Apa Itu Titik 'Ankle' Pada Kurva Trip?", "id": "Titik Transisi Antara Trip Termal Dan Magnetik." },
  { "en": "Apa Itu 'Opening Time'?", "id": "Waktu Dari Awal Trip Hingga Kontak Terpisah." },
  { "en": "Manakah Yang Berkontribusi Paling Besar Pada Total Clearing Time?", "id": "Waktu Busur Api (Arcing Time)." },
  { "en": "Dapatkah MCB Mendeteksi Arus DC Yang Berdenyut?", "id": "Membutuhkan Perangkat Khusus Seperti RCCB Tipe A." },
  { "en": "Apa Itu RCCB Tipe AC?", "id": "Hanya Mendeteksi Arus Sisa AC Sinusoidal." },
  { "en": "Apa Itu RCCB Tipe A?", "id": "Mendeteksi Arus Sisa AC Dan DC Berdenyut." },
  { "en": "Di Mana RCCB Tipe A Dibutuhkan?", "id": "Sirkuit Dengan Peralatan Elektronik." },
  { "en": "Apa Itu Pelabelan Tahan UV?", "id": "Menandakan Casing Tahan Terhadap Sinar Matahari." },
  { "en": "Apa Itu Tegangan Fasa-ke-Tanah?", "id": "Tegangan Antara Kabel Fasa Dan Bumi." },
  { "en": "Berapa Tegangan Fasa-ke-Tanah Di Indonesia?", "id": "Sekitar 220 Volt." },
  { "en": "Apa Itu Tegangan Fasa-ke-Fasa?", "id": "Tegangan Antara Dua Kabel Fasa." },
  { "en": "Berapa Tegangan Fasa-ke-Fasa Di Indonesia?", "id": "Sekitar 380 Volt." },
  { "en": "MCB 1P Bekerja Pada Tegangan Mana?", "id": "Tegangan Fasa-ke-Tanah." },
  { "en": "MCB 3P Bekerja Pada Tegangan Mana?", "id": "Tegangan Fasa-ke-Fasa." },
  { "en": "Apa Itu Batas Kenaikan Tegangan (Overvoltage Limit)?", "id": "Tegangan Lebih Maksimal Yang Bisa Ditahan Sesaat." },
  { "en": "Apa Itu Faktor Keamanan (Safety Factor) Desain?", "id": "Desain Dibuat Lebih Kuat Dari Kebutuhan Minimum." },
  { "en": "Mengapa Faktor Keamanan Penting?", "id": "Untuk Mengantisipasi Kondisi Tak Terduga." },
  { "en": "Apa Yang Dimaksud Dengan 'Fail-Safe'?", "id": "Desain Yang Gagal Dalam Mode Aman." },
  { "en": "Apakah MCB Adalah Perangkat Fail-Safe?", "id": "Idealnya Ya Tapi Kegagalan Tetap Mungkin." },
  { "en": "Apa Itu Analisis Modus Kegagalan Dan Efek (FMEA)?", "id": "Metode Menganalisis Potensi Kegagalan Desain." },
  { "en": "Apa Itu Grounding Rod?", "id": "Batang Logam Yang Ditanam Ke Bumi." },
  { "en": "Apa Fungsi Grounding Rod?", "id": "Membuat Koneksi Listrik Yang Baik Ke Bumi." },
  { "en": "Bagaimana Hubungan Grounding Rod Dengan Kinerja MCB?", "id": "Pentanahan Baik Memastikan Trip Cepat." },
  { "en": "Apa Itu Resistivitas Tanah?", "id": "Ukuran Kemampuan Tanah Menghantarkan Listrik." },
  { "en": "Bagaimana Resistivitas Tanah Mempengaruhi Pentanahan?", "id": "Tanah Kering Memiliki Resistivitas Tinggi." },
  { "en": "Apa Yang Dilakukan Jika Resistivitas Tanah Tinggi?", "id": "Menambah Jumlah Rod Atau Menggunakan Bahan Kimia." },
  { "en": "Apa Itu 'Pigtail' Dalam Pengawatan?", "id": "Sambungan Kabel Pendek." },
  { "en": "Mengapa Pigtail Yang Buruk Berbahaya?", "id": "Dapat Menjadi Titik Panas Dan Kegagalan." },
  { "en": "Apa Itu Selungkup (Enclosure) Tahan Ledakan?", "id": "Panel Khusus Untuk Area Berbahaya." },
  { "en": "Di Mana Panel Tahan Ledakan Digunakan?", "id": "Pabrik Kimia Tambang Atau Pom Bensin." },
  { "en": "Apakah MCB Di Dalamnya Juga Khusus?", "id": "Ya Komponennya Dirancang Tidak Menimbulkan Percikan." },
  { "en": "Apa Itu Zona Berbahaya (Hazardous Area Classification)?", "id": "Klasifikasi Area Berdasarkan Risiko Ledakan." },
  { "en": "Apa Itu Keamanan Intrinsik (Intrinsic Safety)?", "id": "Membatasi Energi Listrik Ke Tingkat Aman." },
  { "en": "Apakah MCB Termasuk Perangkat Keamanan Intrinsik?", "id": "Tidak Itu Adalah Konsep Barrier Khusus." },
  { "en": "Apa Itu Ergonomi Tuas MCB?", "id": "Desain Tuas Yang Mudah Dan Nyaman Dioperasikan." },
  { "en": "Mengapa Suara Trip MCB Dibuat Keras?", "id": "Sebagai Indikasi Audio Yang Jelas." },
  { "en": "Apa Itu Penandaan Laser Pada Bodi MCB?", "id": "Metode Penandaan Modern Yang Tahan Lama." },
  { "en": "Apa Keuntungan Penandaan Laser Dibanding Cetak Tinta?", "id": "Tidak Bisa Aus Atau Terhapus." },
  { "en": "Apa Itu 'Modular Device'?", "id": "Perangkat Yang Sesuai Standar Modul Rel DIN." },
  { "en": "Apa Keuntungan Perangkat Modular?", "id": "Mudah Digabungkan Dan Diganti." },
  { "en": "Dapatkah MCB Mencegah Tegangan Jatuh (Voltage Drop)?", "id": "Tidak Itu Terkait Ukuran Kabel Dan Jarak." },
  { "en": "Apa Itu Efek Pemanasan Joule?", "id": "Energi Listrik Berubah Menjadi Panas Di Konduktor." },
  { "en": "Bagaimana Efek Pemanasan Joule Berkaitan Dengan MCB?", "id": "MCB Melindungi Dari Pemanasan Joule Berlebih." },
  { "en": "Apa Itu 'Let-Through Energy'?", "id": "Istilah Bahasa Inggris Untuk Energi Let-Through (I²t)." },
  { "en": "Manakah Yang Punya Let-Through Energy Lebih Rendah?", "id": "MCB Dengan Kelas Energi 3." },
  { "en": "Apa Dampak Let-Through Energy Pada Kontak Saklar?", "id": "Dapat Menyebabkan Kontak Meleleh Atau Rusak." },
  { "en": "Apa Itu Uji Ketahanan Kelembaban?", "id": "Menguji Kinerja MCB Dalam Lingkungan Lembab." },
  { "en": "Bagaimana MCB Bisa Gagal Karena Getaran?", "id": "Baut Internal Longgar Atau Kontak Bergetar." },
  { "en": "Apa Itu Fretting Corrosion?", "id": "Korosi Akibat Getaran Mikro Pada Koneksi." },
  { "en": "Bagaimana Mencegah Fretting Corrosion?", "id": "Memastikan Pengencangan Sesuai Torsi." },
  { "en": "Apa Itu Daftar Periksa Instalasi?", "id": "Daftar Untuk Memastikan Semua Langkah Dilakukan Benar." },
  { "en": "Apa Itu Inspeksi Visual?", "id": "Pemeriksaan Pertama Untuk Mencari Tanda Kerusakan." },
  { "en": "Apa Yang Diperiksa Saat Inspeksi Visual MCB?", "id": "Retak Perubahan Warna Dan Kekencangan Terminal." },
  { "en": "Apa Itu Standar Ketenagalistrikan PUIL?", "id": "Persyaratan Umum Instalasi Listrik Di Indonesia." },
  { "en": "Apakah PUIL Mengatur Penggunaan MCB?", "id": "Ya Memberi Panduan Pemilihan Dan Pemasangan." },
  { "en": "Bagaimana PUIL Mengatur Kode Warna Kabel?", "id": "Hitam/Coklat/Abu-Abu Fasa Biru Netral Hijau-Kuning Tanah." },
  { "en": "Apa Itu KHA (Kuat Hantar Arus) Kabel?", "id": "Kemampuan Arus Maksimal Sebuah Kabel." },
  { "en": "Bagaimana Hubungan KHA Kabel Dan Rating MCB?", "id": "Rating MCB Tidak Boleh Melebihi KHA Kabel." },
  { "en": "Mengapa Aturan Ini Sangat Penting?", "id": "Agar Kabel Terlindungi Oleh MCB." },
  { "en": "Apa Yang Terjadi Jika Rating MCB Melebihi KHA?", "id": "Kabel Akan Terbakar Sebelum MCB Trip." },
  { "en": "Bagaimana Cara Menentukan KHA Kabel?", "id": "Lihat Tabel Di Standar PUIL." },
  { "en": "Faktor Apa Yang Mempengaruhi KHA Kabel?", "id": "Ukuran Material Suhu Dan Cara Pemasangan." },
  { "en": "Manakah Yang Lebih Penting Keamanan Atau Keandalan?", "id": "Keamanan Selalu Menjadi Prioritas Utama." },
  { "en": "Bagaimana MCB Berkontribusi Pada Keamanan?", "id": "Mencegah Kebakaran Akibat Masalah Listrik." },
  { "en": "Bagaimana MCB Berkontribusi Pada Keandalan?", "id": "Mengisolasi Gangguan Sehingga Sistem Lain Tetap Jalan." },
  { "en": "Apa Itu Titik Tunggal Kegagalan (Single Point of Failure)?", "id": "Komponen Yang Jika Gagal Merusak Seluruh Sistem." },
  { "en": "Bisakah MCB Utama Menjadi Titik Tunggal Kegagalan?", "id": "Ya Jika Gagal Seluruh Listrik Akan Padam." },
  { "en": "Bagaimana Cara Mitigasi Titik Tunggal Kegagalan?", "id": "Menggunakan Desain Redundan Atau Komponen Berkualitas." }



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
