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


  { "en": "Apa Satuan Dasar Dari Kuat Arus Listrik?", "id": "Ampere (A)." },
  { "en": "Apa Satuan Dasar Dari Beda Potensial Listrik?", "id": "Volt (V)." },
  { "en": "Apa Satuan Dasar Dari Nilai Hambatan Listrik?", "id": "Ohm (Ω)." },
  { "en": "Apa Rumus Untuk Menghitung Nilai Daya Listrik?", "id": "P = V x I." },
  { "en": "Siapa Nama Penemu Hukum Dasar Rangkaian Listrik?", "id": "Georg Simon Ohm." },
  { "en": "Apa Yang Didefinisikan Sebagai Arus Searah (DC)?", "id": "Arus Mengalir Satu Arah." },
  { "en": "Apa Yang Didefinisikan Sebagai Arus Bolak Balik (AC)?", "id": "Arus Berubah Arah Periodik." },
  { "en": "Komponen Apa Yang Berfungsi Membatasi Arus?", "id": "Resistor." },
  { "en": "Apa Satuan Kapasitas Penyimpanan Muatan Kapasitor?", "id": "Farad (F)." },
  { "en": "Apa Satuan Yang Digunakan Untuk Nilai Induktansi?", "id": "Henry (H)." },
  { "en": "Bagaimana Rumus Hukum Ohm Secara Matematis Dituliskan?", "id": "V = I x R." },
  { "en": "Apa Nama Alat Ukur Kuat Arus Dalam Rangkaian?", "id": "Amperemeter." },
  { "en": "Apa Nama Alat Ukur Tegangan Dalam Rangkaian?", "id": "Voltmeter." },
  { "en": "Apa Nama Alat Ukur Hambatan Dalam Rangkaian?", "id": "Ohmmeter." },
  { "en": "Apa Kepanjangan Dari Komponen Dioda Light Emitting Diode (LED)?", "id": "Dioda Pemancar Cahaya." },
  { "en": "Apa Fungsi Utama Komponen Transistor Dalam Elektronika?", "id": "Sebagai Saklar, Atau Penguat." },
  { "en": "Bagaimana Karakteristik Hambatan Total Rangkaian Seri?", "id": "Penjumlahan Semua Hambatan." },
  { "en": "Bagaimana Karakteristik Tegangan Pada Rangkaian Paralel?", "id": "Tegangan Semua Komponen Sama." },
  { "en": "Komponen Apa Yang Menyimpan Energi Dalam Bentuk Medan Listrik?", "id": "Kapasitor." },
  { "en": "Komponen Apa Yang Menyimpan Energi Dalam Bentuk Medan Magnet?", "id": "Induktor." },
  { "en": "Apa Itu Konduktor Dalam Dasar Teknik Elektro?", "id": "Bahan Penghantar Arus Listrik." },
  { "en": "Apa Itu Isolator Dalam Dasar Teknik Elektro?", "id": "Bahan Penghambat Arus Listrik." },
  { "en": "Contoh Bahan Apa Yang Termasuk Semi Konduktor?", "id": "Silikon, Germanium." },
  { "en": "Bagaimana Aliran Arus Konvensional Dari Sumber Tegangan?", "id": "Dari Positif Ke Negatif." },
  { "en": "Apa Yang Diukur Oleh Wattmeter Dalam Rangkaian?", "id": "Daya Listrik." },
  { "en": "Apa Itu Frekuensi Dalam Konsep Arus Bolak Balik (AC)?", "id": "Jumlah Siklus Per Detik." },
  { "en": "Apa Satuan Standar Internasional (SI) Untuk Frekuensi?", "id": "Hertz (Hz)." },
  { "en": "Apa Fungsi Utama Trafo Dalam Sistem Kelistrikan?", "id": "Mengubah Level Tegangan." },
  { "en": "Prinsip Kerja Apa Yang Digunakan Oleh Trafo?", "id": "Induksi Elektromagnetik." },
  { "en": "Apa Nama Lain Dari Hambatan Listrik Total?", "id": "Impedansi." },
  { "en": "Apa Nama Fenomena Penundaan Arus Oleh Induktor?", "id": "Reaktansi Induktif." },
  { "en": "Apa Nama Fenomena Penentangan Tegangan Oleh Kapasitor?", "id": "Reaktansi Kapasitif." },
  { "en": "Apa Yang Dilakukan Dioda Terhadap Arus Bolak Balik (AC)?", "id": "Menyearahkan Arus." },
  { "en": "Berapa Jumlah Kaki Minimum Pada Sebuah Transistor Bipolar?", "id": "Tiga Kaki." },
  { "en": "Apa Nama Tiga Kaki Pada Komponen Transistor BJT?", "id": "Kolektor, Basis, Emitor." },
  { "en": "Apa Kepanjangan Dari Istilah BJT Pada Transistor?", "id": "Bipolar Junction Transistor." },
  { "en": "Apa Fungsi Grounding Atau Pentanahan Dalam Kelistrikan?", "id": "Menyalurkan Kelebihan Arus Ke Tanah." },
  { "en": "Apa Fungsi Utama Dari Sekering (Fuse) Keselamatan?", "id": "Melindungi Dari Arus Berlebih." },
  { "en": "Bagaimana Pemasangan Amperemeter Di Dalam Rangkaian?", "id": "Dipasang Secara Seri." },
  { "en": "Bagaimana Pemasangan Voltmeter Di Dalam Rangkaian?", "id": "Dipasang Secara Paralel." },
  { "en": "Apa Istilah Untuk Menghitung Total Energi Listrik Terpakai?", "id": "Energi Aktif." },
  { "en": "Apa Satuan Untuk Energi Listrik Yang Sering Digunakan?", "id": "Joule." },
  { "en": "Apa Kepanjangan Dari Istilah Kilo Watt Hour (kWh)?", "id": "Kilo Watt Jam." },
  { "en": "Alat Apa Yang Biasa Digunakan Untuk Melihat Bentuk Gelombang?", "id": "Osiloskop." },
  { "en": "Apa Nama Titik Hubung Dalam Diagram Rangkaian Listrik?", "id": "Node." },
  { "en": "Apa Nama Jalur Tertutup Dalam Diagram Rangkaian Listrik?", "id": "Loop." },
  { "en": "Apa Hukum Dasar Yang Berkaitan Dengan Node Rangkaian?", "id": "Hukum Arus Kirchhoff (KCL)." },
  { "en": "Apa Hukum Dasar Yang Berkaitan Dengan Loop Rangkaian?", "id": "Hukum Tegangan Kirchhoff (KVL)." },
  { "en": "Bagaimana Bunyi Sederhana Hukum Tegangan Kirchhoff (KVL)?", "id": "Jumlah Tegangan Loop Tertutup Nol." },
  { "en": "Bagaimana Bunyi Sederhana Hukum Arus Kirchhoff (KCL)?", "id": "Arus Masuk Sama Dengan Keluar." },
  { "en": "Apa Yang Dimaksud Dengan Nilai Efektif Arus Bolak Balik (AC)?", "id": "Root Mean Square (RMS)." },
  { "en": "Apa Nama Alat Ukur Yang Dapat Mengukur Arus, Tegangan, Dan Hambatan?", "id": "Multimeter." },
  { "en": "Apa Fungsi Utama Sebuah Saklar (Switch) Dalam Rangkaian?", "id": "Menghubungkan Atau Memutuskan Rangkaian." },
  { "en": "Apa Yang Terjadi Pada Tegangan Dalam Rangkaian Seri?", "id": "Tegangan Terbagi." },
  { "en": "Apa Yang Terjadi Pada Arus Dalam Rangkaian Paralel?", "id": "Arus Terbagi." },
  { "en": "Bagaimana Resistor Diberi Kode Nilai Pada Fisiknya?", "id": "Dengan Kode Warna." },
  { "en": "Apa Nama Lain Dari Kondensator Dalam Istilah Elektro?", "id": "Kapasitor." },
  { "en": "Dalam Rangkaian DC, Bagaimana Sifat Induktor Saat Arus Stabil?", "id": "Seperti Kawat Pendek." },
  { "en": "Dalam Rangkaian DC, Bagaimana Sifat Kapasitor Saat Arus Stabil?", "id": "Seperti Rangkaian Terbuka." },
  { "en": "Apa Yang Disebut Dengan Efek Kulit (Skin Effect) Pada Konduktor?", "id": "Arus Mengalir Di Permukaan." },
  { "en": "Apa Fungsi Utama Dari Rectifier Dalam Rangkaian Elektronika?", "id": "Mengubah AC Menjadi DC." },
  { "en": "Komponen Apa Yang Umum Digunakan Dalam Sirkuit Rectifier?", "id": "Dioda." },
  { "en": "Apa Kepanjangan Dari Komponen Diode Zener Diode (ZD)?", "id": "Dioda Zener." },
  { "en": "Apa Kepanjangan Dari Istilah Power Factor (PF) Dalam Kelistrikan?", "id": "Faktor Daya." },
  { "en": "Apa Nama Daya Yang Sebenarnya Dikonversi Menjadi Kerja Nyata?", "id": "Daya Aktif." },
  { "en": "Apa Nama Daya Yang Dipertukarkan Antara Sumber Dan Beban Reaktif?", "id": "Daya Reaktif." },
  { "en": "Apa Nama Satuan Untuk Daya Reaktif Dalam Kelistrikan?", "id": "Volt Ampere Reaktif." },
  { "en": "Apa Nama Satuan Untuk Daya Aktif Dalam Kelistrikan?", "id": "Watt." },
  { "en": "Apa Itu Resistivitas Suatu Bahan Penghantar Listrik?", "id": "Hambatan Jenis Bahan." },
  { "en": "Bagaimana Resistivitas Bahan Logam Dipengaruhi Suhu?", "id": "Akan Meningkat." },
  { "en": "Apa Yang Dimaksud Dengan Rangkaian Terbuka (Open Circuit)?", "id": "Hambatan Tak Terhingga." },
  { "en": "Apa Yang Dimaksud Dengan Hubungan Singkat (Short Circuit)?", "id": "Hambatan Mendekati Nol." },
  { "en": "Apa Yang Terjadi Pada Arus Saat Hubungan Singkat Terjadi?", "id": "Arus Menjadi Sangat Besar." },
  { "en": "Apa Fungsi Filter Dalam Rangkaian Rectifier?", "id": "Menghaluskan Rippel Tegangan DC." },
  { "en": "Apa Komponen Yang Sering Digunakan Sebagai Filter Dalam Rectifier?", "id": "Kapasitor." },
  { "en": "Apa Itu Konversi Energi Pada Generator Listrik?", "id": "Mekanik Menjadi Listrik." },
  { "en": "Apa Itu Konversi Energi Pada Motor Listrik?", "id": "Listrik Menjadi Mekanik." },
  { "en": "Apa Nama Rotor Pada Generator Arus Searah (DC)?", "id": "Komutator." },
  { "en": "Apa Nama Rotor Pada Generator Arus Bolak Balik (AC)?", "id": "Cincin Slip." },
  { "en": "Apa Yang Dimaksud Dengan Tahanan Input (Input Resistance)?", "id": "Hambatan Dilihat Dari Sumber." },
  { "en": "Apa Itu Tahanan Keluaran (Output Resistance)?", "id": "Hambatan Dilihat Dari Beban." },
  { "en": "Bagaimana Simbol Kapasitor Terpolarisasi Digambarkan?", "id": "Terdapat Tanda Positif Atau Negatif." },
  { "en": "Apa Yang Dimaksud Dengan Fasa (Phase) Dalam Listrik AC?", "id": "Sudut Pergeseran Bentuk Gelombang." },
  { "en": "Berapa Besar Sudut Fasa Ideal Untuk Daya Aktif Maksimum?", "id": "Nol Derajat." },
  { "en": "Komponen Apa Yang Menyebabkan Sudut Fasa Tertinggal (Lagging)?", "id": "Induktor." },
  { "en": "Komponen Apa Yang Menyebabkan Sudut Fasa Mendahului (Leading)?", "id": "Kapasitor." },
  { "en": "Apa Tujuan Utama Melakukan Koreksi Faktor Daya (PF)?", "id": "Mendekatkan Faktor Daya Ke Satu." },
  { "en": "Komponen Apa Yang Digunakan Untuk Koreksi Faktor Daya (PF)?", "id": "Kapasitor." },
  { "en": "Apa Kepanjangan Dari Istilah Switch Mode Power Supply (SMPS)?", "id": "Catu Daya Mode Saklar." },
  { "en": "Apa Fungsi Utama Power Supply Dalam Elektronika?", "id": "Menyediakan Sumber Daya Listrik." },
  { "en": "Apa Fungsi Regulator Tegangan (Voltage Regulator) Dalam Sirkuit?", "id": "Menjaga Tegangan Keluaran Stabil." },
  { "en": "Apa Yang Dimaksud Dengan Efisiensi Suatu Sistem Listrik?", "id": "Daya Keluar Dibanding Daya Masuk." },
  { "en": "Bagaimana Hubungan Daya, Energi, Dan Waktu Secara Matematis?", "id": "Daya Adalah Energi Dibagi Waktu." },
  { "en": "Apa Jenis Hambatan Yang Dipengaruhi Oleh Frekuensi Sinyal?", "id": "Impedansi." },
  { "en": "Apa Yang Dimaksud Dengan Sinyal Analog Dalam Elektro?", "id": "Sinyal Kontinu." },
  { "en": "Apa Yang Dimaksud Dengan Sinyal Digital Dalam Elektro?", "id": "Sinyal Diskret." },
  { "en": "Apa Representasi Angka Untuk Logika Satu (High) Dalam Digital?", "id": "Lima Volt." },
  { "en": "Apa Representasi Angka Untuk Logika Nol (Low) Dalam Digital?", "id": "Nol Volt." },
  { "en": "Apa Kepanjangan Dari Istilah Pulse Width Modulation (PWM)?", "id": "Modulasi Lebar Pulsa." },
  { "en": "Apa Nama Dasar Dari Sifat Bahan Yang Menghambat Listrik?", "id": "Resistansi." },
  { "en": "Apa Nama Bahan Dasar Resistor Fixed Umumnya?", "id": "Bahan Itu Adalah Karbon." },
  { "en": "Apa Fungsi Kapasitor Dalam Rangkaian Pengatur Waktu?", "id": "Menyimpan Energi Sementara." },
  { "en": "Apa Nama Alat Ukur Resistansi Yang Lebih Akurat?", "id": "Jembatan Wheatstone." },
  { "en": "Berapa Nilai Sudut Fasa Murni Untuk Resistor?", "id": "Nol Derajat." },
  { "en": "Apa Kepanjangan Dari Komponen Dioda Schottky Diode (SD)?", "id": "Dioda Schottky." },
  { "en": "Apa Nama Bahan Semikonduktor Paling Sering Dipakai?", "id": "Silikon." },
  { "en": "Apa Nama Lain Untuk Arus Bocor Pada Transistor?", "id": "Arus Kolektor Basis." },
  { "en": "Apa Itu Tegangan Breakdown Pada Komponen Dioda Zener?", "id": "Tegangan Regulator Stabil." },
  { "en": "Apa Itu Jeda Waktu Dalam Konsep Rangkaian R-C?", "id": "Konstanta Waktu (τ)." },
  { "en": "Bagaimana Rumus Untuk Mencari Reaktansi Kapasitif?", "id": "Xc = 1 / (2πfC)." },
  { "en": "Bagaimana Rumus Untuk Mencari Reaktansi Induktif?", "id": "XL = 2πfL." },
  { "en": "Apa Yang Dimaksud Dengan Konduktansi Suatu Bahan?", "id": "Kemampuan Menghantar Listrik." },
  { "en": "Apa Satuan Dasar Yang Digunakan Untuk Konduktansi?", "id": "Siemens (S)." },
  { "en": "Apa Fungsi Dari Penguat Operasional (Op Amp)?", "id": "Menguatkan Sinyal." },
  { "en": "Berapa Jumlah Kaki Minimum Pada Op Amp Umum?", "id": "Lima Kaki." },
  { "en": "Apa Itu Saturasi Pada Pengoperasian Transistor?", "id": "Arus Kolektor Maksimal." },
  { "en": "Apa Itu Cut Off Pada Pengoperasian Transistor?", "id": "Arus Basis Nol." },
  { "en": "Apa Nama Hambatan Dalam Mesin Listrik Berputar?", "id": "Impedansi Sinkron." },
  { "en": "Apa Fungsi Sikat (Brush) Pada Motor DC?", "id": "Menghubungkan Ke Komutator." },
  { "en": "Apa Jenis Magnet Yang Digunakan Pada Stator Motor?", "id": "Magnet Permanen Atau Elektromagnet." },
  { "en": "Apa Fungsi Dari Motor Starter Pada Mobil?", "id": "Memutar Mesin Pertama Kali." },
  { "en": "Apa Itu Efek Hall Dalam Ilmu Fisika Elektro?", "id": "Timbulnya Beda Potensial Melintang." },
  { "en": "Apa Nama Satuan Untuk Kerapatan Fluks Magnetik?", "id": "Tesla (T)." },
  { "en": "Apa Nama Satuan Untuk Jumlah Fluks Magnetik Total?", "id": "Weber (Wb)." },
  { "en": "Apa Itu Histeresis Dalam Inti Magnetik Trafo?", "id": "Keterlambatan Magnetisasi Dan Demagnetisasi." },
  { "en": "Apa Kepanjangan Dari Komponen Diode Avalanche Diode (AD)?", "id": "Dioda Avalanche." },
  { "en": "Bagaimana Resistor Dapat Menghasilkan Panas?", "id": "Karena Efek Joule." },
  { "en": "Apa Itu Kawat Netral (Neutral Wire) Dalam Kelistrikan AC?", "id": "Titik Potensial Nol." },
  { "en": "Apa Itu Kawat Fasa (Phase Wire) Dalam Kelistrikan AC?", "id": "Kawat Bertegangan Tinggi." },
  { "en": "Apa Fungsi Utama Dari Thyristor Dalam Sirkuit Daya?", "id": "Sebagai Saklar Elektronik Daya." },
  { "en": "Apa Kepanjangan Dari Komponen Silicon Controlled Rectifier (SCR)?", "id": "Penyearah Terkontrol Silikon." },
  { "en": "Berapa Nilai Tegangan Standar Untuk Rumah Tangga Di Indonesia?", "id": "Dua Ratus Dua Puluh Volt (220 V)." },
  { "en": "Apa Itu Tegangan Puncak (Peak Voltage) Listrik AC?", "id": "Nilai Tegangan Maksimum." },
  { "en": "Bagaimana Tegangan Puncak (Vp) Berhubungan Dengan Nilai Efektif (VRMS)?", "id": "Vp = VRMS x √2." },
  { "en": "Apa Fungsi Utama Dari Filter Low Pass (LPF)?", "id": "Meneruskan Frekuensi Rendah." },
  { "en": "Apa Fungsi Utama Dari Filter High Pass (HPF)?", "id": "Meneruskan Frekuensi Tinggi." },
  { "en": "Apa Komponen Yang Dapat Digunakan Untuk Membuat Filter Pasif?", "id": "Resistor, Kapasitor, Induktor." },
  { "en": "Apa Itu Istilah Bandwidth (Lebar Pita)?", "id": "Rentang Frekuensi Operasi." },
  { "en": "Apa Itu Noise Dalam Konteks Sinyal Elektronik?", "id": "Sinyal Yang Tidak Diinginkan." },
  { "en": "Apa Istilah Untuk Penyebaran Daya Listrik Jarak Jauh?", "id": "Transmisi Daya." },
  { "en": "Mengapa Tegangan Harus Ditingkatkan Saat Transmisi Daya?", "id": "Mengurangi Kerugian Daya." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Direct Current (HVDC)?", "id": "Arus Searah Tegangan Tinggi." },
  { "en": "Apa Itu Kompensasi Daya Reaktif Dalam Sistem Kelistrikan?", "id": "Menambahkan Kapasitor Atau Induktor." },
  { "en": "Apa Satuan Dasar Dari Muatan Listrik (Electric Charge)?", "id": "Coulomb (C)." },
  { "en": "Berapa Muatan Yang Dimiliki Oleh Satu Elektron?", "id": "1,602 x 10⁻¹⁹ Coulomb." },
  { "en": "Apa Yang Dimaksud Dengan Kecepatan Drift Elektron?", "id": "Kecepatan Rata Rata Elektron." },
  { "en": "Apa Itu Potensial Listrik (Electric Potential)?", "id": "Energi Potensial Per Muatan." },
  { "en": "Apa Kepanjangan Dari Istilah Lithium Ion (Li-Ion) Pada Baterai?", "id": "Baterai Ion Litium." },
  { "en": "Bagaimana Hubungan Seri Mempengaruhi Tegangan Baterai?", "id": "Tegangan Total Dijumlahkan." },
  { "en": "Bagaimana Hubungan Paralel Mempengaruhi Kapasitas Baterai?", "id": "Kapasitas Total Dijumlahkan." },
  { "en": "Apa Nama Dasar Dari Bahan Yang Digunakan Sebagai Penggerak Magnetik?", "id": "Ferromagnetik." },
  { "en": "Apa Itu Permeabilitas Magnetik Suatu Bahan?", "id": "Kemampuan Melewatkan Garis Magnet." },
  { "en": "Apa Kepanjangan Dari Komponen Diode PIN Diode (PND)?", "id": "Dioda P I N." },
  { "en": "Apa Fungsi Dari Resistor Variabel Atau Potensiometer?", "id": "Mengubah Hambatan Secara Manual." },
  { "en": "Apa Fungsi Dari Termistor Dalam Rangkaian Pengendali?", "id": "Mengubah Hambatan Sesuai Suhu." },
  { "en": "Apa Fungsi Dari Light Dependent Resistor (LDR)?", "id": "Mengubah Hambatan Sesuai Cahaya." },
  { "en": "Apa Kepanjangan Dari Istilah Integrated Circuit (IC)?", "id": "Sirkuit Terpadu." },
  { "en": "Apa Fungsi Utama Dari Gerbang Logika (Logic Gate)?", "id": "Melakukan Operasi Boolean." },
  { "en": "Apa Nama Gerbang Logika Yang Menghasilkan Logika Nol Hanya Saat Semua Inputnya Satu?", "id": "Gerbang AND." },
  { "en": "Apa Nama Gerbang Logika Yang Menghasilkan Logika Satu Jika Salah Satu Inputnya Satu?", "id": "Gerbang OR." },
  { "en": "Apa Nama Gerbang Logika Yang Hanya Memiliki Satu Input Saja?", "id": "Gerbang NOT." },
  { "en": "Apa Kepanjangan Dari Istilah Flip Flop (FF) Dalam Elektronika Digital?", "id": "Bistabil Multivibrator." },
  { "en": "Apa Fungsi Utama Dari Komponen Induktor Dalam Catu Daya DC?", "id": "Membatasi Perubahan Arus." },
  { "en": "Apa Kepanjangan Dari Istilah Impedance Matching (IM)?", "id": "Pencocokan Impedansi." },
  { "en": "Apa Tujuan Pencocokan Impedansi (IM) Dalam Rangkaian?", "id": "Transfer Daya Maksimum." },
  { "en": "Apa Nama Konsep Tentang Perambatan Gelombang Listrik?", "id": "Saluran Transmisi." },
  { "en": "Apa Kepanjangan Dari Istilah Root Mean Square (RMS)?", "id": "Akar Rata Rata Kuadrat." },
  { "en": "Apa Yang Dimaksud Dengan Nilai Rata Rata (Average Value) Listrik AC?", "id": "Nol, Untuk Gelombang Sinus Penuh." },
  { "en": "Apa Itu Komutasi Dalam Mesin Listrik DC?", "id": "Proses Pembalikan Arus Kumparan." },
  { "en": "Apa Itu Belitan Lap (Lap Winding) Pada Motor DC?", "id": "Belitan Seri Paralel." },
  { "en": "Apa Itu Belitan Gelombang (Wave Winding) Pada Motor DC?", "id": "Belitan Seri." },
  { "en": "Apa Yang Dimaksud Dengan Kecepatan Sinkron Pada Mesin AC?", "id": "Kecepatan Medan Magnet Stator." },
  { "en": "Apa Itu Slip Pada Motor Induksi AC?", "id": "Perbedaan Kecepatan Sinkron Rotor." },
  { "en": "Apa Kepanjangan Dari Istilah Variable Frequency Drive (VFD)?", "id": "Penggerak Frekuensi Variabel." },
  { "en": "Apa Fungsi Utama VFD Dalam Sistem Motor Listrik?", "id": "Mengontrol Kecepatan Motor." },
  { "en": "Apa Perbedaan Utama Arus Searah (DC) Dan Arus Bolak Balik (AC) Dalam Distribusi?", "id": "AC Lebih Mudah Diubah Tegangan." },
  { "en": "Apa Yang Dimaksud Dengan Penguatan Arus (Current Gain) Pada Transistor?", "id": "Beta (β)." },
  { "en": "Apa Fungsi Feedback Dalam Rangkaian Penguat Operasional (Op Amp)?", "id": "Menstabilkan Penguatan." },
  { "en": "Apa Itu Sinyal Balik Positif (Positive Feedback)?", "id": "Membuat Osilasi." },
  { "en": "Apa Itu Sinyal Balik Negatif (Negative Feedback)?", "id": "Menstabilkan Penguat." },
  { "en": "Apa Kepanjangan Dari Istilah System On Chip (SoC)?", "id": "Sistem Dalam Chip." },
  { "en": "Apa Itu Mikro Kontroler Dalam Sistem Embedded?", "id": "Komputer Mini Pada Chip." },
  { "en": "Apa Kepanjangan Dari Istilah Universal Serial Bus (USB)?", "id": "Bus Serial Universal." },
  { "en": "Apa Itu Modulasi Dalam Komunikasi Elektronik?", "id": "Proses Menumpang Sinyal." },
  { "en": "Apa Kepanjangan Dari Istilah Amplitude Modulation (AM)?", "id": "Modulasi Amplitudo." },
  { "en": "Apa Kepanjangan Dari Istilah Frequency Modulation (FM)?", "id": "Modulasi Frekuensi." },
  { "en": "Apa Itu Spektrum Frekuensi Dalam Sinyal Elektro?", "id": "Jangkauan Frekuensi Sinyal." },
  { "en": "Apa Itu Kode Biner (Binary Code) Dalam Digital?", "id": "Bahasa Komputer Satu Dan Nol." },
  { "en": "Berapa Jumlah Bit Dalam Satu Byte Umumnya?", "id": "Delapan Bit." },
  { "en": "Apa Kepanjangan Dari Istilah Read Only Memory (ROM)?", "id": "Memori Hanya Baca." },
  { "en": "Apa Kepanjangan Dari Istilah Random Access Memory (RAM)?", "id": "Memori Akses Acak." },
  { "en": "Apa Yang Terjadi Pada Data Dalam RAM Saat Daya Hilang?", "id": "Data Hilang." },
  { "en": "Apa Yang Dimaksud Dengan Sinkronisasi Dalam Rangkaian Digital?", "id": "Menyelaraskan Sinyal Waktu." },
  { "en": "Apa Nama Garis Khayal Yang Melintasi Medan Magnet?", "id": "Garis Fluks Magnet." },
  { "en": "Apa Fungsi Kapasitor Dalam Rangkaian Pembagi Tegangan?", "id": "Penyaring Sinyal AC." },
  { "en": "Apa Nama Bahan Dasar Untuk Membuat Induktor?", "id": "Kawat Berisolasi." },
  { "en": "Apa Itu Reluktansi Dalam Konteks Rangkaian Magnetik?", "id": "Hambatan Terhadap Fluks Magnet." },
  { "en": "Apa Satuan Dasar Yang Digunakan Untuk Reluktansi?", "id": "Henry Kebalikan (H⁻¹)." },
  { "en": "Apa Itu P-N Junction Pada Dioda?", "id": "Pertemuan Semikonduktor Tipe P Dan N." },
  { "en": "Apa Nama Daerah Bebas Muatan Pada Dioda?", "id": "Daerah Deplesi." },
  { "en": "Apa Itu Bias Maju (Forward Bias) Pada Dioda?", "id": "Membuat Dioda Menghantar." },
  { "en": "Apa Itu Bias Mundur (Reverse Bias) Pada Dioda?", "id": "Membuat Dioda Menghambat." },
  { "en": "Apa Jenis Dioda Yang Digunakan Untuk Menstabilkan Tegangan?", "id": "Dioda Zener." },
  { "en": "Apa Kepanjangan Dari Komponen Field Effect Transistor (FET)?", "id": "Transistor Efek Medan." },
  { "en": "Apa Keuntungan Utama FET Dibanding Transistor Bipolar (BJT)?", "id": "Hambatan Input Sangat Tinggi." },
  { "en": "Apa Nama Tiga Kaki Pada Komponen Transistor FET?", "id": "Source, Drain, Dan Gate." },
  { "en": "Apa Itu Gerbang Logika Eksklusif OR (XOR)?", "id": "Output Satu Jika Input Beda." },
  { "en": "Apa Itu Gerbang Logika Eksklusif NOR (XNOR)?", "id": "Output Satu Jika Input Sama." },
  { "en": "Apa Fungsi Encoder Dalam Sirkuit Digital?", "id": "Mengubah Input Desimal Ke Biner." },
  { "en": "Apa Fungsi Decoder Dalam Sirkuit Digital?", "id": "Mengubah Input Biner Ke Desimal." },
  { "en": "Apa Itu Multiplexer (MUX) Dalam Elektronika Digital?", "id": "Memilih Banyak Input Ke Satu Output." },
  { "en": "Apa Kepanjangan Dari Istilah Phase Locked Loop (PLL)?", "id": "Penguncian Fasa Lingkaran." },
  { "en": "Apa Fungsi Utama PLL Dalam Sirkuit Komunikasi?", "id": "Membangkitkan Frekuensi Stabil." },
  { "en": "Apa Jenis Trafo Yang Mengurangi Tegangan Keluaran?", "id": "Trafo Step Down." },
  { "en": "Apa Jenis Trafo Yang Menaikkan Tegangan Keluaran?", "id": "Trafo Step Up." },
  { "en": "Apa Yang Dimaksud Dengan Inti Udara (Air Core) Pada Trafo?", "id": "Tidak Menggunakan Inti Ferromagnetik." },
  { "en": "Apa Itu Kerugian Tembaga (Copper Losses) Pada Trafo?", "id": "Kerugian Akibat Hambatan Belitan." },
  { "en": "Apa Itu Kerugian Inti (Core Losses) Pada Trafo?", "id": "Kerugian Akibat Histeresis Dan Eddy Current." },
  { "en": "Apa Nama Prinsip Dasar Pengoperasian Generator Listrik?", "id": "Hukum Faraday." },
  { "en": "Apa Nama Prinsip Dasar Pengoperasian Motor Listrik?", "id": "Hukum Lorentz." },
  { "en": "Apa Kepanjangan Dari Istilah Alternating Current Generator (AC Generator)?", "id": "Generator Arus Bolak Balik." },
  { "en": "Apa Kepanjangan Dari Istilah Direct Current Generator (DC Generator)?", "id": "Generator Arus Searah." },
  { "en": "Apa Fungsi Komponen Rotor Pada Mesin Listrik?", "id": "Bagian Yang Berputar." },
  { "en": "Apa Fungsi Komponen Stator Pada Mesin Listrik?", "id": "Bagian Yang Diam." },
  { "en": "Apa Kepanjangan Dari Istilah Three Phase (3-Phase) Dalam Kelistrikan?", "id": "Tiga Fasa." },
  { "en": "Berapa Sudut Fasa Antara Tiap Fasa Pada Sistem Tiga Fasa?", "id": "Seratus Dua Puluh Derajat (120°)." },
  { "en": "Apa Itu Hubungan Bintang (Star Connection) Dalam Tiga Fasa?", "id": "Titik Netral Bersama." },
  { "en": "Apa Itu Hubungan Segitiga (Delta Connection) Dalam Tiga Fasa?", "id": "Rangkaian Tertutup Antar Fasa." },
  { "en": "Apa Yang Dimaksud Dengan Tegangan Line To Line Dalam Tiga Fasa?", "id": "Tegangan Antara Dua Fasa." },
  { "en": "Apa Yang Dimaksud Dengan Tegangan Line To Neutral Dalam Tiga Fasa?", "id": "Tegangan Antara Fasa Dan Netral." },
  { "en": "Apa Peran Utama Sistem Proteksi Dalam Kelistrikan?", "id": "Melindungi Peralatan Dan Manusia." },
  { "en": "Apa Alat Yang Digunakan Untuk Mendeteksi Arus Bocor Ke Tanah?", "id": "Earth Leakage Circuit Breaker (ELCB)." },
  { "en": "Apa Kepanjangan Dari Istilah Molded Case Circuit Breaker (MCCB)?", "id": "Pemutus Sirkuit Kotak Cetakan." },
  { "en": "Apa Fungsi Utama Dari Time Domain Reflectometer (TDR)?", "id": "Mendeteksi Kerusakan Kabel." },
  { "en": "Apa Itu Termokopel Dalam Konteks Sensor?", "id": "Sensor Pengukur Suhu." },
  { "en": "Apa Itu Piezoelektrik Dalam Konteks Sensor?", "id": "Mengubah Tekanan Menjadi Listrik." },
  { "en": "Apa Itu Fotokonduktivitas Dalam Konteks Sensor Cahaya?", "id": "Hambatan Berubah Karena Cahaya." },
  { "en": "Apa Kepanjangan Dari Istilah High Pass Filter (HPF)?", "id": "Penyaring Lolos Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Low Pass Filter (LPF)?", "id": "Penyaring Lolos Rendah." },
  { "en": "Apa Fungsi Dari Filter Band Pass (BPF)?", "id": "Meloloskan Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Frekuensi Cut Off (Titik Potong) Filter?", "id": "Frekuensi Dimana Daya Turun Setengah." },
  { "en": "Apa Nilai Hambatan Ideal Untuk Kawat Penghantar?", "id": "Nol Ohm." },
  { "en": "Apa Nilai Hambatan Ideal Untuk Isolator?", "id": "Tak Terhingga." },
  { "en": "Apa Yang Dimaksud Dengan Bahan Dielektrik?", "id": "Bahan Isolasi Pada Kapasitor." },
  { "en": "Apa Konstanta Fisika Untuk Permitivitas Ruang Hampa?", "id": "Permitivitas Udara (ε₀)." },
  { "en": "Apa Itu Daya Semu (Apparent Power) Dalam Listrik AC?", "id": "Perkalian Tegangan RMS Dan Arus RMS." },
  { "en": "Apa Satuan Yang Digunakan Untuk Daya Semu (Apparent Power)?", "id": "Volt Ampere (VA)." },
  { "en": "Bagaimana Hubungan Daya Aktif, Reaktif, Dan Semu?", "id": "Hubungan Geometris (Segitiga Daya)." },
  { "en": "Apa Itu Regulasi Tegangan (Voltage Regulation)?", "id": "Perubahan Tegangan Dari Beban Penuh Ke Kosong." },
  { "en": "Kapan Terjadi Transfer Daya Maksimum Dalam Rangkaian DC?", "id": "Hambatan Beban Sama Dengan Sumber." },
  { "en": "Apa Jenis Rangkaian Dasar Yang Digunakan Pada Charger Telepon Genggam?", "id": "Rectifier." },
  { "en": "Apa Fungsi Kapasitor Dalam Rangkaian Penyearah Gelombang Penuh?", "id": "Mengurangi Rippel." },
  { "en": "Apa Itu Jembatan Penyearah (Bridge Rectifier)?", "id": "Rangkaian Empat Dioda." },
  { "en": "Apa Kepanjangan Dari Komponen Light Emitting Diode (LED)?", "id": "Dioda Pemancar Cahaya." },
  { "en": "Apa Keuntungan Utama Menggunakan LED Dibanding Lampu Pijar?", "id": "Lebih Efisien Dan Tahan Lama." },
  { "en": "Apa Nama Bahan Dasar Pembuat LED Warna Merah?", "id": "Gallium Arsenide Fosfida (GaAsP)." },
  { "en": "Apa Yang Dimaksud Dengan Osilasi Pada Rangkaian Elektronika?", "id": "Sinyal Berulang Periodik." },
  { "en": "Apa Nama Rangkaian Yang Menghasilkan Gelombang Sinus?", "id": "Osilator Wien Bridge." },
  { "en": "Apa Itu Noise Termal (Thermal Noise) Dalam Rangkaian?", "id": "Kebisingan Akibat Gerak Elektron." },
  { "en": "Apa Kepanjangan Dari Istilah Signal To Noise Ratio (SNR)?", "id": "Rasio Sinyal Terhadap Kebisingan." },
  { "en": "Apa Tujuan Utama Meningkatkan Nilai SNR?", "id": "Kualitas Sinyal Lebih Baik." },
  { "en": "Apa Itu Dekoder Biner Ke Tujuh Segmen (Seven Segment Decoder)?", "id": "Mengubah Biner Ke Tampilan Angka." },
  { "en": "Apa Kepanjangan Dari Istilah Liquid Crystal Display (LCD)?", "id": "Layar Kristal Cair." },
  { "en": "Apa Kepanjangan Dari Istilah Organic Light Emitting Diode (OLED)?", "id": "Dioda Pemancar Cahaya Organik." },
  { "en": "Apa Perbedaan Utama LCD Dan OLED Dalam Tampilan?", "id": "OLED Memancarkan Cahaya Sendiri." },
  { "en": "Apa Itu Sistem Kendali Loop Terbuka (Open Loop Control)?", "id": "Tidak Ada Umpan Balik." },
  { "en": "Apa Itu Sistem Kendali Loop Tertutup (Closed Loop Control)?", "id": "Menggunakan Umpan Balik." },
  { "en": "Apa Fungsi Dari Sensor Pada Sistem Kendali?", "id": "Mengukur Variabel Yang Dikendalikan." },
  { "en": "Apa Kepanjangan Dari Istilah Proportional Integral Derivative (PID)?", "id": "Proporsional Integral Derivatif." },
  { "en": "Apa Fungsi Kontroler PID Dalam Sistem Kendali?", "id": "Mengoreksi Kesalahan Sistem." },
  { "en": "Apa Itu Sistem SCADA Dalam Kontrol Industri?", "id": "Supervisory Control And Data Acquisition." },
  { "en": "Apa Kepanjangan Dari Istilah Programmable Logic Controller (PLC)?", "id": "Pengontrol Logika Terprogram." },
  { "en": "Apa Fungsi Utama PLC Dalam Otomasi Industri?", "id": "Mengontrol Proses Industri." },
  { "en": "Apa Itu Hibrid Motor Dalam Teknologi Otomotif?", "id": "Menggunakan Listrik Dan Bahan Bakar." },
  { "en": "Apa Nama Bagian Komponen Yang Menghasilkan Fluks Medan Magnet Pada Motor?", "id": "Belitan Medan." },
  { "en": "Apa Nama Bagian Komponen Yang Dilalui Arus Dan Menghasilkan Torsi Pada Motor?", "id": "Armatur." },
  { "en": "Apa Itu Komponen Induktor Dalam Konteks Choke Coil?", "id": "Induktor Pembatas Arus." },
  { "en": "Apa Itu Jaringan Komputer Dalam Teknik Elektro?", "id": "Interkoneksi Perangkat." },
  { "en": "Apa Kepanjangan Dari Istilah Ethernet (EHT)?", "id": "Teknologi Jaringan Area Lokal." },
  { "en": "Apa Yang Dimaksud Dengan Protokol Komunikasi?", "id": "Aturan Pertukaran Data." },
  { "en": "Apa Kepanjangan Dari Istilah Wireless Fidelity (Wi-Fi)?", "id": "Fasilitas Nirkabel." },
  { "en": "Apa Itu Pengukuran Non Destruktif (NDT)?", "id": "Pengujian Tanpa Merusak Bahan." },
  { "en": "Apa Itu Dielektrik Breakdown (Tembusan Dielektrik)?", "id": "Isolasi Gagal." },
  { "en": "Apa Nama Bahan Dasar Resistor Variabel Yang Populer?", "id": "Bahan Itu Adalah Keramik." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Elektrolit?", "id": "Penyimpanan Energi Besar." },
  { "en": "Bagaimana Simbol Kapasitor Non Polarisasi Digambarkan?", "id": "Dua Garis Paralel." },
  { "en": "Apa Yang Terjadi Pada Kapasitor Saat Diberi Tegangan AC?", "id": "Melewatkan Arus AC." },
  { "en": "Apa Yang Dimaksud Dengan Q Factor Pada Induktor?", "id": "Faktor Kualitas." },
  { "en": "Apa Itu Impedansi Input Ideal Op Amp?", "id": "Tak Terhingga." },
  { "en": "Apa Itu Impedansi Output Ideal Op Amp?", "id": "Nol Ohm." },
  { "en": "Apa Kepanjangan Dari Komponen Unijunction Transistor (UJT)?", "id": "Transistor Satu Sambungan." },
  { "en": "Apa Fungsi Utama Komponen UJT Dalam Rangkaian?", "id": "Pemicu Untuk Thyristor." },
  { "en": "Apa Nama Bahan Semikonduktor Yang Paling Murni?", "id": "Silikon Intrinsic." },
  { "en": "Apa Itu Doping Dalam Pembuatan Semikonduktor?", "id": "Penambahan Impuritas." },
  { "en": "Apa Itu Semikonduktor Tipe P (P-type)?", "id": "Pembawa Muatan Utama Adalah Hole." },
  { "en": "Apa Itu Semikonduktor Tipe N (N-type)?", "id": "Pembawa Muatan Utama Adalah Elektron." },
  { "en": "Apa Kepanjangan Dari Komponen Metal Oxide Semiconductor Field Effect Transistor (MOSFET)?", "id": "Transistor Efek Medan Semikonduktor Oksida Logam." },
  { "en": "Apa Keunggulan MOSFET Dibandingkan BJT Untuk Switching Cepat?", "id": "Kecepatan Switching Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Analogue To Digital Converter (ADC)?", "id": "Pengubah Analog Ke Digital." },
  { "en": "Apa Kepanjangan Dari Istilah Digital To Analogue Converter (DAC)?", "id": "Pengubah Digital Ke Analog." },
  { "en": "Apa Itu Resolusi Dalam Konversi ADC/DAC?", "id": "Jumlah Bit." },
  { "en": "Apa Itu Latch Dalam Rangkaian Digital?", "id": "Penyimpan Sementara Satu Bit Data." },
  { "en": "Apa Itu Register Dalam Rangkaian Digital?", "id": "Kumpulan Latch." },
  { "en": "Apa Nama Lain Untuk Arus Bocor Pada Rangkaian?", "id": "Arus Stray." },
  { "en": "Apa Fungsi Utama Induktor Dalam Rangkaian Filter?", "id": "Memblokir Frekuensi Tinggi." },
  { "en": "Apa Satuan Dasar Untuk Induktansi Timbal Balik?", "id": "Henry (H)." },
  { "en": "Apa Jenis Trafo Yang Memiliki Jumlah Belitan Primer Dan Sekunder Sama?", "id": "Trafo Isolasi." },
  { "en": "Apa Fungsi Utama Dari Inti Ferit (Ferrite Core) Pada Induktor?", "id": "Meningkatkan Induktansi." },
  { "en": "Apa Yang Dimaksud Dengan Kerugian Edaran Eddy Current (Arus Pusar) Pada Trafo?", "id": "Arus Mengalir Di Dalam Inti." },
  { "en": "Apa Nama Bagian Komponen Yang Menopang Belitan Stator Dan Rotor?", "id": "Rangka Mesin." },
  { "en": "Apa Kepanjangan Dari Istilah Permanent Magnet Direct Current (PMDC) Motor?", "id": "Motor DC Magnet Permanen." },
  { "en": "Apa Jenis Motor AC Yang Paling Sering Digunakan Dalam Industri?", "id": "Motor Induksi Tiga Fasa." },
  { "en": "Apa Yang Dimaksud Dengan Torsi (Torque) Pada Motor?", "id": "Gaya Putar." },
  { "en": "Apa Satuan Yang Digunakan Untuk Mengukur Torsi (Torque)?", "id": "Newton Meter (Nm)." },
  { "en": "Apa Itu Arus Starting Pada Motor Listrik?", "id": "Arus Sangat Tinggi Saat Start." },
  { "en": "Apa Nama Alat Yang Digunakan Untuk Mengukur Kecepatan Putar Motor?", "id": "Takometer." },
  { "en": "Apa Fungsi Alat Ukur Earth Tester (Ground Resistance Tester)?", "id": "Mengukur Tahanan Tanah." },
  { "en": "Apa Fungsi Alat Ukur Megger (Insulation Tester)?", "id": "Mengukur Tahanan Isolasi." },
  { "en": "Apa Itu Sistem Proteksi Overcurrent (Arus Berlebih)?", "id": "Melindungi Dari Arus Melebihi Batas." },
  { "en": "Apa Itu Sistem Proteksi Under Voltage (Tegangan Kurang)?", "id": "Melindungi Dari Tegangan Rendah." },
  { "en": "Apa Itu Sistem Proteksi Reverse Power (Daya Balik)?", "id": "Melindungi Aliran Daya Terbalik." },
  { "en": "Apa Kepanjangan Dari Istilah Supervisory Control And Data Acquisition (SCADA)?", "id": "Kontrol Supervisi Dan Akuisisi Data." },
  { "en": "Apa Fungsi Utama Sensor Suhu Resistive Temperature Detector (RTD)?", "id": "Mengukur Suhu Berdasarkan Hambatan." },
  { "en": "Apa Fungsi Utama Dari Sensor Tekanan?", "id": "Mengukur Gaya Per Satuan Luas." },
  { "en": "Apa Itu Strain Gauge Dalam Konteks Sensor?", "id": "Mengukur Deformasi Bahan." },
  { "en": "Apa Itu Linear Variable Differential Transformer (LVDT)?", "id": "Mengukur Pergeseran Linier." },
  { "en": "Apa Yang Dimaksud Dengan Jitter Dalam Sinyal Digital?", "id": "Variasi Waktu Pulsa." },
  { "en": "Apa Itu Duty Cycle (Siklus Kerja) Dalam Sinyal PWM?", "id": "Rasio Waktu Hidup Dan Periode." },
  { "en": "Apa Kepanjangan Dari Istilah Serial Peripheral Interface (SPI)?", "id": "Antarmuka Periferal Serial." },
  { "en": "Apa Kepanjangan Dari Istilah Inter Integrated Circuit (I²C)?", "id": "Sirkuit Inter Terintegrasi." },
  { "en": "Apa Keuntungan Utama Komunikasi Serial Dibandingkan Paralel?", "id": "Memerlukan Lebih Sedikit Kabel." },
  { "en": "Apa Jenis Memori Yang Digunakan Untuk Menyimpan BIOS Komputer?", "id": "ROM." },
  { "en": "Apa Kepanjangan Dari Istilah Erasable Programmable Read Only Memory (EPROM)?", "id": "ROM Dapat Dihapus Dan Diprogram." },
  { "en": "Apa Yang Digunakan Untuk Menghapus Isi Memori EPROM?", "id": "Sinar Ultra Violet." },
  { "en": "Apa Itu Konsep Multiplexing Dalam Komunikasi?", "id": "Mengirim Banyak Sinyal Melalui Satu Media." },
  { "en": "Apa Itu Demodulasi Dalam Komunikasi Elektronik?", "id": "Mengekstrak Sinyal Informasi." },
  { "en": "Apa Kepanjangan Dari Istilah Phase Modulation (PM)?", "id": "Modulasi Fasa." },
  { "en": "Apa Jenis Sinyal Yang Diperoleh Dari Mikrofon?", "id": "Sinyal Analog." },
  { "en": "Apa Jenis Sinyal Yang Diperoleh Dari Sensor Digital?", "id": "Sinyal Digital." },
  { "en": "Apa Yang Dimaksud Dengan Pemrosesan Sinyal (Signal Processing)?", "id": "Memanipulasi Sinyal." },
  { "en": "Apa Kepanjangan Dari Istilah Digital Signal Processing (DSP)?", "id": "Pemrosesan Sinyal Digital." },
  { "en": "Apa Fungsi Utama Filter Kalman Dalam Pemrosesan Sinyal?", "id": "Memperkirakan Keadaan Sistem." },
  { "en": "Apa Nama Bahan Semikonduktor Yang Bersifat Luminesensi?", "id": "Gallium Arsenide Fosfida (GaAsP)." },
  { "en": "Apa Fungsi Dari Dioda Varactor (Varicap)?", "id": "Kapasitor Yang Dikendalikan Tegangan." },
  { "en": "Apa Itu Resonansi Dalam Rangkaian RLC?", "id": "Reaktansi Induktif Sama Kapasitif." },
  { "en": "Apa Yang Terjadi Pada Impedansi Pada Frekuensi Resonansi Seri?", "id": "Impedansi Minimum." },
  { "en": "Apa Yang Terjadi Pada Impedansi Pada Frekuensi Resonansi Paralel?", "id": "Impedansi Maksimum." },
  { "en": "Apa Nama Hambatan Yang Hanya Dipengaruhi Oleh Resistivitas Dan Dimensi Fisik?", "id": "Hambatan DC (Resistansi)." },
  { "en": "Apa Jenis Kabel Yang Sering Digunakan Untuk Transmisi Data Frekuensi Tinggi?", "id": "Kabel Koaksial." },
  { "en": "Apa Jenis Kabel Yang Sering Digunakan Untuk Saluran Telepon?", "id": "Twisted Pair." },
  { "en": "Apa Itu Kehilangan Dielektrik (Dielectric Loss)?", "id": "Daya Hilang Dalam Isolator." },
  { "en": "Apa Itu Efek Pelindung (Shielding Effect) Pada Kabel?", "id": "Melindungi Dari Gangguan Elektromagnetik." },
  { "en": "Apa Kepanjangan Dari Istilah Fused Disconnect Switch (FDS)?", "id": "Saklar Pemisah Sekering." },
  { "en": "Apa Fungsi Utama Dari Isolator Listrik Pada Saluran Transmisi?", "id": "Memisahkan Konduktor Dari Tanah." },
  { "en": "Apa Itu Sag Konduktor Pada Saluran Transmisi?", "id": "Lengkungan Kabel." },
  { "en": "Apa Nama Alat Yang Digunakan Untuk Mengukur Kekuatan Medan Magnet?", "id": "Gaussmeter." },
  { "en": "Apa Nama Alat Yang Digunakan Untuk Mengukur Tingkat Kebisingan Listrik?", "id": "Noise Meter." },
  { "en": "Apa Fungsi Utama Dari Alat Ukur Spektrum Analyzer?", "id": "Menganalisis Komposisi Frekuensi Sinyal." },
  { "en": "Apa Itu Kerugian Hambatan (Resistive Loss) Dalam Rangkaian?", "id": "Daya Hilang Menjadi Panas." },
  { "en": "Apa Kepanjangan Dari Istilah Ground Fault Circuit Interrupter (GFCI)?", "id": "Penyela Sirkuit Gangguan Tanah." },
  { "en": "Apa Fungsi Utama GFCI Dalam Sistem Kelistrikan Rumah?", "id": "Mencegah Sengatan Listrik." },
  { "en": "Apa Yang Dimaksud Dengan Sistem Tata Surya Fotovoltaik (Photovoltaic/PV)?", "id": "Mengubah Cahaya Matahari Menjadi Listrik." },
  { "en": "Apa Jenis Arus Yang Dihasilkan Panel Surya Secara Langsung?", "id": "Arus Searah (DC)." },
  { "en": "Apa Fungsi Utama Inverter Dalam Sistem Panel Surya?", "id": "Mengubah DC Menjadi AC." },
  { "en": "Apa Yang Dimaksud Dengan Titik Daya Maksimum (Maximum Power Point/MPP)?", "id": "Kombinasi Tegangan Dan Arus Optimal." },
  { "en": "Apa Itu MPPT Dalam Teknologi Panel Surya?", "id": "Pelacak Titik Daya Maksimum." },
  { "en": "Apa Kepanjangan Dari Istilah Micro Electro Mechanical System (MEMS)?", "id": "Sistem Mikro Elektro Mekanik." },
  { "en": "Apa Itu Aktuator Dalam Sistem Mekatronika?", "id": "Komponen Yang Menghasilkan Gerakan." },
  { "en": "Apa Kepanjangan Dari Istilah Radio Frequency Identification (RFID)?", "id": "Identifikasi Frekuensi Radio." },
  { "en": "Apa Fungsi Utama Transponder Pada Sistem RFID?", "id": "Memancarkan Sinyal Ke Pembaca." },
  { "en": "Apa Nama Energi Yang Tersimpan Dalam Kapasitor Secara Matematis?", "id": "E = 1/2 CV²." },
  { "en": "Apa Nama Energi Yang Tersimpan Dalam Induktor Secara Matematis?", "id": "E = 1/2 LI²." },
  { "en": "Apa Nama Bahan Yang Dapat Menyimpan Muatan Listrik Tinggi?", "id": "Bahan Itu Adalah Ferroelektrik." },
  { "en": "Apa Fungsi Kapasitor Dalam Rangkaian Pemisah DC Dari AC?", "id": "Memblokir DC." },
  { "en": "Apa Yang Dimaksud Dengan Tegangan Kerja Kapasitor?", "id": "Tegangan Maksimum Yang Diizinkan." },
  { "en": "Apa Nama Alat Ukur Yang Digunakan Untuk Mengukur Kapasitansi?", "id": "Kapasi-meter (Capacitance Meter)." },
  { "en": "Apa Yang Dimaksud Dengan Induktor Variabel?", "id": "Nilai Induktansi Dapat Diubah." },
  { "en": "Apa Nama Fenomena Ketika Trafo Mengalami Peningkatan Suhu?", "id": "Pemanasan Inti Atau Kumparan." },
  { "en": "Apa Itu Hubungan Wye Delta Dalam Sistem Tiga Fasa?", "id": "Wye Primer, Delta Sekunder." },
  { "en": "Apa Itu Hubungan Delta Wye Dalam Sistem Tiga Fasa?", "id": "Delta Primer, Wye Sekunder." },
  { "en": "Apa Keuntungan Utama Hubungan Wye Dalam Sistem Tiga Fasa?", "id": "Tersedia Titik Netral." },
  { "en": "Apa Itu Impedansi Nol Urutan Dalam Sistem Daya?", "id": "Hambatan Terhadap Arus Urutan Nol." },
  { "en": "Apa Kepanjangan Dari Istilah Current Transformer (CT)?", "id": "Trafo Arus." },
  { "en": "Apa Kepanjangan Dari Istilah Potential Transformer (PT)?", "id": "Trafo Potensial Atau Tegangan." },
  { "en": "Apa Fungsi Utama CT Dalam Sistem Daya Listrik?", "id": "Mengukur Arus Tinggi." },
  { "en": "Apa Fungsi Utama PT Dalam Sistem Daya Listrik?", "id": "Mengukur Tegangan Tinggi." },
  { "en": "Apa Itu Surge Arrester (Penangkal Petir) Dalam Kelistrikan?", "id": "Melindungi Peralatan Dari Tegangan Lebih." },
  { "en": "Apa Fungsi Utama Dari Isolator Optik (Optocoupler)?", "id": "Memisahkan Dua Sirkuit Secara Elektrik." },
  { "en": "Apa Kepanjangan Dari Istilah Diode Transistor Logic (DTL)?", "id": "Logika Dioda Transistor." },
  { "en": "Apa Kepanjangan Dari Istilah Transistor Transistor Logic (TTL)?", "id": "Logika Transistor Transistor." },
  { "en": "Apa Keuntungan Utama Logika TTL Dibanding DTL?", "id": "Kecepatan Lebih Tinggi." },
  { "en": "Apa Itu CMOS Dalam Rangkaian Digital?", "id": "Complementary Metal Oxide Semiconductor." },
  { "en": "Apa Keuntungan Utama Logika CMOS Dibanding TTL?", "id": "Konsumsi Daya Lebih Rendah." },
  { "en": "Apa Nama Gerbang Logika Yang Merupakan Kebalikan Dari Gerbang AND?", "id": "Gerbang NAND." },
  { "en": "Apa Nama Gerbang Logika Yang Merupakan Kebalikan Dari Gerbang OR?", "id": "Gerbang NOR." },
  { "en": "Apa Itu Half Adder Dalam Elektronika Digital?", "id": "Penjumlah Dua Bit Biner." },
  { "en": "Apa Itu Full Adder Dalam Elektronika Digital?", "id": "Penjumlah Tiga Bit Biner." },
  { "en": "Apa Fungsi Utama Dari Komparator (Comparator)?", "id": "Membandingkan Dua Sinyal Analog." },
  { "en": "Apa Itu Multivibrator Astabil?", "id": "Menghasilkan Gelombang Kotak Kontinu." },
  { "en": "Apa Itu Multivibrator Monostabil?", "id": "Menghasilkan Pulsa Tunggal." },
  { "en": "Apa Itu Multivibrator Bistabil?", "id": "Flip Flop Dua Kondisi Stabil." },
  { "en": "Apa Kepanjangan Dari Istilah Digital Multimeter (DMM)?", "id": "Multimeter Digital." },
  { "en": "Apa Fungsi Probe Pada Osiloskop?", "id": "Menghubungkan Sinyal Ke Input." },
  { "en": "Apa Yang Diukur Oleh Frequency Counter (Pencacah Frekuensi)?", "id": "Frekuensi Sinyal." },
  { "en": "Apa Itu Analogi Listrik Untuk Suatu Gaya (Force)?", "id": "Tegangan." },
  { "en": "Apa Itu Analogi Listrik Untuk Suatu Kecepatan (Velocity)?", "id": "Arus." },
  { "en": "Apa Yang Dimaksud Dengan Kecepatan Sudut (Angular Speed) Motor?", "id": "Kecepatan Putar Dalam Satuan Sudut." },
  { "en": "Apa Satuan Yang Digunakan Untuk Mengukur Kecepatan Sudut?", "id": "Radian Per Detik (rad/s)." },
  { "en": "Apa Fungsi Kapasitor Start Pada Motor Induksi Satu Fasa?", "id": "Menciptakan Medan Putar Awal." },
  { "en": "Apa Itu Slip Ring (Cincin Gesek) Pada Motor Induksi?", "id": "Menghubungkan Ke Kumparan Rotor." },
  { "en": "Apa Jenis Motor Yang Tidak Memiliki Komutator Maupun Sikat?", "id": "Motor Induksi AC." },
  { "en": "Apa Itu Kerugian Gesekan (Friction Losses) Pada Motor?", "id": "Kerugian Akibat Gesekan Mekanis." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Direct Current (HVDC) Transmission?", "id": "Transmisi Arus Searah Tegangan Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Flexible Alternating Current Transmission System (FACTS)?", "id": "Sistem Transmisi AC Fleksibel." },
  { "en": "Apa Fungsi Utama Rangkaian Pelindung Crowbar?", "id": "Melindungi Dari Tegangan Lebih Mendadak." },
  { "en": "Apa Nama Sensor Yang Mengukur Intensitas Cahaya?", "id": "Fotodetektor." },
  { "en": "Apa Itu Photo Transistor Dalam Konteks Sensor Cahaya?", "id": "Transistor Yang Dikendalikan Cahaya." },
  { "en": "Apa Fungsi Thermistor Dalam Rangkaian Suhu?", "id": "Mendeteksi Perubahan Suhu." },
  { "en": "Apa Jenis Thermistor Yang Hambatannya Menurun Saat Suhu Naik?", "id": "NTC (Negative Temperature Coefficient)." },
  { "en": "Apa Jenis Thermistor Yang Hambatannya Meningkat Saat Suhu Naik?", "id": "PTC (Positive Temperature Coefficient)." },
  { "en": "Apa Kepanjangan Dari Istilah Piezo Electric Transducer (PET)?", "id": "Transduser Piezo Elektrik." },
  { "en": "Apa Itu Opto Elektronika Dalam Teknik Elektro?", "id": "Sirkuit Yang Berinteraksi Dengan Cahaya." },
  { "en": "Apa Itu Sifat Fisik Dari Bahan Superkonduktor?", "id": "Hambatan Nol Pada Suhu Sangat Rendah." },
  { "en": "Apa Nama Suhu Ketika Bahan Menjadi Superkonduktor?", "id": "Suhu Kritis." },
  { "en": "Apa Kepanjangan Dari Istilah Magneto Hydro Dynamics (MHD)?", "id": "Dinamika Hidro Magnetik." },
  { "en": "Apa Fungsi Utama Dari Solenoid Dalam Rangkaian Elektromekanik?", "id": "Mengubah Energi Listrik Menjadi Gerak Linier." },
  { "en": "Apa Itu Relai (Relay) Dalam Kontrol Elektronik?", "id": "Saklar Elektromekanik." },
  { "en": "Apa Keuntungan Utama Solid State Relay (SSR) Dibandingkan Relai Elektromekanik?", "id": "Tidak Ada Komponen Bergerak." },
  { "en": "Apa Kepanjangan Dari Istilah Power Line Communication (PLC)?", "id": "Komunikasi Saluran Daya." },
  { "en": "Apa Keunggulan PLC Dalam Jaringan Komunikasi?", "id": "Menggunakan Kabel Listrik Yang Sudah Ada." },
  { "en": "Apa Itu Time Division Multiplexing (TDM)?", "id": "Berbagi Waktu Transmisi." },
  { "en": "Apa Itu Frequency Division Multiplexing (FDM)?", "id": "Berbagi Pita Frekuensi." },
  { "en": "Apa Nama Teknik Untuk Menghilangkan Noise Dari Sinyal?", "id": "Penyaringan (Filtering)." },
  { "en": "Apa Itu Koding Hamming Dalam Digital?", "id": "Mendeteksi Dan Mengoreksi Error." },
  { "en": "Apa Itu Kode Gray Dalam Elektronika Digital?", "id": "Kode Biner Satu Perubahan Bit." },
  { "en": "Apa Kepanjangan Dari Istilah Very Large Scale Integration (VLSI)?", "id": "Integrasi Skala Sangat Besar." },
  { "en": "Apa Itu Mikro Prosesor Dalam Sistem Komputer?", "id": "Unit Pemroses Pusat (CPU)." },
  { "en": "Apa Perbedaan Utama Mikro Prosesor Dan Mikro Kontroler?", "id": "Mikro Kontroler Memiliki Memori Internal." },
  { "en": "Apa Fungsi Utama Dari Watchdog Timer Dalam Mikro Kontroler?", "id": "Mencegah Sistem Macet." },
  { "en": "Apa Itu Antarmuka Paralel Dalam Komunikasi Data?", "id": "Mengirim Beberapa Bit Sekaligus." },
  { "en": "Apa Kepanjangan Dari Istilah Peripheral Component Interconnect (PCI)?", "id": "Interkoneksi Komponen Periferal." },
  { "en": "Apa Itu Bus Dalam Arsitektur Komputer?", "id": "Jalur Komunikasi Data." },
  { "en": "Apa Kepanjangan Dari Istilah Error Detection And Correction (EDAC)?", "id": "Deteksi Dan Koreksi Kesalahan." },
  { "en": "Apa Fungsi Utama Dari Parity Bit Dalam Komunikasi Data?", "id": "Mendeteksi Error." },
  { "en": "Apa Itu Konsep Redundansi Dalam Sistem Kelistrikan?", "id": "Sistem Cadangan." },
  { "en": "Apa Itu Sistem Tenaga Tak Terputus (Uninterruptible Power Supply/UPS)?", "id": "Menyediakan Daya Darurat." },
  { "en": "Apa Jenis Daya Yang Dihasilkan Oleh Baterai Dalam UPS?", "id": "Arus Searah (DC)." },
  { "en": "Apa Itu Harmonisa Dalam Listrik AC?", "id": "Frekuensi Kelipatan Frekuensi Dasar." },
  { "en": "Apa Efek Negatif Harmonisa Dalam Sistem Daya?", "id": "Pemanasan Berlebih Pada Peralatan." },
  { "en": "Apa Fungsi Utama Dari Filter Harmonisa?", "id": "Mengurangi Distorsi Gelombang." },
  { "en": "Apa Itu Electric Vehicle (EV) Dalam Teknik Elektro?", "id": "Kendaraan Bertenaga Listrik." },
  { "en": "Apa Fungsi Utama Baterai Dalam Electric Vehicle (EV)?", "id": "Menyimpan Energi." },
  { "en": "Apa Jenis Motor Yang Paling Sering Digunakan Pada Electric Vehicle (EV)?", "id": "Motor AC Induksi Atau Sinkron." },
  { "en": "Apa Itu Sistem Pengereman Regeneratif (Regenerative Braking)?", "id": "Mengubah Energi Kinetik Menjadi Listrik." },
  { "en": "Apa Itu Daya Tahan (Endurance) Pada Sistem Baterai?", "id": "Kemampuan Bekerja Setelah Dicas Penuh." },
  { "en": "Apa Kepanjangan Dari Istilah State Of Charge (SOC) Pada Baterai?", "id": "Keadaan Pengisian." },
  { "en": "Apa Kepanjangan Dari Istilah State Of Health (SOH) Pada Baterai?", "id": "Keadaan Kesehatan." },
  { "en": "Apa Yang Dimaksud Dengan Efek Memori (Memory Effect) Pada Baterai Tertentu?", "id": "Penurunan Kapasitas Akibat Pengisian Parsial." },
  { "en": "Apa Jenis Baterai Yang Rentan Terhadap Efek Memori?", "id": "Nikel Kadmium (NiCd)." },
  { "en": "Apa Itu Kapasitor Super (Supercapacitor) Dibanding Kapasitor Normal?", "id": "Kapasitas Jauh Lebih Besar." },
  { "en": "Apa Keunggulan Kapasitor Super (Supercapacitor) Dibanding Baterai?", "id": "Siklus Pengisian Lebih Panjang." },
  { "en": "Apa Fungsi Utama Dari Pengendali Motor (Motor Controller)?", "id": "Mengatur Kecepatan Dan Torsi Motor." },
  { "en": "Apa Itu Pengendali Vektor (Vector Control) Pada Motor AC?", "id": "Mengontrol Fluks Dan Torsi." },
  { "en": "Apa Kepanjangan Dari Istilah High Definition Multimedia Interface (HDMI)?", "id": "Antarmuka Multimedia Definisi Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Digital Video Interface (DVI)?", "id": "Antarmuka Video Digital." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Variabel?", "id": "Mengubah Kapasitansi Secara Manual." },
  { "en": "Apa Nama Alat Yang Mengukur Sudut Fasa Tegangan Dan Arus?", "id": "Fasa Meter." },
  { "en": "Apa Itu Dioda Varactor Dalam Rangkaian Frekuensi Tinggi?", "id": "Kapasitor Yang Dikendalikan Tegangan." },
  { "en": "Apa Itu Tahanan Diferensial (Differential Resistance) Dioda?", "id": "Perubahan Tegangan Dibagi Perubahan Arus." },
  { "en": "Apa Jenis Dioda Yang Dapat Menghasilkan Cahaya Ketika Dialiri Arus?", "id": "Light Emitting Diode (LED)." },
  { "en": "Apa Nama Bahan Semikonduktor Yang Bersifat Intrinsik?", "id": "Semikonduktor Murni." },
  { "en": "Apa Itu Semikonduktor Ekstrinsik?", "id": "Semikonduktor Dengan Doping." },
  { "en": "Apa Itu Perbedaan Hole Dan Elektron Dalam Semikonduktor?", "id": "Hole Adalah Kosongnya Elektron Valensi." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Dalam Rangkaian Osilator?", "id": "Menentukan Frekuensi Osilasi." },
  { "en": "Apa Itu Dekade Counter Dalam Rangkaian Digital?", "id": "Pencacah Sepuluh." },
  { "en": "Apa Itu Shift Register Dalam Rangkaian Digital?", "id": "Register Geser Data." },
  { "en": "Apa Fungsi Utama Dari Timer 555 Dalam Elektronika?", "id": "Membentuk Pulsa Atau Osilasi." },
  { "en": "Apa Mode Operasi Timer 555 Untuk Pulsa Tunggal?", "id": "Mode Monostabil." },
  { "en": "Apa Mode Operasi Timer 555 Untuk Gelombang Kotak Kontinu?", "id": "Mode Astabil." },
  { "en": "Apa Kepanjangan Dari Istilah Phase Difference (PD)?", "id": "Perbedaan Fasa." },
  { "en": "Apa Yang Dimaksud Dengan Penguatan Tegangan (Voltage Gain)?", "id": "Rasio Tegangan Output Dan Input." },
  { "en": "Apa Satuan Yang Digunakan Untuk Mengukur Penguatan Sinyal?", "id": "Decibel (dB)." },
  { "en": "Apa Itu Tegangan Common Mode Dalam Op Amp?", "id": "Rata Rata Tegangan Input." },
  { "en": "Apa Itu Tegangan Differential Mode Dalam Op Amp?", "id": "Perbedaan Tegangan Input." },
  { "en": "Apa Kepanjangan Dari Istilah Common Mode Rejection Ratio (CMRR)?", "id": "Rasio Penolakan Mode Umum." },
  { "en": "Apa Yang Dimaksud Dengan Slew Rate Op Amp?", "id": "Kecepatan Perubahan Output Maksimum." },
  { "en": "Apa Itu Sirkuit Penyangga (Buffer) Dalam Rangkaian Penguat?", "id": "Memiliki Penguatan Satu." },
  { "en": "Apa Fungsi Utama Sirkuit Penyangga (Buffer)?", "id": "Pencocokan Impedansi." },
  { "en": "Apa Itu Inverter Dalam Rangkaian Digital?", "id": "Gerbang NOT." },
  { "en": "Apa Yang Dilakukan Gerbang Logika NAND Terhadap Input Yang Sama?", "id": "Menghasilkan Logika Nol." },
  { "en": "Apa Yang Dilakukan Gerbang Logika NOR Terhadap Input Yang Sama?", "id": "Menghasilkan Logika Satu." },
  { "en": "Apa Fungsi Utama Dari Karnaugh Map (K-Map)?", "id": "Menyederhanakan Persamaan Boolean." },
  { "en": "Apa Itu Arus Pemicu (Trigger Current) SCR?", "id": "Arus Yang Menghidupkan SCR." },
  { "en": "Apa Itu Tegangan Tahan (Holding Voltage) Pada Thyristor?", "id": "Tegangan Minimum Untuk Tetap Hidup." },
  { "en": "Apa Kepanjangan Dari Komponen Triode For Alternating Current (TRIAC)?", "id": "Triode Untuk AC." },
  { "en": "Apa Kepanjangan Dari Komponen Diode For Alternating Current (DIAC)?", "id": "Dioda Untuk AC." },
  { "en": "Apa Fungsi Utama Dari Komponen TRIAC Dalam Kontrol Daya?", "id": "Mengontrol Daya AC." },
  { "en": "Apa Jenis Trafo Yang Mengubah Impedansi Rangkaian?", "id": "Trafo Pencocok Impedansi." },
  { "en": "Apa Nama Bahan Dasar Inti Trafo Frekuensi Tinggi?", "id": "Ferit." },
  { "en": "Apa Jenis Trafo Yang Memiliki Efisiensi Sangat Tinggi?", "id": "Trafo Distribusi Daya." },
  { "en": "Apa Jenis Motor Yang Kecepatan Putarnya Stabil Dan Konstan?", "id": "Motor Sinkron." },
  { "en": "Apa Jenis Motor Yang Rotornya Berputar Dengan Kecepatan Kurang Dari Sinkron?", "id": "Motor Induksi." },
  { "en": "Apa Yang Dimaksud Dengan Putaran Per Menit (RPM)?", "id": "Satuan Kecepatan Putar Motor." },
  { "en": "Apa Fungsi Kapasitor Koreksi Faktor Daya Pada Motor Induksi?", "id": "Meningkatkan Faktor Daya." },
  { "en": "Apa Itu Kerugian Angin (Windage Losses) Pada Motor?", "id": "Kerugian Akibat Gesekan Udara." },
  { "en": "Apa Kepanjangan Dari Istilah Motor Control Center (MCC)?", "id": "Pusat Kendali Motor." },
  { "en": "Apa Fungsi Utama MCC Dalam Sistem Industri?", "id": "Mengorganisir Kontrol Motor." },
  { "en": "Apa Kepanjangan Dari Istilah Human Machine Interface (HMI)?", "id": "Antarmuka Mesin Manusia." },
  { "en": "Apa Fungsi HMI Dalam Sistem Otomasi?", "id": "Visualisasi Dan Interaksi Operator." },
  { "en": "Apa Itu Aktuator Solenoid?", "id": "Penggerak Elektromekanik Linier." },
  { "en": "Apa Fungsi Encoder Putar (Rotary Encoder)?", "id": "Mengukur Posisi Sudut." },
  { "en": "Apa Fungsi Potensiometer Sebagai Sensor Dalam Sistem Kontrol?", "id": "Mengukur Posisi Linier Atau Sudut." },
  { "en": "Apa Itu Load Cell Dalam Konteks Sensor?", "id": "Mengukur Berat Atau Gaya." },
  { "en": "Apa Kepanjangan Dari Istilah Distributed Control System (DCS)?", "id": "Sistem Kontrol Terdistribusi." },
  { "en": "Apa Perbedaan Utama PLC Dan DCS?", "id": "DCS Lebih Kompleks Untuk Proses Besar." },
  { "en": "Apa Itu Protokol Modbus Dalam Otomasi?", "id": "Protokol Komunikasi Data Industri." },
  { "en": "Apa Itu Protokol Profibus Dalam Otomasi?", "id": "Protokol Field Bus Proses." },
  { "en": "Apa Kepanjangan Dari Istilah Data Acquisition System (DAS)?", "id": "Sistem Akuisisi Data." },
  { "en": "Apa Fungsi Utama DAS Dalam Pengujian Dan Pengukuran?", "id": "Mengumpulkan Dan Mengukur Data Fisik." },
  { "en": "Apa Itu Telekomunikasi Dalam Teknik Elektro?", "id": "Komunikasi Jarak Jauh." },
  { "en": "Apa Kepanjangan Dari Istilah Local Area Network (LAN)?", "id": "Jaringan Area Lokal." },
  { "en": "Apa Kepanjangan Dari Istilah Wide Area Network (WAN)?", "id": "Jaringan Area Luas." },
  { "en": "Apa Itu Repeater Dalam Jaringan Komunikasi?", "id": "Menguatkan Sinyal." },
  { "en": "Apa Itu Router Dalam Jaringan Komunikasi?", "id": "Mengirim Paket Data Antar Jaringan." },
  { "en": "Apa Itu Band Stop Filter (BSF)?", "id": "Membatasi Rentang Frekuensi Tertentu." },
  { "en": "Apa Nama Lain Untuk Band Stop Filter (BSF)?", "id": "Band Reject Filter." },
  { "en": "Apa Jenis Filter Yang Digunakan Untuk Menghilangkan Noise Frekuensi Tunggal?", "id": "Notch Filter." },
  { "en": "Apa Yang Dimaksud Dengan Derau Putih (White Noise)?", "id": "Sinyal Acak Semua Frekuensi." },
  { "en": "Apa Kepanjangan Dari Istilah Fast Fourier Transform (FFT)?", "id": "Transformasi Fourier Cepat." },
  { "en": "Apa Fungsi Utama FFT Dalam Pemrosesan Sinyal?", "id": "Mengubah Sinyal Waktu Ke Frekuensi." },
  { "en": "Apa Kepanjangan Dari Istilah Pulse Code Modulation (PCM)?", "id": "Modulasi Kode Pulsa." },
  { "en": "Apa Itu Quantization (Kuantisasi) Dalam Sinyal Digital?", "id": "Pembulatan Nilai Sinyal Analog." },
  { "en": "Apa Itu Sampling Rate (Laju Pencuplikan) Dalam Sinyal Digital?", "id": "Berapa Kali Sinyal Dicontoh Per Detik." },
  { "en": "Apa Kepanjangan Dari Istilah Printed Circuit Board (PCB)?", "id": "Papan Sirkuit Tercetak." },
  { "en": "Apa Fungsi Utama PCB Dalam Elektronika?", "id": "Menghubungkan Komponen Secara Mekanik Dan Elektrik." },
  { "en": "Apa Nama Lapisan Penghantar Pada PCB?", "id": "Jalur Tembaga." },
  { "en": "Apa Kepanjangan Dari Istilah Surface Mount Technology (SMT)?", "id": "Teknologi Pemasangan Permukaan." },
  { "en": "Apa Kepanjangan Dari Istilah Through Hole Technology (THT)?", "id": "Teknologi Lubang Tembus." },
  { "en": "Apa Keunggulan Utama Komponen SMT Dibandingkan THT?", "id": "Ukuran Lebih Kecil." },
  { "en": "Apa Fungsi Utama Dari Solder Dalam Perakitan Elektronika?", "id": "Menghubungkan Komponen Secara Permanen." },
  { "en": "Apa Bahan Utama Solder Yang Umum Digunakan?", "id": "Timah Dan Timbal Atau Timah Bebas Timbal." },
  { "en": "Apa Itu Flux Dalam Proses Penyolderan?", "id": "Membersihkan Oksidasi Pada Permukaan." },
  { "en": "Apa Nama Energi Yang Dibawa Oleh Fluks Magnetik Per Satuan Volume?", "id": "Kerapatan Energi Magnetik." },
  { "en": "Apa Jenis Inti Trafo Yang Terdiri Dari Lembaran Besi Tipis?", "id": "Inti Laminasi." },
  { "en": "Apa Tujuan Menggunakan Inti Laminasi Pada Trafo?", "id": "Mengurangi Eddy Current Loss." },
  { "en": "Apa Kepanjangan Dari Istilah Brushless Direct Current (BLDC) Motor?", "id": "Motor DC Tanpa Sikat." },
  { "en": "Apa Keunggulan Utama Motor BLDC Dibandingkan Motor DC Biasa?", "id": "Lebih Efisien Dan Tahan Lama." },
  { "en": "Apa Fungsi Utama Hall Effect Sensor Dalam Motor BLDC?", "id": "Mendeteksi Posisi Rotor." },
  { "en": "Apa Itu Stepper Motor (Motor Langkah)?", "id": "Motor Yang Bergerak Dalam Langkah Tetap." },
  { "en": "Apa Aplikasi Utama Stepper Motor?", "id": "Pencetak 3D, Mesin CNC." },
  { "en": "Apa Jenis Daya Yang Diperlukan Untuk Mengisi Baterai Kapasitor?", "id": "Daya Reaktif." },
  { "en": "Apa Jenis Daya Yang Diperlukan Untuk Mengoperasikan Beban Resistor?", "id": "Daya Aktif." },
  { "en": "Apa Itu Blackout (Padam Total) Dalam Sistem Daya?", "id": "Kehilangan Daya Sepenuhnya." },
  { "en": "Apa Itu Brownout (Padam Sebagian) Dalam Sistem Daya?", "id": "Penurunan Tegangan." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Bank Dalam Sistem Daya?", "id": "Koreksi Faktor Daya." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage (HV)?", "id": "Tegangan Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Low Voltage (LV)?", "id": "Tegangan Rendah." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Keramik?", "id": "Menyaring Frekuensi Tinggi." },
  { "en": "Apa Itu Resistansi Suhu Positif (PTC) Resistor?", "id": "Hambatan Naik Saat Suhu Naik." },
  { "en": "Apa Itu Resistansi Suhu Negatif (NTC) Resistor?", "id": "Hambatan Turun Saat Suhu Naik." },
  { "en": "Apa Itu Varistor Dalam Rangkaian Proteksi?", "id": "Hambatan Berubah Dengan Tegangan." },
  { "en": "Apa Kepanjangan Dari Komponen Photo Diode (PD)?", "id": "Dioda Foto." },
  { "en": "Apa Fungsi Utama Dioda Foto (PD) Dalam Rangkaian?", "id": "Mengubah Cahaya Menjadi Arus." },
  { "en": "Apa Nama Bahan Semikonduktor Yang Paling Umum Digunakan Untuk Dioda?", "id": "Silikon." },
  { "en": "Apa Itu Perambatan Gelombang (Wave Propagation)?", "id": "Pergerakan Energi Gelombang." },
  { "en": "Apa Kepanjangan Dari Istilah Electromagnetic Interference (EMI)?", "id": "Gangguan Elektromagnetik." },
  { "en": "Apa Kepanjangan Dari Istilah Radio Frequency Interference (RFI)?", "id": "Gangguan Frekuensi Radio." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Bypass?", "id": "Melewatkan Sinyal AC Ke Ground." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Decoupling?", "id": "Menstabilkan Tegangan Catu Daya Lokal." },
  { "en": "Apa Itu Coupling Induktif Dalam Rangkaian?", "id": "Transfer Energi Melalui Medan Magnet." },
  { "en": "Apa Itu Coupling Kapasitif Dalam Rangkaian?", "id": "Transfer Energi Melalui Medan Listrik." },
  { "en": "Apa Kepanjangan Dari Istilah Operational Transconductance Amplifier (OTA)?", "id": "Penguat Transkonduktansi Operasional." },
  { "en": "Apa Perbedaan Utama Op Amp Dan OTA?", "id": "Output OTA Adalah Arus." },
  { "en": "Apa Itu D flip-flop (FF) Dalam Digital?", "id": "Penyimpan Data Satu Bit." },
  { "en": "Apa Itu JK flip-flop (FF) Dalam Digital?", "id": "Penyimpan Dan Pengubah Data Satu Bit." },
  { "en": "Apa Itu Counter Sinkron Dalam Rangkaian Digital?", "id": "Semua Flip Flop Dipicu Bersamaan." },
  { "en": "Apa Itu Counter Asinkron Dalam Rangkaian Digital?", "id": "Flip Flop Memicu Yang Lain." },
  { "en": "Apa Fungsi Utama Dari Dekoder Dalam Proses Komunikasi?", "id": "Menerjemahkan Kode." },
  { "en": "Apa Fungsi Utama Dari Encoder Dalam Proses Komunikasi?", "id": "Mengubah Data Ke Kode." },
  { "en": "Apa Kepanjangan Dari Istilah Phase Locked Loop (PLL) Dalam Komunikasi?", "id": "Pengunci Fasa Lingkaran." },
  { "en": "Apa Fungsi Utama Voltage Controlled Oscillator (VCO) Dalam PLL?", "id": "Mengubah Tegangan Menjadi Frekuensi." },
  { "en": "Apa Itu Demultiplexer (DEMUX) Dalam Elektronika Digital?", "id": "Mengarahkan Satu Input Ke Banyak Output." },
  { "en": "Apa Itu Buffer Tri State Dalam Rangkaian Digital?", "id": "Memiliki Tiga Keadaan Output." },
  { "en": "Apa Kegunaan Utama Buffer Tri State?", "id": "Mengontrol Akses Ke Bus Data." },
  { "en": "Apa Jenis Trafo Yang Digunakan Pada Rangkaian Switching Power Supply?", "id": "Trafo Ferit." },
  { "en": "Apa Itu Kerugian Eddy Current (Arus Pusar) Pada Trafo?", "id": "Arus Melingkar Dalam Inti." },
  { "en": "Bagaimana Cara Mengurangi Kerugian Eddy Current Pada Trafo?", "id": "Menggunakan Inti Laminasi Tipis." },
  { "en": "Apa Itu Bushing (Isolator Terminal) Pada Trafo Daya?", "id": "Isolator Untuk Terminal Kumparan." },
  { "en": "Apa Itu Tap Changer Pada Trafo Daya?", "id": "Mengubah Jumlah Belitan." },
  { "en": "Apa Itu Motor DC Shunt (Paralel)?", "id": "Kumparan Medan Paralel Dengan Armatur." },
  { "en": "Apa Itu Motor DC Series (Seri)?", "id": "Kumparan Medan Seri Dengan Armatur." },
  { "en": "Apa Jenis Motor DC Yang Memiliki Torsi Awal Sangat Tinggi?", "id": "Motor DC Series." },
  { "en": "Apa Jenis Motor Yang Kecepatannya Hampir Konstan Walau Beban Berubah?", "id": "Motor DC Shunt." },
  { "en": "Apa Itu Back Electromotive Force (EMF) Pada Motor DC?", "id": "Tegangan Yang Melawan Arus Input." },
  { "en": "Apa Fungsi Utama Brushless Direct Current (BLDC) Controller?", "id": "Mengontrol Kecepatan Motor BLDC." },
  { "en": "Apa Kepanjangan Dari Istilah Servo Motor (SM)?", "id": "Motor Servomekanisme." },
  { "en": "Apa Keuntungan Utama Servo Motor Dibanding Motor Biasa?", "id": "Kontrol Posisi Presisi." },
  { "en": "Apa Itu Sistem Kendali Anti Lock Braking System (ABS) Pada Mobil?", "id": "Mencegah Roda Terkunci Saat Pengereman." },
  { "en": "Apa Itu Sistem Kendali Cruise Control (CC) Pada Mobil?", "id": "Mempertahankan Kecepatan Kendaraan." },
  { "en": "Apa Kepanjangan Dari Istilah Global Positioning System (GPS)?", "id": "Sistem Penentuan Posisi Global." },
  { "en": "Apa Fungsi Utama GPS Dalam Sistem Navigasi?", "id": "Menentukan Lokasi Geografis." },
  { "en": "Apa Itu Transduser Dalam Ilmu Elektro?", "id": "Mengubah Energi Dari Satu Bentuk Ke Bentuk Lain." },
  { "en": "Apa Contoh Transduser Yang Mengubah Energi Mekanik Menjadi Listrik?", "id": "Generator." },
  { "en": "Apa Contoh Transduser Yang Mengubah Energi Listrik Menjadi Mekanik?", "id": "Motor." },
  { "en": "Apa Itu Kapasitansi Parasitik Dalam Rangkaian?", "id": "Kapasitansi Yang Tidak Disengaja." },
  { "en": "Apa Itu Induktansi Parasitik Dalam Rangkaian?", "id": "Induktansi Yang Tidak Disengaja." },
  { "en": "Apa Efek Negatif Kapasitansi Parasitik Pada Frekuensi Tinggi?", "id": "Menyebabkan Atenuasi Sinyal." },
  { "en": "Apa Kepanjangan Dari Istilah Electromagnetic Compatibility (EMC)?", "id": "Kompatibilitas Elektromagnetik." },
  { "en": "Apa Tujuan Utama Standar EMC?", "id": "Mengurangi Interferensi Elektromagnetik." },
  { "en": "Apa Itu Jaringan Komputer Peer To Peer (P2P)?", "id": "Komputer Terhubung Langsung." },
  { "en": "Apa Itu Jaringan Komputer Client Server?", "id": "Komputer Terhubung Ke Server Pusat." },
  { "en": "Apa Kepanjangan Dari Istilah Fibre Optic (FO)?", "id": "Serat Optik." },
  { "en": "Apa Keuntungan Utama Serat Optik Dibanding Kabel Tembaga?", "id": "Bandwidth Lebih Besar." },
  { "en": "Apa Itu Refleksi Dalam Konteks Sinyal Saluran Transmisi?", "id": "Sinyal Pantul Balik." },
  { "en": "Apa Itu Standing Wave Ratio (SWR)?", "id": "Rasio Gelombang Berdiri." },
  { "en": "Kapan SWR Ideal Dalam Saluran Transmisi Terjadi?", "id": "Nilainya Satu." },
  { "en": "Apa Itu Attenuation (Atenuasi) Dalam Sinyal?", "id": "Pelemahan Kekuatan Sinyal." },
  { "en": "Apa Kepanjangan Dari Istilah Code Division Multiple Access (CDMA)?", "id": "Akses Berganda Divisi Kode." },
  { "en": "Apa Kepanjangan Dari Istilah Global System For Mobile Communications (GSM)?", "id": "Sistem Global Untuk Komunikasi Seluler." },
  { "en": "Apa Itu Cell Tower (Menara Seluler) Dalam Komunikasi?", "id": "Tempat Antena Seluler." },
  { "en": "Apa Fungsi Utama Dari Transceiver?", "id": "Mengirim Dan Menerima." },
  { "en": "Apa Itu Bandpass Amplifier (Penguat Pita Lolos)?", "id": "Menguatkan Rentang Frekuensi." },
  { "en": "Apa Kepanjangan Dari Istilah System Level Design (SLD)?", "id": "Desain Tingkat Sistem." },
  { "en": "Apa Kepanjangan Dari Istilah Computer Aided Design (CAD)?", "id": "Desain Berbantuan Komputer." },
  { "en": "Apa Fungsi Utama Software CAD Dalam Teknik Elektro?", "id": "Merancang Rangkaian Dan PCB." },
  { "en": "Apa Itu Simulasi Rangkaian (Circuit Simulation)?", "id": "Menganalisis Rangkaian Dengan Software." },
  { "en": "Apa Keuntungan Utama Simulasi Rangkaian?", "id": "Mengurangi Biaya Prototipe Fisik." },
  { "en": "Apa Itu Prototipe (Prototype) Dalam Pengembangan Produk?", "id": "Model Awal Produk." },
  { "en": "Apa Itu Desain Modular Dalam Teknik Elektro?", "id": "Membuat Sistem Dengan Bagian Standar." },
  { "en": "Apa Itu Reverse Engineering Dalam Teknik Elektro?", "id": "Menganalisis Produk Yang Sudah Ada." },
  { "en": "Apa Itu Keandalan (Reliability) Suatu Sistem Listrik?", "id": "Kemungkinan Bekerja Tanpa Gagal." },
  { "en": "Apa Itu Redundancy (Redundansi) Dalam Sistem Listrik?", "id": "Komponen Cadangan." },
  { "en": "Apa Itu Mean Time To Failure (MTTF)?", "id": "Rata Rata Waktu Sampai Gagal." },
  { "en": "Apa Itu Mean Time To Repair (MTTR)?", "id": "Rata Rata Waktu Untuk Perbaikan." },
  { "en": "Apa Itu Overcurrent Relay (Relai Arus Lebih)?", "id": "Melindungi Dari Arus Yang Melebihi Batas." },
  { "en": "Apa Itu Differential Relay (Relai Diferensial)?", "id": "Membandingkan Arus Masuk Dan Keluar." },
  { "en": "Apa Fungsi Utama Dari Power Quality Analyzer?", "id": "Menganalisis Kualitas Daya Listrik." },
  { "en": "Apa Itu Transien (Transient) Dalam Sistem Daya?", "id": "Perubahan Tegangan Atau Arus Mendadak." },
  { "en": "Apa Itu Sags (Penurunan Tegangan) Dalam Sistem Daya?", "id": "Penurunan Tegangan Jangka Pendek." },
  { "en": "Apa Itu Swells (Kenaikan Tegangan) Dalam Sistem Daya?", "id": "Kenaikan Tegangan Jangka Pendek." },
  { "en": "Apa Kepanjangan Dari Istilah Reactive Power Compensation (RPC)?", "id": "Kompensasi Daya Reaktif." },
  { "en": "Apa Yang Dimaksud Dengan Beban Non Linier?", "id": "Beban Yang Menghasilkan Harmonisa." },
  { "en": "Apa Contoh Beban Non Linier Dalam Kelistrikan?", "id": "Rectifier." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Direct Current (HVDC) Converter?", "id": "Konverter Arus Searah Tegangan Tinggi." },
  { "en": "Apa Itu Efek Corona Pada Saluran Transmisi Tegangan Tinggi?", "id": "Pelepasan Listrik Sebagian." },
  { "en": "Apa Itu Isolasi Udara (Air Insulation) Dalam Sistem Daya?", "id": "Udara Sebagai Bahan Isolasi." },
  { "en": "Apa Itu Switchgear Dalam Gardu Induk?", "id": "Peralatan Switching Dan Kontrol." },
  { "en": "Apa Fungsi Utama Dari Busbar Dalam Gardu Induk?", "id": "Menghubungkan Peralatan Listrik." },
  { "en": "Apa Jenis Daya Yang Dihasilkan Oleh Pembangkit Listrik Tenaga Air (PLTA)?", "id": "Listrik AC." },
  { "en": "Apa Jenis Energi Yang Menggerakkan Turbin PLTA?", "id": "Energi Potensial Air." },
  { "en": "Apa Fungsi Utama Turbin Pada Pembangkit Listrik?", "id": "Mengubah Energi Fluida Menjadi Mekanik." },
  { "en": "Apa Fungsi Utama Generator Pada Pembangkit Listrik?", "id": "Mengubah Energi Mekanik Menjadi Listrik." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Tantalum?", "id": "Menyaring Frekuensi Menengah Rendah." },
  { "en": "Apa Nama Alat Yang Digunakan Untuk Mengukur Q Kapasitor?", "id": "Q Meter." },
  { "en": "Apa Yang Dimaksud Dengan Tegangan Breakdown Kapasitor?", "id": "Tegangan Maksimum Sebelum Rusak." },
  { "en": "Apa Itu Resistansi Seri Ekivalen (ESR) Pada Kapasitor?", "id": "Hambatan Internal Kapasitor." },
  { "en": "Apa Itu Dioda Gunn Dalam Rangkaian Frekuensi Sangat Tinggi (VHF)?", "id": "Dioda Penghasil Gelombang Mikro." },
  { "en": "Apa Fungsi Utama Dari SCR Dalam Rangkaian Pengendali Daya?", "id": "Saklar DC Terkontrol." },
  { "en": "Apa Kepanjangan Dari Komponen Insulated Gate Bipolar Transistor (IGBT)?", "id": "Transistor Bipolar Gerbang Terisolasi." },
  { "en": "Apa Keuntungan Utama IGBT Dibandingkan MOSFET Daya?", "id": "Kombinasi Keunggulan BJT Dan MOSFET." },
  { "en": "Apa Itu Penguat Kelas A (Class A Amplifier)?", "id": "Transistor Selalu Aktif." },
  { "en": "Apa Itu Penguat Kelas B (Class B Amplifier)?", "id": "Transistor Aktif Setengah Siklus." },
  { "en": "Apa Itu Penguat Kelas AB (Class AB Amplifier)?", "id": "Kombinasi Kelas A Dan B." },
  { "en": "Apa Kepanjangan Dari Istilah High Fidelity (Hi-Fi)?", "id": "Kesetiaan Tinggi (Suara)." },
  { "en": "Apa Fungsi Utama Dari Speaker (Loudspeaker)?", "id": "Mengubah Sinyal Listrik Ke Suara." },
  { "en": "Apa Itu Crossover Network Dalam Sistem Speaker?", "id": "Memisahkan Sinyal Audio Berdasarkan Frekuensi." },
  { "en": "Apa Kepanjangan Dari Istilah Digital Versatile Disc (DVD)?", "id": "Disk Serbaguna Digital." },
  { "en": "Apa Itu Konsep Time Division Multiplexing (TDM) Dalam Digital?", "id": "Berbagi Saluran Berdasarkan Waktu." },
  { "en": "Apa Itu Frequency Division Multiplexing (FDM) Dalam Digital?", "id": "Berbagi Saluran Berdasarkan Frekuensi." },
  { "en": "Apa Fungsi Utama Dari Komparator Dalam Sistem Kendali Digital?", "id": "Membandingkan Sinyal." },
  { "en": "Apa Itu Rangkaian Kombinasional Dalam Digital?", "id": "Output Hanya Bergantung Pada Input Saat Ini." },
  { "en": "Apa Itu Rangkaian Sekuensial Dalam Digital?", "id": "Output Bergantung Input Dan Keadaan Sebelumnya." },
  { "en": "Apa Fungsi Utama Dari State Machine Dalam Digital?", "id": "Mengontrol Urutan Operasi Logika." },
  { "en": "Apa Itu Clock Signal (Sinyal Jam) Dalam Digital?", "id": "Sinyal Penentu Waktu." },
  { "en": "Apa Itu Timing Diagram (Diagram Pewaktuan) Dalam Digital?", "id": "Representasi Visual Perubahan Sinyal." },
  { "en": "Apa Itu Glitch (Kekeliruan) Dalam Rangkaian Digital?", "id": "Pulsa Output Yang Tidak Diinginkan." },
  { "en": "Apa Fungsi Utama Dari Debouncer Dalam Rangkaian Digital?", "id": "Menghilangkan Pantulan Tombol." },
  { "en": "Apa Kepanjangan Dari Istilah Local Oscillator (LO) Dalam Komunikasi?", "id": "Osilator Lokal." },
  { "en": "Apa Fungsi Utama LO Dalam Receiver Superheterodyne?", "id": "Mencampur Sinyal Masuk." },
  { "en": "Apa Itu Mixer Dalam Rangkaian Komunikasi?", "id": "Mengubah Frekuensi Sinyal." },
  { "en": "Apa Itu Antena Dalam Sistem Komunikasi?", "id": "Mengubah Sinyal Listrik Ke Gelombang EM." },
  { "en": "Apa Itu Polarisasi Antena?", "id": "Arah Medan Listrik Gelombang." },
  { "en": "Apa Itu Impedansi Karakteristik Kabel Koaksial?", "id": "Hambatan Aliran Sinyal." },
  { "en": "Apa Itu Kehilangan Daya (Power Loss) Dalam Saluran Transmisi?", "id": "Daya Hilang Sebagai Panas." },
  { "en": "Apa Itu Gelombang Berdiri (Standing Wave) Dalam Saluran Transmisi?", "id": "Gelombang Stasioner." },
  { "en": "Apa Itu Radar Dalam Teknik Elektro?", "id": "Radio Detection And Ranging." },
  { "en": "Apa Kepanjangan Dari Istilah Light Detection And Ranging (LIDAR)?", "id": "Deteksi Cahaya Dan Jarak." },
  { "en": "Apa Perbedaan Utama Radar Dan LIDAR?", "id": "Radar Menggunakan Gelombang Radio." },
  { "en": "Apa Kepanjangan Dari Istilah Time Of Flight (TOF)?", "id": "Waktu Tempuh." },
  { "en": "Apa Fungsi Utama TOF Dalam Sensor Jarak?", "id": "Mengukur Waktu Tempuh Pulsa." },
  { "en": "Apa Itu Komponen Induktor Dalam Konteks Balun?", "id": "Mengubah Sinyal Seimbang Ke Tidak Seimbang." },
  { "en": "Apa Itu Trafo Auto (Autotransformer)?", "id": "Hanya Memiliki Satu Belitan Kumparan." },
  { "en": "Apa Keuntungan Utama Trafo Auto (Autotransformer)?", "id": "Ukuran Lebih Kecil Dan Murah." },
  { "en": "Apa Itu Kerugian Besi (Iron Losses) Pada Trafo?", "id": "Kerugian Akibat Histeresis Dan Eddy Current." },
  { "en": "Apa Fungsi Utama Dari Ventilasi Pada Trafo Daya?", "id": "Mendinginkan Trafo." },
  { "en": "Apa Itu Motor Sinkron (Synchronous Motor)?", "id": "Rotor Berputar Sama Dengan Kecepatan Sinkron." },
  { "en": "Apa Itu Kecepatan Sinkron (Synchronous Speed) Motor AC?", "id": "Ns = 120f / P." },
  { "en": "Apa Fungsi Utama Dari Dioda Freewheeling Pada Motor DC?", "id": "Melindungi Dari Tegangan Balik." },
  { "en": "Apa Itu Governor Pada Pembangkit Listrik?", "id": "Mengatur Kecepatan Putar Turbin." },
  { "en": "Apa Itu Exciter (Pengeksitasi) Pada Generator Sinkron?", "id": "Menyediakan Arus Medan DC." },
  { "en": "Apa Fungsi Utama Dari Automatic Voltage Regulator (AVR) Pada Generator?", "id": "Mengontrol Tegangan Keluaran." },
  { "en": "Apa Itu Sistem Tenaga Tak Terputus (UPS) On Line?", "id": "Inverter Selalu Beroperasi." },
  { "en": "Apa Itu Sistem Tenaga Tak Terputus (UPS) Off Line?", "id": "Inverter Aktif Saat Listrik Mati." },
  { "en": "Apa Keuntungan Utama UPS On Line?", "id": "Perlindungan Penuh Dari Gangguan Daya." },
  { "en": "Apa Itu Kapasitas Cadangan (Reserve Capacity) Baterai?", "id": "Waktu Daya Tersedia." },
  { "en": "Apa Yang Dimaksud Dengan Siklus Hidup (Cycle Life) Baterai?", "id": "Jumlah Siklus Pengisian Penuh." },
  { "en": "Apa Itu Manajemen Termal Baterai?", "id": "Mengontrol Suhu Selama Operasi." },
  { "en": "Apa Kepanjangan Dari Istilah Battery Management System (BMS)?", "id": "Sistem Manajemen Baterai." },
  { "en": "Apa Fungsi Utama BMS Dalam Paket Baterai?", "id": "Mengawasi Dan Melindungi Baterai." },
  { "en": "Apa Itu Sel Baterai Primer?", "id": "Tidak Dapat Diisi Ulang." },
  { "en": "Apa Itu Sel Baterai Sekunder?", "id": "Dapat Diisi Ulang." },
  { "en": "Apa Kepanjangan Dari Istilah Distributed Generation (DG)?", "id": "Pembangkitan Terdistribusi." },
  { "en": "Apa Contoh Sumber DG Dalam Sistem Daya?", "id": "Panel Surya Atau Turbin Angin Kecil." },
  { "en": "Apa Itu Smart Grid (Jaringan Pintar)?", "id": "Jaringan Listrik Digital Dua Arah." },
  { "en": "Apa Fungsi Utama Dari Smart Meter (Meter Pintar)?", "id": "Mengukur Konsumsi Daya Dua Arah." },
  { "en": "Apa Kepanjangan Dari Istilah Supervisory Control And Data Acquisition (SCADA) System?", "id": "Sistem Akuisisi Data Kontrol Supervisi." },
  { "en": "Apa Fungsi Utama SCADA Dalam Sistem Daya?", "id": "Monitoring Dan Kontrol Jarak Jauh." },
  { "en": "Apa Itu Programmable Logic Controller (PLC) Dalam Otomasi Daya?", "id": "Pengontrol Logika Untuk Otomasi." },
  { "en": "Apa Itu Hibrid Vehicle (Kendaraan Hibrida)?", "id": "Menggunakan Dua Sumber Daya." },
  { "en": "Apa Kepanjangan Dari Istilah Plug In Hybrid Electric Vehicle (PHEV)?", "id": "Kendaraan Hibrida Pasang Daya." },
  { "en": "Apa Jenis Daya Yang Digunakan Untuk Mengisi PHEV Dari Jaringan Listrik?", "id": "Arus Bolak Balik (AC)." },
  { "en": "Apa Fungsi Utama Dari On Board Charger (OBC) Pada Electric Vehicle (EV)?", "id": "Mengubah AC Ke DC Untuk Baterai." },
  { "en": "Apa Itu Sistem Pendingin Baterai (Cooling System)?", "id": "Mengontrol Suhu Baterai." },
  { "en": "Apa Itu Drive Train Electric Vehicle (EV)?", "id": "Komponen Pemindah Daya Listrik." },
  { "en": "Apa Kepanjangan Dari Istilah Power Management System (PMS)?", "id": "Sistem Manajemen Daya." },
  { "en": "Apa Fungsi Utama PMS Dalam Sistem Kelistrikan Kapal?", "id": "Mengelola Beban Dan Generator." },
  { "en": "Apa Itu Harmonic Filter Pasif?", "id": "Menggunakan Komponen Pasif (RLC)." },
  { "en": "Apa Itu Harmonic Filter Aktif?", "id": "Menggunakan Elektronika Daya." },
  { "en": "Apa Keunggulan Utama Filter Harmonisa Aktif?", "id": "Kompensasi Harmonisa Dinamis." },
  { "en": "Apa Itu Efek Ferranti Pada Saluran Transmisi Panjang?", "id": "Tegangan Terima Lebih Tinggi Dari Kirim." },
  { "en": "Apa Kepanjangan Dari Istilah Shunt Reactor (SR)?", "id": "Reaktor Paralel." },
  { "en": "Apa Fungsi Utama Shunt Reactor (SR) Dalam Saluran Transmisi?", "id": "Menyerap Daya Reaktif." },
  { "en": "Apa Itu Komponen FACTS (Flexible AC Transmission System) Statcom?", "id": "Static Synchronous Compensator." },
  { "en": "Apa Fungsi Utama Komponen FACTS (Flexible AC Transmission System) Statcom?", "id": "Mengontrol Daya Reaktif Dan Tegangan." },
  { "en": "Apa Itu Isolator Padat (Solid Insulation) Dalam Peralatan Listrik?", "id": "Bahan Padat Sebagai Isolasi." },
  { "en": "Apa Itu Isolator Cair (Liquid Insulation) Dalam Peralatan Listrik?", "id": "Minyak Sebagai Isolasi." },
  { "en": "Apa Jenis Isolator Yang Digunakan Pada Trafo Daya?", "id": "Minyak Trafo." },
  { "en": "Apa Fungsi Utama Dari Gas Sulfur Hexafluoride (SF₆) Dalam Switchgear?", "id": "Isolasi Dan Pemadam Busur Listrik." },
  { "en": "Apa Itu High Resistance Grounding (HRG)?", "id": "Pentanahan Melalui Resistor Tinggi." },
  { "en": "Apa Fungsi Utama HRG Dalam Sistem Kelistrikan?", "id": "Membatasi Arus Gangguan Tanah." },
  { "en": "Apa Kepanjangan Dari Istilah Power Quality (PQ)?", "id": "Kualitas Daya." },
  { "en": "Apa Itu Fasa Terbalik (Phase Reversal) Dalam Sistem Tiga Fasa?", "id": "Urutan Fasa Berubah." },
  { "en": "Apa Fungsi Utama Dari Phase Sequence Relay?", "id": "Mendeteksi Urutan Fasa." },
  { "en": "Apa Itu Zero Sequence Current (Arus Urutan Nol)?", "id": "Arus Yang Mengalir Ke Tanah." },
  { "en": "Apa Itu Penggerak Listrik (Electric Drive)?", "id": "Sistem Pengontrol Gerak Motor." },
  { "en": "Apa Kepanjangan Dari Istilah Direct Torque Control (DTC)?", "id": "Kontrol Torsi Langsung." },
  { "en": "Apa Itu Sensor Kecepatan Putar (Speed Sensor)?", "id": "Mengukur Kecepatan Motor." },
  { "en": "Apa Jenis Sensor Kecepatan Putar Yang Sering Digunakan?", "id": "Encoder." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Mylar?", "id": "Menyaring Sinyal Audio." },
  { "en": "Apa Itu Kapasitor Non Polarisasi?", "id": "Tidak Memiliki Kaki Positif Negatif." },
  { "en": "Apa Itu Konsep Impedansi Kompleks?", "id": "Hambatan Dalam Bilangan Kompleks." },
  { "en": "Apa Nama Bahan Dasar Untuk Membuat Resistor Film Logam?", "id": "Film Logam Tipis." },
  { "en": "Apa Keunggulan Resistor Film Logam Dibanding Resistor Karbon?", "id": "Toleransi Lebih Rendah." },
  { "en": "Apa Kepanjangan Dari Komponen Tunnel Diode (TD)?", "id": "Dioda Terobosan." },
  { "en": "Apa Fungsi Utama Dioda Terobosan (TD) Dalam Rangkaian?", "id": "Osilator Frekuensi Tinggi." },
  { "en": "Apa Kepanjangan Dari Komponen Silicon Controlled Switch (SCS)?", "id": "Saklar Terkontrol Silikon." },
  { "en": "Apa Perbedaan Utama SCR Dan SCS?", "id": "SCS Dapat Dimatikan Dengan Gate." },
  { "en": "Apa Itu Tipe Transistor Junction Field Effect Transistor (JFET)?", "id": "Transistor Efek Medan Sambungan." },
  { "en": "Apa Itu Tipe Transistor Metal Semiconductor Field Effect Transistor (MESFET)?", "id": "Transistor Efek Medan Semikonduktor Logam." },
  { "en": "Apa Kepanjangan Dari Istilah H-Bridge (Jembatan H)?", "id": "Rangkaian Penggerak Motor." },
  { "en": "Apa Fungsi Utama H-Bridge Dalam Kontrol Motor DC?", "id": "Mengubah Arah Putaran Motor." },
  { "en": "Apa Itu Power Amplifier (Penguat Daya)?", "id": "Meningkatkan Daya Output Sinyal." },
  { "en": "Apa Itu Transkonduktansi (Transconductance) Transistor?", "id": "Perubahan Arus Output Terhadap Tegangan Input." },
  { "en": "Apa Kepanjangan Dari Istilah Root Mean Square (RMS) Value?", "id": "Nilai Efektif." },
  { "en": "Apa Itu Nilai Puncak Ke Puncak (Peak To Peak) Tegangan AC?", "id": "Tegangan Antara Puncak Positif Dan Negatif." },
  { "en": "Bagaimana Nilai Puncak Berhubungan Dengan Nilai Puncak Ke Puncak?", "id": "Vp = Vpp / 2." },
  { "en": "Apa Itu Diferensiator Dalam Rangkaian Op Amp?", "id": "Output Sebanding Turunan Input." },
  { "en": "Apa Itu Integrator Dalam Rangkaian Op Amp?", "id": "Output Sebanding Integral Input." },
  { "en": "Apa Fungsi Utama Dari Rangkaian Schmit Trigger?", "id": "Mengubah Gelombang Sinus Ke Kotak." },
  { "en": "Apa Itu Histeresis Dalam Rangkaian Schmit Trigger?", "id": "Perbedaan Level Tegangan Pemicu." },
  { "en": "Apa Fungsi Utama Dari Komponen Induktor Dalam Rangkaian DC?", "id": "Mempertahankan Arus." },
  { "en": "Apa Yang Dimaksud Dengan Saturasi Inti Trafo?", "id": "Inti Tidak Dapat Magnetisasi Lebih Jauh." },
  { "en": "Apa Itu Transformator Arus (CT) Berintikan Udara?", "id": "Tidak Menggunakan Inti Ferromagnetik." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Alternating Current (HVAC)?", "id": "Arus Bolak Balik Tegangan Tinggi." },
  { "en": "Apa Jenis Daya Yang Diukur Oleh Energy Meter?", "id": "Daya Aktif (kWh)." },
  { "en": "Apa Itu Kerugian Distribusi (Distribution Losses)?", "id": "Daya Hilang Di Jaringan Distribusi." },
  { "en": "Apa Itu Grid Tie Inverter Dalam Sistem Panel Surya?", "id": "Inverter Terhubung Ke Jaringan Listrik." },
  { "en": "Apa Fungsi Utama Grid Tie Inverter?", "id": "Menyinkronkan Daya Panel Ke Jaringan." },
  { "en": "Apa Itu Sistem Tenaga Listrik Terisolasi (Islanded System)?", "id": "Sistem Tidak Terhubung Ke Grid." },
  { "en": "Apa Fungsi Utama Dari Sistem Pembangkit Listrik Tak Terputus (UPS)?", "id": "Cadangan Daya Saat Listrik Padam." },
  { "en": "Apa Jenis Daya Yang Dihasilkan Oleh Pembangkit Listrik Tenaga Diesel (PLTD)?", "id": "Listrik AC." },
  { "en": "Apa Jenis Energi Yang Menggerakkan Turbin PLTU (Uap)?", "id": "Energi Uap." },
  { "en": "Apa Itu Reaktor Nuklir Dalam Pembangkit Listrik Tenaga Nuklir (PLTN)?", "id": "Menghasilkan Panas Untuk Uap." },
  { "en": "Apa Itu Motor DC Kompon (Compound Motor)?", "id": "Kombinasi Motor Shunt Dan Seri." },
  { "en": "Apa Keunggulan Utama Motor DC Kompon?", "id": "Torsi Kuat Dan Kecepatan Stabil." },
  { "en": "Apa Itu Belitan Penguat (Compensating Winding) Pada Motor DC?", "id": "Mengurangi Reaksi Armatur." },
  { "en": "Apa Fungsi Utama Dari Dynamic Braking (Pengereman Dinamis) Motor?", "id": "Memperlambat Motor Menggunakan Resistor." },
  { "en": "Apa Itu Regenerative Braking (Pengereman Regeneratif) Motor?", "id": "Mengembalikan Energi Ke Sumber." },
  { "en": "Apa Itu Konsep Torsi Rotor Terkunci Pada Motor Induksi?", "id": "Torsi Saat Rotor Diam." },
  { "en": "Apa Itu Torsi Penuh (Full Load Torque) Motor?", "id": "Torsi Saat Beban Penuh." },
  { "en": "Apa Itu Faktor Pelayanan (Service Factor) Motor?", "id": "Kemampuan Kelebihan Beban." },
  { "en": "Apa Itu Kelas Isolasi (Insulation Class) Motor?", "id": "Suhu Kerja Maksimum Kumparan." },
  { "en": "Apa Itu Sistem Proteksi Overload (Beban Lebih)?", "id": "Melindungi Dari Beban Yang Melebihi Batas." },
  { "en": "Apa Itu Proteksi Jarak (Distance Protection) Pada Saluran Transmisi?", "id": "Relai Yang Mengukur Impedansi." },
  { "en": "Apa Itu Proteksi Frekuensi Lebih (Over Frequency)?", "id": "Melindungi Generator Dari Frekuensi Tinggi." },
  { "en": "Apa Itu Proteksi Frekuensi Kurang (Under Frequency)?", "id": "Melindungi Generator Dari Frekuensi Rendah." },
  { "en": "Apa Itu Transien Recovery Voltage (TRV) Pada Pemutus Sirkuit?", "id": "Tegangan Setelah Pemutusan Arus." },
  { "en": "Apa Kepanjangan Dari Istilah High Impedance Fault (HIF)?", "id": "Gangguan Impedansi Tinggi." },
  { "en": "Apa Kesulitan Utama Mendeteksi HIF?", "id": "Arus Gangguan Kecil." },
  { "en": "Apa Itu Alat Ukur Clamp Meter (Tang Ampere)?", "id": "Mengukur Arus Tanpa Memutus Sirkuit." },
  { "en": "Apa Itu Alat Ukur Power Analyzer?", "id": "Menganalisis Parameter Daya Lengkap." },
  { "en": "Apa Itu Alat Ukur Spektrometer?", "id": "Menganalisis Spektrum Cahaya Atau Sinyal." },
  { "en": "Apa Itu Transduser Dalam Konteks Mikrokontroler?", "id": "Mengubah Besaran Fisik Ke Listrik." },
  { "en": "Apa Fungsi Utama Dari Opto Triac?", "id": "Mengisolasi Sirkuit Kontrol Dan Daya AC." },
  { "en": "Apa Kepanjangan Dari Istilah Complementary Metal Oxide Semiconductor (CMOS)?", "id": "Semikonduktor Oksida Logam Komplementer." },
  { "en": "Apa Keunggulan CMOS Dibanding TTL Dalam Power Supply?", "id": "Toleransi Tegangan Lebih Besar." },
  { "en": "Apa Itu Fan Out (Keluaran Kipas) Dalam Rangkaian Digital?", "id": "Jumlah Beban Gerbang Yang Dapat Dipicu." },
  { "en": "Apa Itu Noise Margin (Batas Kebisingan) Dalam Rangkaian Digital?", "id": "Toleransi Terhadap Kebisingan." },
  { "en": "Apa Itu Multiplexing (MUX) Dalam Komunikasi Elektronik?", "id": "Mengirim Banyak Sinyal Secara Bersamaan." },
  { "en": "Apa Itu De-Multiplexing (DEMUX) Dalam Komunikasi Elektronik?", "id": "Memisahkan Kembali Sinyal." },
  { "en": "Apa Itu Simplex Communication?", "id": "Komunikasi Satu Arah Saja." },
  { "en": "Apa Itu Half Duplex Communication?", "id": "Komunikasi Dua Arah Bergantian." },
  { "en": "Apa Itu Full Duplex Communication?", "id": "Komunikasi Dua Arah Serentak." },
  { "en": "Apa Kepanjangan Dari Istilah Asynchronous Transfer Mode (ATM)?", "id": "Mode Transfer Asinkron." },
  { "en": "Apa Itu Protokol TCP/IP Dalam Jaringan Komputer?", "id": "Aturan Dasar Komunikasi Internet." },
  { "en": "Apa Kepanjangan Dari Istilah Hypertext Transfer Protocol (HTTP)?", "id": "Protokol Transfer Hiperteks." },
  { "en": "Apa Kepanjangan Dari Istilah Fiber Distributed Data Interface (FDDI)?", "id": "Antarmuka Data Terdistribusi Serat." },
  { "en": "Apa Itu Redundansi N+1 Dalam Sistem Listrik?", "id": "Satu Cadangan Untuk N Unit Operasional." },
  { "en": "Apa Itu Arsitektur Ring Dalam Jaringan Komputer?", "id": "Topologi Berbentuk Lingkaran." },
  { "en": "Apa Itu Arsitektur Bus Dalam Jaringan Komputer?", "id": "Topologi Satu Kabel Utama." },
  { "en": "Apa Itu Rangkaian Resistor Tipe Pi (π)?", "id": "Rangkaian Resistor Tiga Cabang." },
  { "en": "Apa Itu Rangkaian Resistor Tipe T (Tee)?", "id": "Rangkaian Resistor Tiga Simpul." },
  { "en": "Apa Itu Transformasi Bintang Ke Segitiga (Star Delta Transformation)?", "id": "Mengubah Tiga Resistor Bersama." },
  { "en": "Apa Itu Resistor Pull Up Dalam Rangkaian Digital?", "id": "Menarik Tegangan Ke Logika Satu." },
  { "en": "Apa Itu Resistor Pull Down Dalam Rangkaian Digital?", "id": "Menarik Tegangan Ke Logika Nol." },
  { "en": "Apa Itu Transient Voltage Suppressor (TVS) Diode?", "id": "Melindungi Dari Tegangan Lebih Mendadak." },
  { "en": "Apa Itu Optocoupler (Isolator Optik) Tipe Phototransistor?", "id": "Menggunakan Transistor Sebagai Detektor." },
  { "en": "Apa Itu Optocoupler (Isolator Optik) Tipe Photodarlington?", "id": "Menggunakan Pasangan Darlington." },
  { "en": "Apa Fungsi Utama Pasangan Darlington Dalam Transistor?", "id": "Meningkatkan Penguatan Arus." },
  { "en": "Apa Itu Transistor Power Field Effect Transistor (Power FET)?", "id": "FET Untuk Daya Tinggi." },
  { "en": "Apa Itu Kecepatan Reaksi (Response Time) Sensor?", "id": "Waktu Yang Dibutuhkan Sensor Untuk Berubah." },
  { "en": "Apa Itu Resolusi Sensor?", "id": "Perubahan Terkecil Yang Dapat Diukur." },
  { "en": "Apa Itu Kalibrasi Sensor?", "id": "Membandingkan Sensor Dengan Standar." },
  { "en": "Apa Kepanjangan Dari Istilah Heating Ventilation And Air Conditioning (HVAC)?", "id": "Pemanasan Ventilasi Dan Pendingin Udara." },
  { "en": "Apa Fungsi Utama Dari Kontaktor Dalam Rangkaian Daya?", "id": "Saklar Pengendali Daya Tinggi." },
  { "en": "Apa Itu Busbar (Batang Penghantar) Berisolasi?", "id": "Busbar Dengan Lapisan Isolasi." },
  { "en": "Apa Itu Isolator Post (Isolator Tiang) Dalam Gardu Induk?", "id": "Menopang Konduktor Busbar." },
  { "en": "Apa Itu Isolator Suspensi (Suspension Insulator) Dalam Saluran Transmisi?", "id": "Menopang Konduktor Beban Tarik." },
  { "en": "Apa Itu Pembumian Tegangan Tinggi (High Voltage Grounding)?", "id": "Menghubungkan Peralatan Tegangan Tinggi Ke Tanah." },
  { "en": "Apa Fungsi Utama Dari Lightning Arrestor (Penangkal Petir) Di Gardu Induk?", "id": "Membatasi Tegangan Lebih." },
  { "en": "Apa Itu Gardu Induk Step Down?", "id": "Menurunkan Tegangan Transmisi." },
  { "en": "Apa Itu Gardu Induk Step Up?", "id": "Menaikkan Tegangan Pembangkitan." },
  { "en": "Apa Jenis Daya Yang Diperlukan Untuk Mengisi Motor Induksi AC?", "id": "Daya Reaktif." },
  { "en": "Apa Jenis Daya Yang Digunakan Untuk Membangkitkan Medan Magnet Motor?", "id": "Daya Reaktif." },
  { "en": "Apa Itu Komponen Static Var Compensator (SVC)?", "id": "Kompensator Var Statis." },
  { "en": "Apa Fungsi Utama SVC Dalam Sistem Daya?", "id": "Mengatur Daya Reaktif Dengan Cepat." },
  { "en": "Apa Itu Pemutus Sirkuit Bertekanan Udara (Air Blast Circuit Breaker)?", "id": "Pemutus Sirkuit Berbasis Udara." },
  { "en": "Apa Itu Pemutus Sirkuit Berisi Minyak (Oil Circuit Breaker)?", "id": "Pemutus Sirkuit Berbasis Minyak." },
  { "en": "Apa Tujuan Utama Pengujian Tahanan Isolasi?", "id": "Memastikan Kualitas Isolasi." },
  { "en": "Apa Itu Dielectric Strength (Kuat Dielektrik) Bahan Isolasi?", "id": "Tegangan Maksimum Sebelum Tembus." },
  { "en": "Apa Kepanjangan Dari Istilah High Potential (Hi-Pot) Test?", "id": "Uji Tegangan Tinggi." },
  { "en": "Apa Tujuan Utama Hi-Pot Test (Uji Tegangan Tinggi)?", "id": "Menguji Integritas Isolasi." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Polystyrene?", "id": "Menyaring Frekuensi Rendah." },
  { "en": "Apa Itu Simbol Untuk Hambatan Dalam (Internal Resistance)?", "id": "r." },
  { "en": "Apa Itu Sumber Tegangan Ideal?", "id": "Hambatan Dalam Nol." },
  { "en": "Apa Itu Sumber Arus Ideal?", "id": "Hambatan Dalam Tak Terhingga." },
  { "en": "Apa Itu Resistivitas Suatu Bahan Isolator?", "id": "Tinggi." },
  { "en": "Apa Kepanjangan Dari Komponen Schottky Barrier Diode (SBD)?", "id": "Dioda Penghalang Schottky." },
  { "en": "Apa Keuntungan Utama Dioda Schottky Dibanding Dioda PN?", "id": "Kecepatan Switching Cepat." },
  { "en": "Apa Kepanjangan Dari Komponen Gate Turn Off Thyristor (GTO)?", "id": "Thyristor Matikan Gerbang." },
  { "en": "Apa Keuntungan Utama GTO Dibandingkan SCR?", "id": "Dapat Dimatikan Melalui Gerbang." },
  { "en": "Apa Kepanjangan Dari Istilah Transistor Array (TA)?", "id": "Susunan Transistor." },
  { "en": "Apa Fungsi Utama Dari Current Mirror (Cermin Arus)?", "id": "Menggandakan Arus Output." },
  { "en": "Apa Fungsi Utama Dari Op Amp Sebagai Penambah (Summer)?", "id": "Menjumlahkan Beberapa Sinyal Input." },
  { "en": "Apa Fungsi Utama Dari Op Amp Sebagai Pengurang (Subtractor)?", "id": "Mengurangi Dua Sinyal Input." },
  { "en": "Apa Itu Tegangan Offset (Offset Voltage) Pada Op Amp?", "id": "Tegangan Output Saat Input Nol." },
  { "en": "Apa Itu Rangkaian Clamper (Penjepit) Dioda?", "id": "Menggeser Level DC Sinyal." },
  { "en": "Apa Itu Rangkaian Clipper (Pemotong) Dioda?", "id": "Membatasi Amplitudo Sinyal." },
  { "en": "Apa Fungsi Utama Dari Osilator Kristal?", "id": "Menghasilkan Frekuensi Sangat Stabil." },
  { "en": "Apa Itu Kristal Piezoelektrik?", "id": "Mengubah Tekanan Ke Listrik." },
  { "en": "Apa Itu Resonator Keramik Dalam Rangkaian Osilator?", "id": "Alternatif Untuk Kristal Kuarsa." },
  { "en": "Apa Itu Rangkaian Digital Tipe Fan In?", "id": "Jumlah Input Gerbang Logika." },
  { "en": "Apa Itu Dekoder Biner Ke Oktal?", "id": "Mengubah Input Tiga Bit Ke Delapan Output." },
  { "en": "Apa Itu Dekoder Biner Ke Heksadesimal?", "id": "Mengubah Input Empat Bit Ke Enam Belas Output." },
  { "en": "Apa Itu Pencacah Modulo N (Mod-N Counter)?", "id": "Pencacah Dengan N Keadaan." },
  { "en": "Apa Itu Pencacah BCD (Binary Coded Decimal)?", "id": "Pencacah Modulo Sepuluh." },
  { "en": "Apa Itu Rangkaian Pengunci Data (Data Latch)?", "id": "Penyimpan Data Bergantung Sinyal Enable." },
  { "en": "Apa Fungsi Utama Dari Memory Address Register (MAR)?", "id": "Menyimpan Alamat Memori." },
  { "en": "Apa Fungsi Utama Dari Memory Data Register (MDR)?", "id": "Menyimpan Data Memori." },
  { "en": "Apa Itu Bus Alamat (Address Bus) Pada Komputer?", "id": "Jalur Untuk Alamat Memori." },
  { "en": "Apa Itu Bus Data (Data Bus) Pada Komputer?", "id": "Jalur Untuk Transfer Data." },
  { "en": "Apa Itu Read Cycle (Siklus Baca) Memori?", "id": "Proses Mengambil Data Dari Memori." },
  { "en": "Apa Itu Write Cycle (Siklus Tulis) Memori?", "id": "Proses Menyimpan Data Ke Memori." },
  { "en": "Apa Itu Trafo Tiga Belitan (Three Winding Transformer)?", "id": "Memiliki Satu Primer Dua Sekunder." },
  { "en": "Apa Itu Kerugian Beban Nol (No Load Losses) Pada Trafo?", "id": "Kerugian Saat Trafo Tidak Dibebani." },
  { "en": "Apa Itu Oil Level Indicator (Indikator Level Minyak) Pada Trafo?", "id": "Menunjukkan Level Minyak Trafo." },
  { "en": "Apa Fungsi Utama Dari Buchholz Relay Pada Trafo Daya?", "id": "Melindungi Dari Gangguan Internal." },
  { "en": "Apa Itu Motor Sinkron Tiga Fasa?", "id": "Motor AC Tiga Fasa Kecepatan Konstan." },
  { "en": "Apa Itu Mesin Induksi Rotor Sangkar (Squirrel Cage Rotor)?", "id": "Rotor Dengan Batang Konduktor." },
  { "en": "Apa Itu Mesin Induksi Rotor Belitan (Wound Rotor)?", "id": "Rotor Dengan Kumparan Belitan." },
  { "en": "Apa Itu Pengereman Pluging Pada Motor Induksi?", "id": "Mengubah Urutan Fasa." },
  { "en": "Apa Itu Soft Starter Pada Motor Induksi?", "id": "Mengurangi Arus Starting." },
  { "en": "Apa Itu Hubungan Wye (Star) Motor Induksi Tiga Fasa?", "id": "Belitan Terhubung Bintang." },
  { "en": "Apa Itu Hubungan Delta Motor Induksi Tiga Fasa?", "id": "Belitan Terhubung Segitiga." },
  { "en": "Apa Keuntungan Menggunakan Hubungan Bintang Untuk Starting Motor?", "id": "Mengurangi Arus Awal." },
  { "en": "Apa Fungsi Utama Dari Tachometer Generator?", "id": "Menghasilkan Tegangan Sebanding Kecepatan." },
  { "en": "Apa Itu Resistansi Isolasi (Insulation Resistance)?", "id": "Hambatan Terhadap Arus Bocor." },
  { "en": "Apa Yang Diukur Oleh Continuity Tester?", "id": "Koneksi Listrik." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Direct Current (HVDC) Line?", "id": "Saluran Arus Searah Tegangan Tinggi." },
  { "en": "Apa Itu Sistem Proteksi Pilot Wire?", "id": "Menggunakan Kabel Komunikasi Antar Ujung." },
  { "en": "Apa Itu Bus Differensial Protection?", "id": "Melindungi Area Busbar Gardu Induk." },
  { "en": "Apa Itu Recloser Dalam Sistem Distribusi Daya?", "id": "Pemutus Sirkuit Otomatis." },
  { "en": "Apa Fungsi Utama Recloser?", "id": "Memulihkan Gangguan Transien." },
  { "en": "Apa Itu Saklar Beban (Load Break Switch)?", "id": "Saklar Yang Dapat Memutus Arus Beban." },
  { "en": "Apa Fungsi Utama Dari Current Limiting Fuse?", "id": "Membatasi Arus Gangguan." },
  { "en": "Apa Itu Alat Ukur Phase Sequence Indicator?", "id": "Menentukan Urutan Fasa." },
  { "en": "Apa Itu Sensor Proximity Induktif?", "id": "Mendeteksi Benda Logam." },
  { "en": "Apa Itu Sensor Proximity Kapasitif?", "id": "Mendeteksi Benda Padat Atau Cair." },
  { "en": "Apa Fungsi Utama Dari Flow Meter (Pengukur Aliran)?", "id": "Mengukur Kecepatan Atau Volume Fluida." },
  { "en": "Apa Fungsi Utama Dari Level Sensor (Sensor Level)?", "id": "Mengukur Ketinggian Fluida." },
  { "en": "Apa Itu Wireless Sensor Network (WSN)?", "id": "Jaringan Sensor Nirkabel." },
  { "en": "Apa Kepanjangan Dari Istilah Narrowband Internet Of Things (NB-IoT)?", "id": "IoT Pita Sempit." },
  { "en": "Apa Itu Protokol Zigbee Dalam IoT?", "id": "Protokol Komunikasi Jaringan Nirkabel." },
  { "en": "Apa Itu Jaringan Komputer Mesh (Mesh Network)?", "id": "Setiap Node Terhubung Ke Node Lain." },
  { "en": "Apa Itu Network Topology (Topologi Jaringan)?", "id": "Tata Letak Fisik Jaringan." },
  { "en": "Apa Itu Baud Rate Dalam Komunikasi Serial?", "id": "Kecepatan Transfer Simbol." },
  { "en": "Apa Itu Protokol Serial RS-232?", "id": "Standar Komunikasi Serial Data." },
  { "en": "Apa Itu Protokol Serial RS-485?", "id": "Standar Komunikasi Serial Jarak Jauh." },
  { "en": "Apa Keuntungan Utama RS-485 Dibandingkan RS-232?", "id": "Jarak Transmisi Lebih Jauh." },
  { "en": "Apa Itu Pengurangan Hambatan (Resistance Reduction) Konduktor?", "id": "Menggunakan Bahan Konduktor Terbaik." },
  { "en": "Apa Itu Isolasi Kelas H (Class H Insulation)?", "id": "Suhu Maksimal Seratus Delapan Puluh Derajat Celsius (180 °C)." },
  { "en": "Apa Itu Siklus Pendinginan (Cooling Cycle) Trafo?", "id": "Proses Pendinginan Minyak Trafo." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Bayu (PLTB)?", "id": "Menggunakan Energi Angin." },
  { "en": "Apa Fungsi Utama Dari Bilah (Blade) Turbin Angin?", "id": "Menangkap Energi Angin." },
  { "en": "Apa Itu Nacelle Turbin Angin?", "id": "Rumah Generator Dan Gearbox." },
  { "en": "Apa Itu Penyetelan Pitch (Pitch Control) Turbin Angin?", "id": "Mengubah Sudut Serangan Bilah." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Terpusat (CSP)?", "id": "Menggunakan Panas Matahari Untuk Uap." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Baterai (BESS)?", "id": "Menyimpan Energi Listrik." },
  { "en": "Apa Fungsi Utama BESS Dalam Sistem Daya?", "id": "Menstabilkan Jaringan." },
  { "en": "Apa Itu Flywheel Energy Storage (FES)?", "id": "Menyimpan Energi Dalam Bentuk Kinetik." },
  { "en": "Apa Itu Superconducting Magnetic Energy Storage (SMES)?", "id": "Menyimpan Energi Dalam Medan Magnet." },
  { "en": "Apa Itu Power System Stabilizer (PSS) Pada Generator?", "id": "Meningkatkan Stabilitas Sistem Daya." },
  { "en": "Apa Itu Low Frequency Oscillation (Osilasi Frekuensi Rendah) Pada Sistem Daya?", "id": "Ayunan Daya Antar Generator." },
  { "en": "Apa Itu Sistem Proteksi Under Voltage Load Shedding (UVLS)?", "id": "Memutus Beban Saat Tegangan Rendah." },
  { "en": "Apa Itu Sistem Proteksi Over Frequency Load Shedding (OFLS)?", "id": "Memutus Beban Saat Frekuensi Tinggi." },
  { "en": "Apa Itu Power System Analysis (Analisis Sistem Daya)?", "id": "Studi Perilaku Sistem Daya." },
  { "en": "Apa Itu Analisis Aliran Beban (Load Flow Analysis)?", "id": "Menghitung Tegangan Dan Aliran Daya." },
  { "en": "Apa Itu Analisis Gangguan Hubungan Singkat (Short Circuit Analysis)?", "id": "Menghitung Arus Gangguan." },
  { "en": "Apa Itu Faktor Kebisingan (Noise Factor) Pada Rangkaian?", "id": "Penurunan SNR Akibat Rangkaian." },
  { "en": "Apa Itu Sensitivitas Receiver (Penerima)?", "id": "Daya Sinyal Minimal Yang Dapat Diterima." },
  { "en": "Apa Itu Isolasi Optik (Optical Isolation)?", "id": "Memisahkan Sirkuit Dengan Cahaya." },
  { "en": "Apa Fungsi Utama Isolasi Optik?", "id": "Mencegah Kebisingan Listrik." },
  { "en": "Apa Itu Jumper Wire (Kawat Jumper) Dalam Rangkaian?", "id": "Kabel Penghubung Sementara." },
  { "en": "Apa Itu Breadboard (Papan Roti)?", "id": "Papan Untuk Prototipe Rangkaian." },
  { "en": "Apa Itu Prototipe Rangkaian (Circuit Prototype)?", "id": "Model Rangkaian Uji Coba." },
  { "en": "Apa Kepanjangan Dari Istilah Automated Test Equipment (ATE)?", "id": "Peralatan Uji Otomatis." },
  { "en": "Apa Fungsi Utama ATE Dalam Manufaktur?", "id": "Menguji Produk Secara Otomatis." },
  { "en": "Apa Itu Non Destructive Testing (NDT) Listrik?", "id": "Pengujian Tanpa Merusak Komponen." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Polipropilena?", "id": "Sangat Stabil Untuk Frekuensi Tinggi." },
  { "en": "Apa Itu Resistansi Jenis (Specific Resistance) Bahan?", "id": "Resistivitas." },
  { "en": "Apa Yang Dimaksud Dengan Konduktivitas Bahan?", "id": "Kemampuan Menghantar Arus." },
  { "en": "Apa Satuan Dasar Yang Digunakan Untuk Konduktivitas?", "id": "Siemens Per Meter (S/m)." },
  { "en": "Apa Itu Dioda Pin (PIN Diode) Dalam Rangkaian Frekuensi Radio (RF)?", "id": "Dioda Dengan Lapisan Intrinsik." },
  { "en": "Apa Fungsi Utama Dioda Pin (PIN Diode)?", "id": "Saklar Atau Redaman Frekuensi Radio." },
  { "en": "Apa Kepanjangan Dari Komponen Diode Light Activated Silicon Controlled Rectifier (LASCR)?", "id": "SCR Diaktifkan Cahaya." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Emitter (CE)?", "id": "Emitor Di Ground." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Collector (CC)?", "id": "Kolektor Di Ground." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Base (CB)?", "id": "Basis Di Ground." },
  { "en": "Apa Keuntungan Utama Penguat Common Emitter (CE)?", "id": "Penguatan Tegangan Dan Arus Tinggi." },
  { "en": "Apa Keuntungan Utama Penguat Common Collector (CC)?", "id": "Penguatan Arus Tinggi." },
  { "en": "Apa Itu Darlington Pair (Pasangan Darlington)?", "id": "Dua Transistor Terhubung Secara Seri." },
  { "en": "Apa Keuntungan Utama Darlington Pair?", "id": "Penguatan Arus Sangat Besar." },
  { "en": "Apa Itu Penguat Operasional (Op Amp) Tipe Non Inverting?", "id": "Sinyal Output Searah Input." },
  { "en": "Apa Itu Penguat Operasional (Op Amp) Tipe Inverting?", "id": "Sinyal Output Berlawanan Fasa Input." },
  { "en": "Apa Itu Sirkuit Penyearah Gelombang Penuh (Full Wave Rectifier)?", "id": "Menyearahkan Kedua Siklus AC." },
  { "en": "Apa Sirkuit Penyearah Gelombang Setengah (Half Wave Rectifier)?", "id": "Menyearahkan Satu Siklus AC." },
  { "en": "Apa Itu Filter Pasif Dalam Rangkaian Elektronika?", "id": "Hanya Menggunakan R, L, C." },
  { "en": "Apa Itu Filter Aktif Dalam Rangkaian Elektronika?", "id": "Menggunakan Komponen Aktif Seperti Op Amp." },
  { "en": "Apa Keuntungan Utama Filter Aktif Dibanding Filter Pasif?", "id": "Penguatan Dan Impedansi Lebih Baik." },
  { "en": "Apa Kepanjangan Dari Istilah Sallen Key Filter (SKF)?", "id": "Filter Sallen Key." },
  { "en": "Apa Jenis Trafo Yang Digunakan Dalam Rangkaian Pembagi Tegangan?", "id": "Auto Trafo." },
  { "en": "Apa Itu Kerugian Dielektrik Pada Isolasi Trafo?", "id": "Energi Hilang Akibat Pemanasan Dielektrik." },
  { "en": "Apa Fungsi Utama Dari Konservator (Conservator Tank) Pada Trafo Daya?", "id": "Menampung Perubahan Volume Minyak." },
  { "en": "Apa Itu Motor Universal?", "id": "Motor Yang Dapat Beroperasi DC Atau AC." },
  { "en": "Apa Aplikasi Utama Motor Universal?", "id": "Peralatan Rumah Tangga Kecepatan Tinggi." },
  { "en": "Apa Itu Motor Shaded Pole?", "id": "Motor Induksi Satu Fasa Sederhana." },
  { "en": "Apa Fungsi Utama Dari Cincin Shading (Shading Coil) Pada Motor Shaded Pole?", "id": "Menciptakan Medan Magnet Putar." },
  { "en": "Apa Itu Tahanan Starter (Starting Resistance) Motor DC?", "id": "Mengontrol Arus Awal Motor DC." },
  { "en": "Apa Fungsi Utama Dari Flywheel (Roda Gila) Pada Motor?", "id": "Menyimpan Energi Kinetik." },
  { "en": "Apa Itu Daya Mekanik (Mechanical Power) Motor?", "id": "Daya Pada Poros Motor." },
  { "en": "Apa Itu Konsep Torsi Beban (Load Torque)?", "id": "Torsi Yang Diberikan Oleh Beban." },
  { "en": "Apa Kepanjangan Dari Istilah Permanent Magnet Synchronous Motor (PMSM)?", "id": "Motor Sinkron Magnet Permanen." },
  { "en": "Apa Keuntungan Utama PMSM Dibandingkan Motor Induksi?", "id": "Efisiensi Tinggi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP)?", "id": "Menggunakan Energi Panas Bumi." },
  { "en": "Apa Itu Geothermal Energy (Energi Panas Bumi)?", "id": "Panas Dari Inti Bumi." },
  { "en": "Apa Kepanjangan Dari Istilah Distributed Network Protocol (DNP3)?", "id": "Protokol Jaringan Terdistribusi." },
  { "en": "Apa Fungsi Utama DNP3 Dalam Sistem Daya?", "id": "Komunikasi Antar Peralatan Otomasi." },
  { "en": "Apa Itu Remote Terminal Unit (RTU) Dalam SCADA?", "id": "Mengumpulkan Data Jarak Jauh." },
  { "en": "Apa Itu Programmable Automation Controller (PAC)?", "id": "Kombinasi PLC Dan PC." },
  { "en": "Apa Kepanjangan Dari Istilah High Reliability (Hi-Rel)?", "id": "Keandalan Tinggi." },
  { "en": "Apa Itu Penuaan (Aging) Komponen Elektronika?", "id": "Degradasi Kinerja Seiring Waktu." },
  { "en": "Apa Itu Batas Suhu Kerja (Operating Temperature Limit) Komponen?", "id": "Suhu Maksimum Yang Diizinkan." },
  { "en": "Apa Itu Termal Runaway (Pelarian Termal) Pada Transistor?", "id": "Peningkatan Suhu Yang Merusak." },
  { "en": "Apa Fungsi Utama Dari Heat Sink (Pendingin)?", "id": "Membuang Panas Dari Komponen." },
  { "en": "Apa Itu Dielektrik Breakdown Voltage (DBV)?", "id": "Tegangan Tembus Bahan Isolasi." },
  { "en": "Apa Itu Permitivitas Relatif (Relative Permittivity) Bahan?", "id": "Perbandingan Permitivitas Bahan Dan Ruang Hampa." },
  { "en": "Apa Nama Lain Untuk Permitivitas Relatif?", "id": "Konstanta Dielektrik." },
  { "en": "Apa Itu Kehilangan Disipasi (Dissipation Loss) Kapasitor?", "id": "Energi Hilang Dalam Kapasitor." },
  { "en": "Apa Kepanjangan Dari Istilah Power Supply Rejection Ratio (PSRR)?", "id": "Rasio Penolakan Catu Daya." },
  { "en": "Apa Fungsi Utama Dari Current Sense Resistor?", "id": "Mengukur Arus Melalui Tegangan Jatuh." },
  { "en": "Apa Itu Resistor Shunt Daya?", "id": "Resistor Untuk Mengukur Arus Besar." },
  { "en": "Apa Itu Penguat Instrumentasi (Instrumentation Amplifier)?", "id": "Penguat Dengan CMRR Tinggi." },
  { "en": "Apa Keunggulan Utama Penguat Instrumentasi?", "id": "Menguatkan Sinyal Kecil Secara Presisi." },
  { "en": "Apa Itu Rangkaian Konverter Tegangan Ke Arus (V/I Converter)?", "id": "Mengubah Tegangan Input Ke Arus Output." },
  { "en": "Apa Itu Rangkaian Konverter Arus Ke Tegangan (I/V Converter)?", "id": "Mengubah Arus Input Ke Tegangan Output." },
  { "en": "Apa Itu Gerbang Logika Schmitt Trigger?", "id": "Gerbang Dengan Histeresis." },
  { "en": "Apa Itu Encoder Prioritas (Priority Encoder)?", "id": "Encoder Yang Mengutamakan Input Tertinggi." },
  { "en": "Apa Itu Dekoder Biner Ke Tujuh Segmen (Seven Segment Decoder)?", "id": "Mengubah Biner Menjadi Kode Tampilan." },
  { "en": "Apa Itu Ripple Counter (Pencacah Riak)?", "id": "Pencacah Asinkron." },
  { "en": "Apa Itu Ring Counter (Pencacah Cincin)?", "id": "Pencacah Sekuensial Dengan Feedback." },
  { "en": "Apa Itu Johnson Counter (Pencacah Johnson)?", "id": "Pencacah Cincin Terpelintir." },
  { "en": "Apa Fungsi Utama Dari Komponen Induktor Dalam Rangkaian Konverter DC-DC?", "id": "Menyimpan Dan Melepaskan Energi." },
  { "en": "Apa Itu Konverter DC-DC Tipe Buck?", "id": "Menurunkan Tegangan DC." },
  { "en": "Apa Itu Konverter DC-DC Tipe Boost?", "id": "Menaikkan Tegangan DC." },
  { "en": "Apa Itu Konverter DC-DC Tipe Buck Boost?", "id": "Menurunkan Atau Menaikkan Tegangan DC." },
  { "en": "Apa Kepanjangan Dari Istilah High Frequency (HF)?", "id": "Frekuensi Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Very High Frequency (VHF)?", "id": "Frekuensi Sangat Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Ultra High Frequency (UHF)?", "id": "Frekuensi Ultra Tinggi." },
  { "en": "Apa Itu Transmisi Gelombang Mikro (Microwave Transmission)?", "id": "Komunikasi Menggunakan Gelombang Mikro." },
  { "en": "Apa Itu Waveguide (Pandu Gelombang)?", "id": "Struktur Untuk Memandu Gelombang." },
  { "en": "Apa Itu Isolasi Kaca (Glass Insulation) Pada Saluran Transmisi?", "id": "Kaca Sebagai Bahan Isolasi." },
  { "en": "Apa Itu Isolasi Polimer (Polymer Insulation) Pada Saluran Transmisi?", "id": "Polimer Sebagai Bahan Isolasi." },
  { "en": "Apa Keunggulan Isolator Polimer Dibanding Isolator Kaca?", "id": "Lebih Ringan Dan Tahan Vandalisme." },
  { "en": "Apa Fungsi Utama Dari Corona Ring Pada Isolator Tegangan Tinggi?", "id": "Mengurangi Efek Corona." },
  { "en": "Apa Itu Alat Ukur Galvanometer?", "id": "Mendeteksi Arus Listrik Kecil." },
  { "en": "Apa Itu Alat Ukur Picoammeter?", "id": "Mengukur Arus Sangat Kecil." },
  { "en": "Apa Itu Alat Ukur Nano Volt Meter?", "id": "Mengukur Tegangan Sangat Kecil." },
  { "en": "Apa Itu Analisis Fourier (Fourier Analysis)?", "id": "Memecah Sinyal Ke Frekuensi Sinusoidal." },
  { "en": "Apa Itu Transformasi Laplace (Laplace Transform)?", "id": "Mengubah Fungsi Waktu Ke Domain S." },
  { "en": "Apa Fungsi Utama Transformasi Laplace (Laplace Transform)?", "id": "Menganalisis Rangkaian RLC." },
  { "en": "Apa Itu Metode Analisis Node (Nodal Analysis)?", "id": "Menganalisis Berdasarkan Tegangan Node." },
  { "en": "Apa Itu Metode Analisis Mesh (Mesh Analysis)?", "id": "Menganalisis Berdasarkan Arus Loop." },
  { "en": "Apa Itu Theorema Superposisi?", "id": "Menghitung Respon Rangkaian Dengan Satu Sumber Aktif." },
  { "en": "Apa Itu Teorema Thevenin?", "id": "Menyederhanakan Rangkaian Ke Sumber Tegangan Ekivalen." },
  { "en": "Apa Itu Teorema Norton?", "id": "Menyederhanakan Rangkaian Ke Sumber Arus Ekivalen." },
  { "en": "Apa Yang Dimaksud Dengan Pengujian Non Linear Load?", "id": "Menguji Beban Yang Menghasilkan Harmonisa." },
  { "en": "Apa Itu Sistem Tenaga Tak Terputus (UPS) Tipe Ganda Konversi?", "id": "Mengubah AC Ke DC Lalu Ke AC." },
  { "en": "Apa Keuntungan Utama UPS Tipe Ganda Konversi?", "id": "Output Sangat Stabil Dan Terisolasi." },
  { "en": "Apa Itu Sistem Power Quality Monitoring?", "id": "Mengawasi Kualitas Daya Listrik." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Terapung (Floating Solar)?", "id": "Panel Surya Di Atas Permukaan Air." },
  { "en": "Apa Keuntungan Utama Pembangkit Listrik Tenaga Surya Terapung?", "id": "Mengurangi Penguapan Air Dan Pendinginan." },
  { "en": "Apa Itu Sistem Pembangkit Listrik Skala Kecil (Small Scale Generation)?", "id": "Pembangkit Di Bawah Satu Mega Watt (1 MW)." },
  { "en": "Apa Itu Net Metering Dalam Sistem Tenaga Surya?", "id": "Penghitungan Daya Dua Arah." },
  { "en": "Apa Itu Electric Vehicle (EV) Charging Level 1?", "id": "Pengisian Dengan Stop Kontak Rumah." },
  { "en": "Apa Itu Electric Vehicle (EV) Charging Level 2?", "id": "Pengisian Dengan Pengisi Daya Lebih Tinggi." },
  { "en": "Apa Itu Electric Vehicle (EV) Charging Level 3?", "id": "Pengisian Cepat DC (DC Fast Charging)." },
  { "en": "Apa Kepanjangan Dari Istilah Vehicle To Grid (V2G)?", "id": "Kendaraan Ke Jaringan." },
  { "en": "Apa Fungsi Utama V2G Dalam Sistem Daya?", "id": "EV Memberi Daya Ke Grid." },
  { "en": "Apa Kepanjangan Dari Istilah Distributed Energy Resource (DER)?", "id": "Sumber Energi Terdistribusi." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Mika?", "id": "Sangat Stabil Dan Tahan Suhu Tinggi." },
  { "en": "Apa Itu Tahanan Non Linear?", "id": "Hambatan Berubah Karena Tegangan." },
  { "en": "Apa Itu Super Konduktivitas Bahan?", "id": "Konduktivitas Tak Terbatas." },
  { "en": "Apa Kepanjangan Dari Komponen Light Dependent Resistor (LDR)?", "id": "Resistor Bergantung Cahaya." },
  { "en": "Apa Yang Terjadi Pada LDR Saat Intensitas Cahaya Meningkat?", "id": "Hambatan Menurun." },
  { "en": "Apa Kepanjangan Dari Komponen Shockley Diode (SD)?", "id": "Dioda Empat Lapisan." },
  { "en": "Apa Kepanjangan Dari Komponen Step Recovery Diode (SRD)?", "id": "Dioda Pemulihan Langkah." },
  { "en": "Apa Fungsi Utama Dioda Step Recovery (SRD)?", "id": "Membentuk Pulsa Sangat Cepat." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Source (CS) Pada FET?", "id": "Source Di Ground." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Gate (CG) Pada FET?", "id": "Gate Di Ground." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Pada FET?", "id": "Drain Di Ground." },
  { "en": "Apa Keuntungan Utama Penguat Common Drain (CD)?", "id": "Impedansi Input Tinggi." },
  { "en": "Apa Keuntungan Utama Penguat Common Gate (CG)?", "id": "Operasi Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Tegangan Gate Source (VGS) Pada FET?", "id": "Tegangan Antara Gate Dan Source." },
  { "en": "Apa Itu Tegangan Pinch Off (VP) Pada JFET?", "id": "Tegangan Gerbang Yang Memutus Saluran." },
  { "en": "Apa Itu Frekuensi Gain Bandwidth Product (GBWP) Op Amp?", "id": "Batas Frekuensi Op Amp." },
  { "en": "Apa Itu Penguat Tipe Bridge (Jembatan)?", "id": "Output Tegangan Ganda." },
  { "en": "Apa Itu Filter Tipe Butterworth?", "id": "Respon Frekuensi Datar." },
  { "en": "Apa Itu Filter Tipe Chebyshev?", "id": "Respon Dengan Rippel." },
  { "en": "Apa Itu Filter Tipe Bessel?", "id": "Penundaan Waktu Konstan." },
  { "en": "Apa Kepanjangan Dari Istilah High Definition Audio (HDA)?", "id": "Audio Definisi Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Digital Audio Workstation (DAW)?", "id": "Stasiun Kerja Audio Digital." },
  { "en": "Apa Itu Komponen Induktor Dalam Konteks Rangkaian Choke?", "id": "Menghambat Arus DC." },
  { "en": "Apa Itu Trafo Resonansi (Resonant Transformer)?", "id": "Trafo Yang Bekerja Pada Frekuensi Resonansi." },
  { "en": "Apa Itu Auto Trafo Variabel (Variac)?", "id": "Trafo Tegangan Output Variabel." },
  { "en": "Apa Fungsi Utama Dari Pendingin Udara Paksa (Forced Air Cooling) Pada Trafo Daya?", "id": "Meningkatkan Pembuangan Panas." },
  { "en": "Apa Itu Motor DC Kompensasi?", "id": "Motor DC Dengan Belitan Kompensasi." },
  { "en": "Apa Itu Motor DC Magnet Permanen (PMDC)?", "id": "Menggunakan Magnet Permanen Untuk Medan." },
  { "en": "Apa Keuntungan Utama Motor PMDC?", "id": "Tidak Perlu Arus Medan." },
  { "en": "Apa Itu Motor AC Repulsi?", "id": "Motor AC Dengan Komutator." },
  { "en": "Apa Itu Slip Kritis Pada Motor Induksi?", "id": "Slip Saat Torsi Maksimum." },
  { "en": "Apa Fungsi Utama Dari Relay Pelindung Beban Lebih Termal?", "id": "Melindungi Dari Pemanasan Berlebih." },
  { "en": "Apa Itu Relay Waktu Tunda (Time Delay Relay)?", "id": "Relai Dengan Keterlambatan Waktu." },
  { "en": "Apa Fungsi Utama Dari Pemutus Sirkuit Arus Sisa (Residual Current Circuit Breaker/RCCB)?", "id": "Melindungi Dari Arus Sisa." },
  { "en": "Apa Itu Isolator Gas (Gas Insulated Substation/GIS)?", "id": "Gardu Induk Terisolasi Gas SF₆." },
  { "en": "Apa Keuntungan Utama GIS Dibandingkan Gardu Konvensional?", "id": "Ukuran Lebih Kecil." },
  { "en": "Apa Itu Sistem Proteksi Busbar Diferensial?", "id": "Melindungi Busbar." },
  { "en": "Apa Itu Power Line Carrier Communication (PLCC)?", "id": "Komunikasi Melalui Saluran Daya." },
  { "en": "Apa Fungsi Utama PLCC Dalam Sistem Daya?", "id": "Komunikasi Antar Gardu Induk." },
  { "en": "Apa Kepanjangan Dari Istilah Power System Automation (PSA)?", "id": "Otomasi Sistem Daya." },
  { "en": "Apa Itu Sistem Pemantauan Kondisi (Condition Monitoring)?", "id": "Mengawasi Kesehatan Peralatan." },
  { "en": "Apa Itu Diagnosis Prediktif (Predictive Diagnostics)?", "id": "Memprediksi Kegagalan Peralatan." },
  { "en": "Apa Itu Sensor Induktif (Inductive Sensor)?", "id": "Mendeteksi Logam." },
  { "en": "Apa Itu Sensor Ultrasonik (Ultrasonic Sensor)?", "id": "Menggunakan Gelombang Suara Untuk Jarak." },
  { "en": "Apa Itu Sensor Kapasitif (Capacitive Sensor)?", "id": "Mendeteksi Perubahan Kapasitansi." },
  { "en": "Apa Itu Pengukuran Non Kontrak (Non Contact Measurement)?", "id": "Pengukuran Tanpa Menyentuh." },
  { "en": "Apa Itu Resolusi (Resolution) Dalam ADC?", "id": "Perubahan Input Terkecil." },
  { "en": "Apa Itu Akurasi (Accuracy) Dalam ADC?", "id": "Kesamaan Nilai Ukur Dengan Nilai Sebenarnya." },
  { "en": "Apa Itu Linearitas (Linearity) Dalam ADC?", "id": "Hubungan Linear Input Dan Output." },
  { "en": "Apa Itu Quantization Error (Kesalahan Kuantisasi) Dalam ADC?", "id": "Kesalahan Akibat Pembulatan." },
  { "en": "Apa Itu Pipeline ADC?", "id": "ADC Kecepatan Tinggi Multi Tahap." },
  { "en": "Apa Itu Flash ADC?", "id": "ADC Kecepatan Sangat Tinggi." },
  { "en": "Apa Itu Serial In Parallel Out (SIPO) Register?", "id": "Input Serial Output Paralel." },
  { "en": "Apa Itu Parallel In Serial Out (PISO) Register?", "id": "Input Paralel Output Serial." },
  { "en": "Apa Itu Arithmetic Logic Unit (ALU)?", "id": "Unit Logika Aritmatika." },
  { "en": "Apa Fungsi Utama ALU Dalam Mikroprosesor?", "id": "Melakukan Operasi Aritmatika Dan Logika." },
  { "en": "Apa Itu Instruction Register (IR) Dalam Mikroprosesor?", "id": "Menyimpan Instruksi Saat Ini." },
  { "en": "Apa Itu Program Counter (PC) Dalam Mikroprosesor?", "id": "Menyimpan Alamat Instruksi Selanjutnya." },
  { "en": "Apa Itu Mikroprosesor Von Neumann Architecture?", "id": "Memori Data Dan Program Sama." },
  { "en": "Apa Itu Mikroprosesor Harvard Architecture?", "id": "Memori Data Dan Program Terpisah." },
  { "en": "Apa Keuntungan Utama Harvard Architecture?", "id": "Transfer Data Lebih Cepat." },
  { "en": "Apa Itu Real Time Operating System (RTOS)?", "id": "Sistem Operasi Waktu Nyata." },
  { "en": "Apa Keunggulan Utama RTOS Dalam Sistem Embedded?", "id": "Waktu Tanggapan Dapat Diprediksi." },
  { "en": "Apa Itu Internet Protocol (IP)?", "id": "Protokol Komunikasi Jaringan." },
  { "en": "Apa Kepanjangan Dari Istilah Address Resolution Protocol (ARP)?", "id": "Protokol Resolusi Alamat." },
  { "en": "Apa Fungsi Utama ARP Dalam Jaringan?", "id": "Memetakan Alamat IP Ke MAC." },
  { "en": "Apa Itu Protokol Message Queuing Telemetry Transport (MQTT)?", "id": "Protokol Pesan IoT Ringan." },
  { "en": "Apa Itu Latency (Latensi) Dalam Komunikasi Data?", "id": "Waktu Tunda Transmisi." },
  { "en": "Apa Itu Throughput (Throughput) Dalam Komunikasi Data?", "id": "Laju Data Yang Berhasil Ditransfer." },
  { "en": "Apa Itu Noise Figure (Angka Kebisingan)?", "id": "Ukuran Kualitas Receiver." },
  { "en": "Apa Itu Power Added Efficiency (PAE)?", "id": "Efisiensi Penguat Daya." },
  { "en": "Apa Itu Sistem Power Factor Correction (PFC) Pasif?", "id": "Menggunakan Kapasitor Dan Induktor." },
  { "en": "Apa Itu Sistem Power Factor Correction (PFC) Aktif?", "id": "Menggunakan Elektronika Daya." },
  { "en": "Apa Keuntungan Utama PFC Aktif?", "id": "Faktor Daya Mendekati Satu." },
  { "en": "Apa Kepanjangan Dari Istilah High Voltage Alternating Current (HVAC) Cable?", "id": "Kabel AC Tegangan Tinggi." },
  { "en": "Apa Itu Thermal Rating Kabel?", "id": "Arus Maksimum Berdasarkan Suhu." },
  { "en": "Apa Itu Kabel Konsentris (Concentric Cable)?", "id": "Kabel Dengan Konduktor Melingkar." },
  { "en": "Apa Itu Jaringan Listrik Loop (Loop Network)?", "id": "Jaringan Tertutup." },
  { "en": "Apa Itu Jaringan Listrik Radial (Radial Network)?", "id": "Jaringan Terbuka Satu Arah." },
  { "en": "Apa Keuntungan Utama Jaringan Loop (Loop Network)?", "id": "Keandalan Tinggi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Biomassa (PLTBm)?", "id": "Menggunakan Bahan Organik." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Sampah (PLTSa)?", "id": "Menggunakan Sampah Kota." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Laut (OTEC)?", "id": "Menggunakan Perbedaan Suhu Laut." },
  { "en": "Apa Itu Kapasitas Terpasang (Installed Capacity) Pembangkit?", "id": "Daya Maksimum Yang Dapat Dihasilkan." },
  { "en": "Apa Itu Faktor Kapasitas (Capacity Factor) Pembangkit?", "id": "Daya Aktual Dibagi Kapasitas Terpasang." },
  { "en": "Apa Itu Sistem Tarif Listrik Waktu Penggunaan (Time Of Use/TOU)?", "id": "Tarif Berubah Sesuai Waktu." },
  { "en": "Apa Itu Peak Load (Beban Puncak) Dalam Sistem Daya?", "id": "Permintaan Daya Tertinggi." },
  { "en": "Apa Itu Base Load (Beban Dasar) Dalam Sistem Daya?", "id": "Permintaan Daya Minimal." },
  { "en": "Apa Kepanjangan Dari Istilah Demand Side Management (DSM)?", "id": "Manajemen Sisi Permintaan." },
  { "en": "Apa Fungsi Utama DSM Dalam Sistem Daya?", "id": "Mengubah Pola Konsumsi Beban." },
  { "en": "Apa Itu Mikro Grid (Microgrid)?", "id": "Sistem Daya Skala Lokal Kecil." },
  { "en": "Apa Keuntungan Utama Mikro Grid (Microgrid)?", "id": "Dapat Beroperasi Terpisah Dari Grid Utama." },
  { "en": "Apa Itu Sistem Energi Terbarukan (Renewable Energy System)?", "id": "Sumber Energi Yang Dapat Diperbarui." },
  { "en": "Apa Itu Kendaraan Listrik Sel Bahan Bakar (Fuel Cell Electric Vehicle/FCEV)?", "id": "Menggunakan Hidrogen Untuk Listrik." },
  { "en": "Apa Produk Samping Utama FCEV?", "id": "Air Dan Panas." },
  { "en": "Apa Kepanjangan Dari Istilah Battery Electric Vehicle (BEV)?", "id": "Kendaraan Listrik Baterai." },
  { "en": "Apa Itu Range Anxiety (Kecemasan Jarak Tempuh) EV?", "id": "Takut Kehabisan Daya Baterai." },
  { "en": "Apa Itu Pengisi Daya Induktif (Inductive Charger) EV?", "id": "Pengisian Tanpa Kabel." },
  { "en": "Apa Itu Robotika Dalam Teknik Elektro?", "id": "Desain Dan Aplikasi Robot." },
  { "en": "Apa Itu Aktuator Pneumatik?", "id": "Aktuator Berbasis Udara Bertekanan." },
  { "en": "Apa Itu Aktuator Hidrolik?", "id": "Aktuator Berbasis Fluida Cair Bertekanan." },
  { "en": "Apa Itu Kecerdasan Buatan (Artificial Intelligence/AI) Dalam Elektro?", "id": "Sistem Komputer Yang Meniru Otak." },
  { "en": "Apa Itu Pembelajaran Mesin (Machine Learning/ML)?", "id": "Algoritma Komputer Belajar Dari Data." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Polikarbonat?", "id": "Sangat Stabil Suhu Dan Waktu." },
  { "en": "Apa Itu Thermistor Dengan Hambatan Nol (Zero Resistance)?", "id": "Superkonduktor." },
  { "en": "Apa Itu Koefisien Suhu Hambatan Negatif (NTC)?", "id": "Hambatan Menurun Ketika Suhu Naik." },
  { "en": "Apa Itu Koefisien Suhu Hambatan Positif (PTC)?", "id": "Hambatan Naik Ketika Suhu Naik." },
  { "en": "Apa Kepanjangan Dari Komponen Constant Current Diode (CCD)?", "id": "Dioda Arus Konstan." },
  { "en": "Apa Fungsi Utama Dioda Arus Konstan (CCD)?", "id": "Menjaga Arus Tetap Konstan." },
  { "en": "Apa Kepanjangan Dari Komponen Transient Voltage Suppressor (TVS) Diode?", "id": "Dioda Penekan Tegangan Transien." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Source (CS) Dengan Drain Diberi Beban Resistor?", "id": "Penguat Tegangan." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Dengan Drain Diberi Beban Induktor?", "id": "Penguat Buffer." },
  { "en": "Apa Fungsi Utama Penguat Audio (Audio Amplifier)?", "id": "Meningkatkan Daya Sinyal Audio." },
  { "en": "Apa Itu Komponen Transistor Untuk Daya (Power Transistor)?", "id": "Transistor Dengan Kemampuan Daya Tinggi." },
  { "en": "Apa Itu Penguat Kelas C (Class C Amplifier)?", "id": "Aktif Kurang Dari Setengah Siklus." },
  { "en": "Apa Itu Penguat Kelas D (Class D Amplifier)?", "id": "Penguat Switching Digital." },
  { "en": "Apa Keuntungan Utama Penguat Kelas D (Class D Amplifier)?", "id": "Efisiensi Daya Sangat Tinggi." },
  { "en": "Apa Itu Resonansi Paralel Dalam Rangkaian RLC?", "id": "Arus Total Minimum." },
  { "en": "Apa Itu Resonansi Seri Dalam Rangkaian RLC?", "id": "Impedansi Total Minimum." },
  { "en": "Apa Itu Rangkaian Clamper Negatif?", "id": "Menggeser Sinyal Ke Sisi Negatif." },
  { "en": "Apa Itu Rangkaian Clamper Positif?", "id": "Menggeser Sinyal Ke Sisi Positif." },
  { "en": "Apa Itu Filter Band Reject (Pita Tolak)?", "id": "Menolak Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu Notch Filter Dalam Rangkaian Filter?", "id": "Menolak Frekuensi Tunggal." },
  { "en": "Apa Itu Attenuator (Pelemah Sinyal) Dalam Rangkaian?", "id": "Mengurangi Amplitudo Sinyal." },
  { "en": "Apa Itu Tegangan Pemicu (Trigger Voltage) Pada SCR?", "id": "Tegangan Minimum Untuk Menghidupkan." },
  { "en": "Apa Itu Arus Latching (Latching Current) Pada Thyristor?", "id": "Arus Minimum Untuk Tetap Hidup." },
  { "en": "Apa Itu Rangkaian Commutation (Komutasi) Pada Thyristor?", "id": "Proses Mematikan Thyristor." },
  { "en": "Apa Kepanjangan Dari Istilah Forced Commutation?", "id": "Komutasi Paksa." },
  { "en": "Apa Kepanjangan Dari Istilah Line Commutation?", "id": "Komutasi Saluran Daya AC." },
  { "en": "Apa Jenis Trafo Yang Digunakan Pada Rangkaian Sensor Arus?", "id": "Trafo Arus (CT)." },
  { "en": "Apa Fungsi Utama Dari Ventilasi Alamiah (Natural Cooling) Pada Trafo?", "id": "Pendinginan Udara Secara Alami." },
  { "en": "Apa Itu Trafo Dengan Belitan Tembaga?", "id": "Menggunakan Bahan Tembaga Untuk Kumparan." },
  { "en": "Apa Keunggulan Utama Belitan Tembaga Dibanding Belitan Aluminium?", "id": "Konduktivitas Lebih Baik." },
  { "en": "Apa Itu Motor DC Separately Excited?", "id": "Medan Eksitasi Terpisah Dari Armatur." },
  { "en": "Apa Itu Motor DC Self Excited?", "id": "Medan Eksitasi Terhubung Ke Armatur." },
  { "en": "Apa Jenis Motor Yang Memiliki Torsi Awal Sedang Hingga Rendah?", "id": "Motor DC Shunt." },
  { "en": "Apa Itu Motor DC Kompon Kumulatif?", "id": "Fluks Medan Seri Dan Shunt Saling Mendukung." },
  { "en": "Apa Itu Motor DC Kompon Diferensial?", "id": "Fluks Medan Seri Dan Shunt Saling Melawan." },
  { "en": "Apa Itu Mesin Induksi Dua Kecepatan?", "id": "Motor Dengan Dua Jumlah Kutub Berbeda." },
  { "en": "Apa Fungsi Utama Dari Starter Motor Y-Δ (Star-Delta)?", "id": "Mengurangi Arus Awal Motor Induksi." },
  { "en": "Apa Itu Pemutus Sirkuit Bertegangan Tinggi (High Voltage Circuit Breaker/HVC)?", "id": "Pemutus Sirkuit Untuk Tegangan Tinggi." },
  { "en": "Apa Itu Relay Jarak (Distance Relay)?", "id": "Relai Proteksi Saluran Transmisi." },
  { "en": "Apa Fungsi Utama Relay Jarak (Distance Relay)?", "id": "Mendeteksi Gangguan Berdasarkan Impedansi." },
  { "en": "Apa Itu Sistem Proteksi Busbar (Busbar Protection)?", "id": "Melindungi Busbar Dari Gangguan." },
  { "en": "Apa Itu Sistem Proteksi Under Voltage (Tegangan Kurang)?", "id": "Melindungi Peralatan Dari Tegangan Rendah." },
  { "en": "Apa Itu Sistem Proteksi Over Voltage (Tegangan Lebih)?", "id": "Melindungi Peralatan Dari Tegangan Tinggi." },
  { "en": "Apa Itu Power System Oscillation (Osilasi Sistem Daya)?", "id": "Ayunan Daya Tidak Stabil." },
  { "en": "Apa Itu Analisis Stabilitas Transien (Transient Stability Analysis)?", "id": "Studi Kestabilan Setelah Gangguan Besar." },
  { "en": "Apa Itu Analisis Stabilitas Sudut Rotor (Rotor Angle Stability Analysis)?", "id": "Studi Kestabilan Sudut Beban Generator." },
  { "en": "Apa Kepanjangan Dari Istilah Wide Area Monitoring System (WAMS)?", "id": "Sistem Pemantauan Area Luas." },
  { "en": "Apa Fungsi Utama WAMS Dalam Sistem Daya?", "id": "Memantau Kondisi Jaringan Secara Luas." },
  { "en": "Apa Itu Phasor Measurement Unit (PMU)?", "id": "Alat Ukur Sinkronisasi Tinggi." },
  { "en": "Apa Fungsi Utama PMU Dalam WAMS?", "id": "Memberikan Pengukuran Waktu Nyata." },
  { "en": "Apa Itu Real Time Pricing (Harga Waktu Nyata) Listrik?", "id": "Tarif Berubah Setiap Jam." },
  { "en": "Apa Itu Demand Response (Respon Permintaan) Dalam Sistem Daya?", "id": "Mengurangi Beban Saat Harga Tinggi." },
  { "en": "Apa Kepanjangan Dari Istilah Automated Meter Reading (AMR)?", "id": "Pembacaan Meter Otomatis." },
  { "en": "Apa Itu Load Forecasting (Peramalan Beban) Sistem Daya?", "id": "Memprediksi Permintaan Listrik Masa Depan." },
  { "en": "Apa Itu Analisis Keandalan (Reliability Analysis) Sistem Daya?", "id": "Menilai Kemampuan Sistem Menyediakan Daya." },
  { "en": "Apa Itu Sensor Proximity Magnetik?", "id": "Mendeteksi Benda Bermagnet." },
  { "en": "Apa Itu Sensor Ultrasonik Tipe Through Beam?", "id": "Menggunakan Pemancar Dan Penerima Terpisah." },
  { "en": "Apa Itu Sensor Ultrasonik Tipe Diffuse?", "id": "Menggunakan Pemancar Dan Penerima Sama." },
  { "en": "Apa Itu Sensor Kecepatan Putar Optik?", "id": "Menggunakan Cahaya Untuk Mengukur Kecepatan." },
  { "en": "Apa Itu Thermistor Probe?", "id": "Thermistor Dengan Selubung Pelindung." },
  { "en": "Apa Itu Sensor Suhu Infra Merah?", "id": "Mengukur Suhu Tanpa Kontak Fisik." },
  { "en": "Apa Itu Sinyal Analog Tipe Current Loop (4-20 mA)?", "id": "Representasi Nilai Dengan Arus." },
  { "en": "Apa Keunggulan Utama Sinyal Current Loop (4-20 mA)?", "id": "Tahan Terhadap Noise." },
  { "en": "Apa Kepanjangan Dari Istilah Human Machine Interface (HMI) Touch Screen?", "id": "Antarmuka Mesin Manusia Layar Sentuh." },
  { "en": "Apa Itu Software Supervisory Control And Data Acquisition (SCADA)?", "id": "Software Untuk Kontrol Dan Akuisisi Data." },
  { "en": "Apa Itu Distributed Control System (DCS)?", "id": "Sistem Kontrol Terdistribusi." },
  { "en": "Apa Fungsi Utama DCS Dalam Industri Proses?", "id": "Mengontrol Proses Skala Besar." },
  { "en": "Apa Itu Modul Input Digital (Digital Input Module) PLC?", "id": "Menerima Sinyal Digital." },
  { "en": "Apa Itu Modul Output Digital (Digital Output Module) PLC?", "id": "Mengirim Sinyal Digital." },
  { "en": "Apa Itu Modul Input Analog (Analog Input Module) PLC?", "id": "Menerima Sinyal Analog." },
  { "en": "Apa Itu Modul Output Analog (Analog Output Module) PLC?", "id": "Mengirim Sinyal Analog." },
  { "en": "Apa Itu Protokol Komunikasi Fieldbus?", "id": "Standar Jaringan Komunikasi Industri." },
  { "en": "Apa Itu Protokol Ethernet Industrial?", "id": "Ethernet Untuk Lingkungan Industri." },
  { "en": "Apa Itu Protokol Media Access Control (MAC)?", "id": "Alamat Fisik Perangkat Jaringan." },
  { "en": "Apa Kepanjangan Dari Istilah Quality Of Service (QoS)?", "id": "Kualitas Pelayanan Jaringan." },
  { "en": "Apa Fungsi Utama QoS Dalam Jaringan Komunikasi?", "id": "Mengelola Prioritas Trafik Data." },
  { "en": "Apa Itu Jaringan Komputer Topologi Pohon (Tree Topology)?", "id": "Topologi Gabungan Bintang Dan Bus." },
  { "en": "Apa Itu Jaringan Komputer Topologi Mesh (Mesh Topology)?", "id": "Setiap Node Terhubung Ke Node Lain." },
  { "en": "Apa Itu Jaringan Komputer Topologi Hibrida (Hybrid Topology)?", "id": "Gabungan Beberapa Topologi Dasar." },
  { "en": "Apa Itu Sistem Power Factor Correction (PFC) Tiga Fasa?", "id": "Koreksi Faktor Daya Untuk Sistem Tiga Fasa." },
  { "en": "Apa Itu Harmonic Distortion (Distorsi Harmonisa)?", "id": "Perubahan Bentuk Gelombang Sinus." },
  { "en": "Apa Itu Total Harmonic Distortion (THD)?", "id": "Total Distorsi Harmonisa." },
  { "en": "Apa Fungsi Utama Filter Harmonisa Pasif?", "id": "Menyerap Harmonisa Tertentu." },
  { "en": "Apa Fungsi Utama Filter Harmonisa Aktif?", "id": "Menginjeksi Arus Untuk Membatalkan Harmonisa." },
  { "en": "Apa Itu Pembumian Tahanan Rendah (Low Resistance Grounding/LRG)?", "id": "Pentanahan Melalui Resistor Rendah." },
  { "en": "Apa Itu Pembumian Solid (Solid Grounding)?", "id": "Pentanahan Langsung Tanpa Hambatan." },
  { "en": "Apa Keuntungan Utama Pembumian Solid (Solid Grounding)?", "id": "Mengurangi Tegangan Lebih." },
  { "en": "Apa Itu Pemutus Sirkuit Bertekanan Minyak (Oil Circuit Breaker/OCB)?", "id": "Menggunakan Minyak Sebagai Pemadam Busur." },
  { "en": "Apa Itu Pemutus Sirkuit Bertekanan Gas SF₆ (SF₆ Circuit Breaker)?", "id": "Menggunakan Gas SF₆ Sebagai Pemadam Busur." },
  { "en": "Apa Keunggulan Utama Pemutus Sirkuit Gas SF₆?", "id": "Pemadaman Busur Sangat Cepat." },
  { "en": "Apa Itu Pengujian Termografi (Thermography Test)?", "id": "Menggunakan Kamera Infra Merah." },
  { "en": "Apa Tujuan Utama Pengujian Termografi?", "id": "Mendeteksi Titik Panas." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Gelombang Laut (Ocean Wave Energy)?", "id": "Menggunakan Energi Gelombang Laut." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Arus Laut (Ocean Current Energy)?", "id": "Menggunakan Energi Arus Laut." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Angin Lepas Pantai (Offshore Wind Farm)?", "id": "Turbin Angin Di Tengah Laut." },
  { "en": "Apa Keuntungan Utama Turbin Angin Lepas Pantai?", "id": "Angin Lebih Kuat Dan Stabil." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Pompa Air (Pumped Hydro Storage)?", "id": "Menyimpan Energi Dengan Air." },
  { "en": "Apa Itu Pengisi Daya Baterai Tipe Linear?", "id": "Menggunakan Trafo Dan Regulator Linear." },
  { "en": "Apa Itu Pengisi Daya Baterai Tipe Switching?", "id": "Menggunakan Konverter DC-DC." },
  { "en": "Apa Keuntungan Utama Pengisi Daya Tipe Switching?", "id": "Efisiensi Tinggi Dan Ukuran Kecil." },
  { "en": "Apa Itu Pengisian Cepat (Fast Charging) Baterai EV?", "id": "Mengisi Dalam Waktu Singkat." },
  { "en": "Apa Itu Sistem Kendali Tiga Posisi (Three Position Control)?", "id": "Tiga Keadaan Output (On, Off, Tengah)." },
  { "en": "Apa Itu Sistem Kendali Hibrida (Hybrid Control System)?", "id": "Menggabungkan Kontrol Digital Dan Analog." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Poliester?", "id": "Umum Digunakan." },
  { "en": "Apa Itu Resistansi Termal (Thermal Resistance)?", "id": "Hambatan Terhadap Aliran Panas." },
  { "en": "Apa Satuan Dasar Untuk Resistansi Termal?", "id": "Derajat Celsius Per Watt (°C/W)." },
  { "en": "Apa Itu Dioda Emitter Cahaya (Light Emitter Diode)?", "id": "LED." },
  { "en": "Apa Itu Efek Piezo Elektrik?", "id": "Tekanan Menghasilkan Tegangan." },
  { "en": "Apa Kepanjangan Dari Komponen Four Layer Diode (Dioda Empat Lapisan)?", "id": "Shockley Diode." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Source (CS) Dengan Beban Kapasitor?", "id": "Filter Frekuensi Tinggi." },
  { "en": "Apa Itu Penguat Tipe Push Pull (Dorong Tarik)?", "id": "Menggunakan Dua Transistor." },
  { "en": "Apa Keunggulan Utama Penguat Tipe Push Pull?", "id": "Menghilangkan Distorsi Harmonisa Genap." },
  { "en": "Apa Itu Penguat Diferensial (Differential Amplifier)?", "id": "Menguatkan Perbedaan Dua Input." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Bridge (Jembatan)?", "id": "Meningkatkan Daya Output." },
  { "en": "Apa Kepanjangan Dari Istilah Class AB Power Amplifier?", "id": "Penguat Daya Kelas AB." },
  { "en": "Apa Kepanjangan Dari Istilah Class D Power Amplifier?", "id": "Penguat Daya Kelas D." },
  { "en": "Apa Itu Rangkaian Pembentuk Pulsa (Pulse Shaper)?", "id": "Mengubah Bentuk Gelombang." },
  { "en": "Apa Itu Rangkaian Penerus Pulsa (Pulse Stretcher)?", "id": "Memperpanjang Durasi Pulsa." },
  { "en": "Apa Itu Rangkaian Penunda Pulsa (Pulse Delay)?", "id": "Menunda Kedatangan Pulsa." },
  { "en": "Apa Itu Rangkaian Pengunci (Lockout Circuit)?", "id": "Mencegah Operasi Tidak Diinginkan." },
  { "en": "Apa Itu Rangkaian Pelindung Dioda (Diode Protection Circuit)?", "id": "Melindungi Dari Tegangan Balik." },
  { "en": "Apa Itu Thyristor Tipe Reverse Blocking Triode Thyristor (RBT)?", "id": "Thyristor Dengan Kemampuan Tegangan Balik." },
  { "en": "Apa Itu Rangkaian Thyristor Bridge?", "id": "Rectifier Dengan Thyristor." },
  { "en": "Apa Keuntungan Utama Rectifier Thyristor Dibanding Rectifier Dioda?", "id": "Output Dapat Dikontrol." },
  { "en": "Apa Itu Trafo Dengan Tegangan Sekunder Nol?", "id": "Hubungan Singkat." },
  { "en": "Apa Itu Trafo Dengan Arus Sekunder Nol?", "id": "Beban Terbuka." },
  { "en": "Apa Itu Trafo Jenis Shell Type?", "id": "Kumparan Di Dalam Inti." },
  { "en": "Apa Itu Trafo Jenis Core Type?", "id": "Inti Di Dalam Kumparan." },
  { "en": "Apa Fungsi Utama Dari Ventilasi Paksa Minyak (Forced Oil Cooling) Pada Trafo Daya?", "id": "Meningkatkan Pendinginan Minyak." },
  { "en": "Apa Itu Bushing Kapasitif (Capacitive Bushing) Pada Trafo Daya?", "id": "Bushing Dengan Lapisan Kapasitor." },
  { "en": "Apa Itu Motor DC PMDC Dengan Sikat?", "id": "Motor DC Magnet Permanen." },
  { "en": "Apa Itu Motor DC PMDC Tanpa Sikat?", "id": "Motor BLDC." },
  { "en": "Apa Keuntungan Utama Motor PMDC Dibanding Motor DC Shunt?", "id": "Ukuran Lebih Kecil." },
  { "en": "Apa Itu Motor Stepper Unipolar?", "id": "Membutuhkan Satu Catu Daya Per Fasa." },
  { "en": "Apa Itu Motor Stepper Bipolar?", "id": "Membutuhkan Dua Catu Daya Per Fasa." },
  { "en": "Apa Itu Drive Motor Open Loop (Loop Terbuka)?", "id": "Tidak Ada Sensor Kecepatan." },
  { "en": "Apa Itu Drive Motor Closed Loop (Loop Tertutup)?", "id": "Menggunakan Sensor Kecepatan." },
  { "en": "Apa Keunggulan Utama Drive Motor Closed Loop?", "id": "Kecepatan Lebih Akurat." },
  { "en": "Apa Kepanjangan Dari Istilah Motor Control Unit (MCU)?", "id": "Unit Kontrol Motor." },
  { "en": "Apa Fungsi Utama MCU Dalam Electric Vehicle (EV)?", "id": "Mengontrol Motor Traksi." },
  { "en": "Apa Itu Proteksi Under Current (Arus Kurang)?", "id": "Melindungi Dari Arus Yang Terlalu Rendah." },
  { "en": "Apa Itu Proteksi Reverse Power (Daya Balik)?", "id": "Mencegah Aliran Daya Balik." },
  { "en": "Apa Itu Proteksi Jarak (Distance Protection) Mho Relay?", "id": "Relai Jarak Tipe Mho." },
  { "en": "Apa Itu Proteksi Jarak (Distance Protection) Impedance Relay?", "id": "Relai Jarak Tipe Impedansi." },
  { "en": "Apa Itu Sistem Proteksi Pilot Relaying?", "id": "Menggunakan Komunikasi Antar Gardu." },
  { "en": "Apa Itu Sistem Proteksi Unit Protection?", "id": "Melindungi Area Tertentu." },
  { "en": "Apa Itu Pembumian Reaktor (Reactor Grounding)?", "id": "Pentanahan Melalui Reaktor." },
  { "en": "Apa Fungsi Utama Reaktor Pentanahan?", "id": "Membatasi Arus Gangguan." },
  { "en": "Apa Itu Metering Point (Titik Pengukuran) Dalam Sistem Daya?", "id": "Lokasi Pengukuran Daya." },
  { "en": "Apa Itu Power System State Estimation?", "id": "Memperkirakan Keadaan Jaringan." },
  { "en": "Apa Itu Supervisory Control Dalam SCADA?", "id": "Kontrol Jarak Jauh." },
  { "en": "Apa Itu Data Acquisition Dalam SCADA?", "id": "Pengambilan Data Jarak Jauh." },
  { "en": "Apa Kepanjangan Dari Istilah Human Interface Device (HID)?", "id": "Perangkat Antarmuka Manusia." },
  { "en": "Apa Itu Sensor Suhu Resistance Temperature Detector (RTD)?", "id": "Sensor Suhu Berbasis Hambatan." },
  { "en": "Apa Bahan Utama RTD Yang Paling Umum?", "id": "Platina." },
  { "en": "Apa Itu Sensor Suhu Thermistor?", "id": "Sensor Suhu Semikonduktor." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Foil?", "id": "Strain Gauge Berbentuk Foil." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Semikonduktor?", "id": "Strain Gauge Berbahan Semikonduktor." },
  { "en": "Apa Keunggulan Strain Gauge Semikonduktor?", "id": "Sensitivitas Lebih Tinggi." },
  { "en": "Apa Itu Linear Variable Differential Transformer (LVDT)?", "id": "Sensor Posisi Linier." },
  { "en": "Apa Itu Rotational Variable Differential Transformer (RVDT)?", "id": "Sensor Posisi Sudut." },
  { "en": "Apa Itu Resolusi Sudut (Angular Resolution) Encoder?", "id": "Perubahan Sudut Terkecil." },
  { "en": "Apa Itu Encoder Absolut?", "id": "Memberikan Posisi Absolut." },
  { "en": "Apa Itu Encoder Inkremental?", "id": "Memberikan Perubahan Posisi." },
  { "en": "Apa Itu Rangkaian Konverter Tegangan Ke Frekuensi (V/F Converter)?", "id": "Mengubah Tegangan Input Ke Frekuensi Output." },
  { "en": "Apa Itu Rangkaian Konverter Frekuensi Ke Tegangan (F/V Converter)?", "id": "Mengubah Frekuensi Input Ke Tegangan Output." },
  { "en": "Apa Kepanjangan Dari Istilah High Pass Filter (HPF) Aktif?", "id": "Penyaring Lolos Tinggi Aktif." },
  { "en": "Apa Kepanjangan Dari Istilah Low Pass Filter (LPF) Aktif?", "id": "Penyaring Lolos Rendah Aktif." },
  { "en": "Apa Itu Gerbang Logika AND Dengan Tiga Input?", "id": "Output Satu Jika Semua Input Satu." },
  { "en": "Apa Itu Gerbang Logika OR Dengan Tiga Input?", "id": "Output Satu Jika Salah Satu Input Satu." },
  { "en": "Apa Itu Karnaugh Map (K-Map) Tiga Variabel?", "id": "Diagram Penyederhanaan Tiga Variabel." },
  { "en": "Apa Itu Karnaugh Map (K-Map) Empat Variabel?", "id": "Diagram Penyederhanaan Empat Variabel." },
  { "en": "Apa Itu Don't Care Condition Dalam K-Map?", "id": "Kondisi Yang Tidak Dipakai." },
  { "en": "Apa Itu Multiplexer (MUX) Empat Ke Satu?", "id": "Memilih Empat Input Ke Satu Output." },
  { "en": "Apa Itu Demultiplexer (DEMUX) Satu Ke Empat?", "id": "Mengarahkan Satu Input Ke Empat Output." },
  { "en": "Apa Itu Flip Flop Tipe Master Slave?", "id": "Dua Flip Flop Yang Terhubung." },
  { "en": "Apa Itu Race Around Condition Dalam Flip Flop?", "id": "Kondisi Balapan Yang Tidak Stabil." },
  { "en": "Apa Fungsi Utama Dari Power On Reset (POR) Circuit?", "id": "Meriset Sistem Saat Daya Dihidupkan." },
  { "en": "Apa Itu Watchdog Timer (WDT) Dalam Mikroprosesor?", "id": "Mendeteksi Kegagalan Sistem." },
  { "en": "Apa Itu Interrupt (Interupsi) Dalam Mikroprosesor?", "id": "Sinyal Yang Menghentikan Proses Utama." },
  { "en": "Apa Itu Polling (Pencacahan) Dalam Komunikasi Mikroprosesor?", "id": "CPU Memeriksa Status Perangkat." },
  { "en": "Apa Itu Direct Memory Access (DMA)?", "id": "Transfer Data Tanpa CPU." },
  { "en": "Apa Keunggulan Utama DMA Dalam Mikroprosesor?", "id": "Transfer Data Lebih Cepat." },
  { "en": "Apa Kepanjangan Dari Istilah Bus Interface Unit (BIU)?", "id": "Unit Antarmuka Bus." },
  { "en": "Apa Kepanjangan Dari Istilah Execution Unit (EU)?", "id": "Unit Eksekusi." },
  { "en": "Apa Itu Pipeline (Pipa) Dalam Mikroprosesor?", "id": "Proses Instruksi Secara Bersamaan." },
  { "en": "Apa Kepanjangan Dari Istilah Reduced Instruction Set Computer (RISC)?", "id": "Komputer Set Instruksi Disederhanakan." },
  { "en": "Apa Kepanjangan Dari Istilah Complex Instruction Set Computer (CISC)?", "id": "Komputer Set Instruksi Kompleks." },
  { "en": "Apa Keunggulan Utama RISC Dibandingkan CISC?", "id": "Desain Lebih Sederhana." },
  { "en": "Apa Itu Sistem Tenaga Tak Terputus (UPS) Tipe Ferro Resonant?", "id": "Menggunakan Trafo Resonansi." },
  { "en": "Apa Kepanjangan Dari Istilah Static Transfer Switch (STS)?", "id": "Saklar Transfer Statis." },
  { "en": "Apa Fungsi Utama STS Dalam Sistem Daya?", "id": "Transfer Daya Antar Sumber Sangat Cepat." },
  { "en": "Apa Itu Konsep Power Quality (Kualitas Daya) Dalam Listrik?", "id": "Derajat Penyimpangan Tegangan Dan Arus." },
  { "en": "Apa Itu Flicker (Kedip) Dalam Kualitas Daya?", "id": "Variasi Tegangan Cepat." },
  { "en": "Apa Itu Notching (Takik) Dalam Kualitas Daya?", "id": "Distorsi Tegangan Sinyal AC." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Skala Besar (Utility Scale Solar)?", "id": "Panel Surya Untuk Jaringan Utama." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Angin Skala Besar (Utility Scale Wind)?", "id": "Turbin Angin Untuk Jaringan Utama." },
  { "en": "Apa Fungsi Utama Dari Trafo Step Up Di Pembangkit Listrik?", "id": "Menaikkan Tegangan Ke Level Transmisi." },
  { "en": "Apa Itu Busbar Berisolasi Udara (Air Insulated Busbar)?", "id": "Busbar Diisolasi Udara." },
  { "en": "Apa Itu Busbar Berisolasi Gas (Gas Insulated Busbar)?", "id": "Busbar Diisolasi Gas SF₆." },
  { "en": "Apa Itu Pembumian Kapasitif (Capacitive Grounding)?", "id": "Pentanahan Melalui Kapasitor." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Polipropilena Metallized?", "id": "Menangani Arus Tinggi." },
  { "en": "Apa Itu Resistansi Suhu Non Linear?", "id": "Hambatan Berubah Secara Tidak Linier Dengan Suhu." },
  { "en": "Apa Itu Efek Seebeck Dalam Termokopel?", "id": "Perbedaan Suhu Menciptakan Tegangan." },
  { "en": "Apa Itu Efek Peltier Dalam Termokopel?", "id": "Arus Menciptakan Perbedaan Suhu." },
  { "en": "Apa Kepanjangan Dari Komponen Silicon Controlled Rectifier (SCR)?", "id": "Penyearah Terkontrol Silikon." },
  { "en": "Apa Kepanjangan Dari Komponen Gate Turn Off (GTO) Thyristor?", "id": "Thyristor Matikan Gerbang." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Dengan Drain Diberi Beban Induktor?", "id": "Penguat Buffer." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Gate (CG) Dengan Gate Di Ground?", "id": "Penguat Tegangan Frekuensi Tinggi." },
  { "en": "Apa Itu Frekuensi Cut Off (Titik Potong) Op Amp?", "id": "Frekuensi Dimana Gain Turun." },
  { "en": "Apa Itu Rangkaian Penguat Trans Impedansi?", "id": "Mengubah Arus Input Ke Tegangan Output." },
  { "en": "Apa Itu Rangkaian Penguat Trans Konduktansi?", "id": "Mengubah Tegangan Input Ke Arus Output." },
  { "en": "Apa Fungsi Utama Dari Komparator (Comparator) Tegangan Nol?", "id": "Mendeteksi Titik Nol." },
  { "en": "Apa Itu Rangkaian Differentiator (Diferensiator) Aktif?", "id": "Menggunakan Op Amp." },
  { "en": "Apa Itu Rangkaian Integrator (Integrator) Aktif?", "id": "Menggunakan Op Amp." },
  { "en": "Apa Itu Rangkaian Filter Switched Capacitor?", "id": "Filter Yang Dikendalikan Jam." },
  { "en": "Apa Itu Rangkaian Phase Detector (Detektor Fasa)?", "id": "Mengukur Perbedaan Fasa Dua Sinyal." },
  { "en": "Apa Fungsi Utama Phase Locked Loop (PLL)?", "id": "Menjaga Sinkronisasi Frekuensi Dan Fasa." },
  { "en": "Apa Itu Rangkaian Multiplexer (MUX) Delapan Ke Satu?", "id": "Memilih Delapan Input Ke Satu Output." },
  { "en": "Apa Itu Rangkaian Demultiplexer (DEMUX) Satu Ke Delapan?", "id": "Mengarahkan Satu Input Ke Delapan Output." },
  { "en": "Apa Itu Rangkaian Pencacah Up Down (Naik Turun)?", "id": "Dapat Mencacah Naik Dan Turun." },
  { "en": "Apa Itu Rangkaian Pencacah BCD (Binary Coded Decimal)?", "id": "Menghitung Nol Hingga Sembilan." },
  { "en": "Apa Itu Rangkaian Pencacah Synchronous (Sinkron)?", "id": "Flip Flop Dipicu Secara Serentak." },
  { "en": "Apa Itu Rangkaian Pencacah Asynchronous (Asinkron)?", "id": "Output Flip Flop Memicu Yang Lain." },
  { "en": "Apa Itu Rangkaian Register Penyimpan Data?", "id": "Sekumpulan Flip Flop." },
  { "en": "Apa Itu Rangkaian Decoder (Dekoder) Tujuh Segmen?", "id": "Mengubah BCD Ke Tampilan Tujuh Segmen." },
  { "en": "Apa Itu Transistor Logic Level Shifter?", "id": "Mengubah Level Tegangan Logika." },
  { "en": "Apa Itu Power MOSFET Tipe Enhancement Mode?", "id": "Membutuhkan Tegangan Gerbang Positif." },
  { "en": "Apa Itu Power MOSFET Tipe Depletion Mode?", "id": "Membutuhkan Tegangan Gerbang Negatif." },
  { "en": "Apa Kepanjangan Dari Istilah High Electron Mobility Transistor (HEMT)?", "id": "Transistor Mobilitas Elektron Tinggi." },
  { "en": "Apa Keunggulan Utama HEMT Dalam Rangkaian RF?", "id": "Kinerja Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Trafo Dengan Rasio Belitan 1:1?", "id": "Trafo Isolasi." },
  { "en": "Apa Fungsi Utama Trafo Isolasi?", "id": "Memisahkan Sirkuit Secara Elektrik." },
  { "en": "Apa Itu Tegangan Tembus Minyak Trafo?", "id": "Tegangan Maksimum Sebelum Minyak Gagal." },
  { "en": "Apa Fungsi Utama Dari Breather (Pernapasan) Pada Trafo Daya?", "id": "Menjaga Kualitas Minyak Dari Kelembaban." },
  { "en": "Apa Itu Sistem Pendinginan Trafo ONAN?", "id": "Pendinginan Minyak Alami Udara Alami." },
  { "en": "Apa Itu Sistem Pendinginan Trafo ONAF?", "id": "Pendinginan Minyak Alami Udara Paksa." },
  { "en": "Apa Itu Motor DC PMDC Yang Menggunakan Elektronika Daya?", "id": "Motor BLDC." },
  { "en": "Apa Jenis Motor Yang Memiliki Torsi Awal Rendah Dan Kecepatan Konstan?", "id": "Motor Sinkron." },
  { "en": "Apa Itu Sistem Kontrol Kecepatan Motor Tipe Tachometer Feedback?", "id": "Menggunakan Tachometer Untuk Umpan Balik." },
  { "en": "Apa Itu Inverter Tipe Square Wave (Gelombang Kotak)?", "id": "Inverter Dengan Output Gelombang Kotak." },
  { "en": "Apa Itu Inverter Tipe Modified Sine Wave (Gelombang Sinus Modifikasi)?", "id": "Inverter Output Gelombang Kotak Bertahap." },
  { "en": "Apa Itu Inverter Tipe Pure Sine Wave (Gelombang Sinus Murni)?", "id": "Inverter Output Gelombang Sinus Murni." },
  { "en": "Apa Keunggulan Utama Inverter Pure Sine Wave?", "id": "Kualitas Daya Sangat Baik." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overcurrent Inverse Time?", "id": "Waktu Kerja Berbanding Terbalik Dengan Arus." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overcurrent Definite Time?", "id": "Waktu Kerja Konstan." },
  { "en": "Apa Itu Sistem Proteksi Ground Fault (Gangguan Tanah)?", "id": "Melindungi Dari Arus Bocor Ke Tanah." },
  { "en": "Apa Fungsi Utama Pemutus Sirkuit Vakum (Vacuum Circuit Breaker/VCB)?", "id": "Memutus Arus Dalam Ruang Hampa." },
  { "en": "Apa Keunggulan Utama Pemutus Sirkuit Vakum?", "id": "Ukuran Kecil Dan Tidak Ada Api." },
  { "en": "Apa Itu Sistem Pembumian Tipe Resistor Rendah (LRG)?", "id": "Pentanahan Dengan Resistor Rendah." },
  { "en": "Apa Itu Pembumian Reaktor (Reactor Grounding) Dengan Reaktor?", "id": "Pentanahan Melalui Reaktor." },
  { "en": "Apa Itu Isolator Keramik (Ceramic Insulator) Pada Saluran Transmisi?", "id": "Isolator Berbahan Keramik." },
  { "en": "Apa Itu Isolator Komposit (Composite Insulator) Pada Saluran Transmisi?", "id": "Isolator Berbahan Polimer Dan Fiberglass." },
  { "en": "Apa Itu Jaringan Komunikasi Serat Optik Tipe Multi Mode?", "id": "Serat Optik Dengan Banyak Jalur Cahaya." },
  { "en": "Apa Itu Jaringan Komunikasi Serat Optik Tipe Single Mode?", "id": "Serat Optik Dengan Satu Jalur Cahaya." },
  { "en": "Apa Keunggulan Utama Serat Optik Single Mode?", "id": "Jarak Transmisi Sangat Jauh." },
  { "en": "Apa Itu Wavelength Division Multiplexing (WDM)?", "id": "Mengirim Banyak Sinyal Menggunakan Panjang Gelombang Berbeda." },
  { "en": "Apa Fungsi Utama WDM Dalam Jaringan Serat Optik?", "id": "Meningkatkan Kapasitas Transmisi." },
  { "en": "Apa Itu Protokol Serial I²C (Inter Integrated Circuit)?", "id": "Protokol Komunikasi Dua Kawat." },
  { "en": "Apa Itu Protokol Serial SPI (Serial Peripheral Interface)?", "id": "Protokol Komunikasi Empat Kawat." },
  { "en": "Apa Keunggulan Utama Protokol SPI Dibandingkan I²C?", "id": "Kecepatan Lebih Tinggi." },
  { "en": "Apa Itu Jaringan Komputer Topologi Bintang (Star Topology)?", "id": "Semua Perangkat Terhubung Ke Pusat." },
  { "en": "Apa Itu Jaringan Komputer Topologi Bus (Bus Topology)?", "id": "Semua Perangkat Terhubung Ke Satu Kabel." },
  { "en": "Apa Itu Jaringan Komputer Topologi Ring (Ring Topology)?", "id": "Perangkat Terhubung Membentuk Lingkaran." },
  { "en": "Apa Kepanjangan Dari Istilah Power Over Ethernet (PoE)?", "id": "Daya Melalui Ethernet." },
  { "en": "Apa Fungsi Utama PoE Dalam Jaringan?", "id": "Mengirim Daya Dan Data Melalui Kabel Yang Sama." },
  { "en": "Apa Itu Power Quality (Kualitas Daya) Tipe Transient?", "id": "Gangguan Daya Durasi Sangat Singkat." },
  { "en": "Apa Itu Power Quality (Kualitas Daya) Tipe Short Duration Variation?", "id": "Gangguan Daya Durasi Singkat." },
  { "en": "Apa Itu Power Quality (Kualitas Daya) Tipe Long Duration Variation?", "id": "Gangguan Daya Durasi Panjang." },
  { "en": "Apa Itu Analisis Stabilitas Tegangan (Voltage Stability Analysis)?", "id": "Studi Kemampuan Sistem Mempertahankan Tegangan." },
  { "en": "Apa Itu Analisis Stabilitas Frekuensi (Frequency Stability Analysis)?", "id": "Studi Kemampuan Sistem Mempertahankan Frekuensi." },
  { "en": "Apa Itu Analisis Stabilitas Rotor Sudut (Rotor Angle Stability Analysis)?", "id": "Studi Kemampuan Generator Menjaga Sinkronisasi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Angin Vertikal Axis Wind Turbine (VAWT)?", "id": "Turbin Angin Sumbu Vertikal." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Angin Horizontal Axis Wind Turbine (HAWT)?", "id": "Turbin Angin Sumbu Horizontal." },
  { "en": "Apa Keunggulan Utama Turbin Angin Sumbu Vertikal (VAWT)?", "id": "Tidak Perlu Mekanisme Yaw." },
  { "en": "Apa Itu Sistem Kontrol Yaw (Yaw Control) Turbin Angin?", "id": "Mengubah Arah Turbin Menghadap Angin." },
  { "en": "Apa Itu Sistem Kontrol Pitch (Pitch Control) Turbin Angin?", "id": "Mengubah Sudut Bilah Turbin." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Tipe Concentrating Solar Power (CSP)?", "id": "Menggunakan Panas Matahari Untuk Uap." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Tipe Parabolic Trough (Palung Parabola)?", "id": "CSP Dengan Kolektor Parabola." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Surya Tipe Solar Tower (Menara Surya)?", "id": "CSP Dengan Kolektor Menara." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Compressed Air Energy Storage (CAES)?", "id": "Menyimpan Energi Dengan Udara Bertekanan." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Pumped Heat Energy Storage (PHES)?", "id": "Menyimpan Energi Dengan Proses Panas." },
  { "en": "Apa Itu Sistem Manajemen Energi (Energy Management System/EMS)?", "id": "Mengoptimalkan Penggunaan Energi." },
  { "en": "Apa Fungsi Utama EMS Dalam Sistem Daya?", "id": "Mengontrol Dan Mengoptimalkan Operasi." },
  { "en": "Apa Itu Sensor Posisi Hall Effect?", "id": "Mendeteksi Medan Magnet." },
  { "en": "Apa Fungsi Utama Hall Effect Sensor Dalam Motor BLDC?", "id": "Mendeteksi Posisi Rotor." },
  { "en": "Apa Itu Sensor Proximity Fotoelektrik?", "id": "Mendeteksi Objek Dengan Cahaya." },
  { "en": "Apa Itu Sensor Proximity Fotoelektrik Tipe Through Beam?", "id": "Menggunakan Pemancar Dan Penerima Terpisah." },
  { "en": "Apa Itu Sensor Proximity Fotoelektrik Tipe Diffuse?", "id": "Menggunakan Refleksi Objek." },
  { "en": "Apa Itu Sensor Proximity Fotoelektrik Tipe Retro Reflective?", "id": "Menggunakan Reflektor." },
  { "en": "Apa Itu Protokol Industrial Control System (ICS)?", "id": "Standar Komunikasi Kontrol Industri." },
  { "en": "Apa Itu Protokol Industrial Control System (ICS) Modbus RTU?", "id": "Protokol Serial Modbus." },
  { "en": "Apa Itu Protokol Industrial Control System (ICS) Profinet?", "id": "Protokol Ethernet Real Time." },
  { "en": "Apa Itu Protokol Industrial Control System (ICS) Ethernet/IP?", "id": "Protokol Ethernet Industrial." },
  { "en": "Apa Itu Rangkaian Resistor Tipe Bridge (Jembatan)?", "id": "Empat Resistor Dalam Loop Tertutup." },
  { "en": "Apa Fungsi Utama Rangkaian Resistor Jembatan Wheatstone?", "id": "Mengukur Hambatan Yang Tidak Diketahui." },
  { "en": "Apa Itu Rangkaian Resistor R-2R Ladder?", "id": "Rangkaian Untuk Konverter Digital Ke Analog." },
  { "en": "Apa Itu Rangkaian Resistor Pembagi Tegangan?", "id": "Dua Resistor Seri Untuk Membagi Tegangan." },
  { "en": "Apa Itu Rangkaian Resistor Pembagi Arus?", "id": "Dua Resistor Paralel Untuk Membagi Arus." },
  { "en": "Apa Kepanjangan Dari Istilah Very Low Frequency (VLF)?", "id": "Frekuensi Sangat Rendah." },
  { "en": "Apa Kepanjangan Dari Istilah Low Frequency (LF)?", "id": "Frekuensi Rendah." },
  { "en": "Apa Kepanjangan Dari Istilah Medium Frequency (MF)?", "id": "Frekuensi Menengah." },
  { "en": "Apa Kepanjangan Dari Istilah Short Wave (SW)?", "id": "Gelombang Pendek." },
  { "en": "Apa Kepanjangan Dari Istilah Long Wave (LW)?", "id": "Gelombang Panjang." },
  { "en": "Apa Kepanjangan Dari Istilah Microwave (MW)?", "id": "Gelombang Mikro." },
  { "en": "Apa Itu Microwave Antenna (Antena Gelombang Mikro)?", "id": "Antena Untuk Gelombang Mikro." },
  { "en": "Apa Itu Radar Cross Section (RCS)?", "id": "Ukuran Target Dilihat Oleh Radar." },
  { "en": "Apa Itu Sistem Kendali Fuzzy Logic?", "id": "Kontrol Berbasis Aturan Bahasa." },
  { "en": "Apa Keunggulan Utama Kendali Fuzzy Logic?", "id": "Mampu Menangani Ketidakpastian." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Elektrolit Aluminium?", "id": "Menyimpan Muatan Besar." },
  { "en": "Apa Itu Dioda Varicap (Variable Capacitance Diode)?", "id": "Dioda Dengan Kapasitansi Variabel." },
  { "en": "Apa Aplikasi Utama Dioda Varicap (Variable Capacitance Diode)?", "id": "Rangkaian Penala Frekuensi." },
  { "en": "Apa Kepanjangan Dari Komponen Light Activated SCR (LASCR)?", "id": "SCR Diaktifkan Cahaya." },
  { "en": "Apa Itu BJT Tipe NPN?", "id": "Basis P, Emitor Dan Kolektor N." },
  { "en": "Apa Itu BJT Tipe PNP?", "id": "Basis N, Emitor Dan Kolektor P." },
  { "en": "Apa Keuntungan Utama FET Tipe Junction Field Effect Transistor (JFET)?", "id": "Tahan Radiasi Lebih Baik." },
  { "en": "Apa Itu Operasi Transistor Tipe Switching?", "id": "Berfungsi Sebagai Saklar." },
  { "en": "Apa Itu Operasi Transistor Tipe Aktif?", "id": "Berfungsi Sebagai Penguat." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Base (CB) Dengan Emitter Diberi Beban Resistor?", "id": "Penguat Tegangan Frekuensi Tinggi." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Collector (CC) Dengan Kolektor Diberi Beban Kapasitor?", "id": "Filter Frekuensi Tinggi." },
  { "en": "Apa Itu Tegangan Input Offset (Input Offset Voltage) Op Amp?", "id": "Tegangan Input Yang Membuat Output Nol." },
  { "en": "Apa Itu Arus Input Bias (Input Bias Current) Op Amp?", "id": "Arus Rata Rata Input Op Amp." },
  { "en": "Apa Itu Rangkaian Penyearah Gelombang Penuh Tipe Center Tap (CT)?", "id": "Menggunakan Dua Dioda Dan Trafo CT." },
  { "en": "Apa Itu Rangkaian Penyearah Gelombang Penuh Tipe Jembatan (Bridge)?", "id": "Menggunakan Empat Dioda." },
  { "en": "Apa Keuntungan Utama Rectifier Tipe Jembatan (Bridge)?", "id": "Tidak Butuh Trafo Center Tap." },
  { "en": "Apa Itu Faktor Rippel (Ripple Factor) Dalam Rectifier?", "id": "Ukuran Kualitas Tegangan DC Output." },
  { "en": "Apa Itu Kapasitor Filter (Filter Capacitor) Dalam Rectifier?", "id": "Mengurangi Rippel." },
  { "en": "Apa Itu Sirkuit Penekan (Snubber Circuit) Dalam Thyristor?", "id": "Melindungi Dari Perubahan Tegangan Cepat." },
  { "en": "Apa Itu Trafo Dengan Tegangan Input Lebih Tinggi Dari Output?", "id": "Trafo Step Down." },
  { "en": "Apa Itu Trafo Dengan Tegangan Input Lebih Rendah Dari Output?", "id": "Trafo Step Up." },
  { "en": "Apa Itu Trafo Current (Arus) Untuk Rangkaian Proteksi?", "id": "Mengukur Arus Untuk Relay." },
  { "en": "Apa Itu Motor Sinkron Excitation (Eksitasi)?", "id": "Pemberian Arus DC Ke Rotor." },
  { "en": "Apa Fungsi Utama Dari Damper Winding (Kumparan Peredam) Pada Motor Sinkron?", "id": "Menstabilkan Operasi Dan Memulai Motor." },
  { "en": "Apa Itu Motor Induksi Dua Kecepatan Tipe Pole Changing?", "id": "Mengubah Jumlah Kutub Stator." },
  { "en": "Apa Itu Motor Induksi Rotor Belitan (Wound Rotor) Dengan Sikat Dan Cincin Slip?", "id": "Motor Dengan Hambatan Eksternal Rotor." },
  { "en": "Apa Keuntungan Utama Motor Induksi Rotor Belitan?", "id": "Torsi Awal Tinggi Dan Kontrol Kecepatan." },
  { "en": "Apa Fungsi Utama Relay Over Current (Arus Lebih) Tipe IDMT?", "id": "Melindungi Dari Arus Lebih Dengan Karakteristik Waktu." },
  { "en": "Apa Kepanjangan Dari Istilah Inverse Definite Minimum Time (IDMT)?", "id": "Waktu Minimum Definitif Terbalik." },
  { "en": "Apa Itu Relay Proteksi Differential (Diferensial) Persen?", "id": "Relai Diferensial Dengan Persentase Slope." },
  { "en": "Apa Itu Proteksi Over Flux (Fluks Lebih) Pada Trafo?", "id": "Melindungi Dari Fluks Magnetik Berlebih." },
  { "en": "Apa Itu Pemutus Sirkuit Dengan Pemadam Busur Magnetik (Magnetic Blowout)?", "id": "Menggunakan Medan Magnet." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Grounding Arus Terbatas?", "id": "Pentanahan Dengan Hambatan Atau Reaktor." },
  { "en": "Apa Itu Jaringan Komputer Topologi Bintang (Star Topology) Dengan Hub?", "id": "Terpusat Pada Hub Atau Switch." },
  { "en": "Apa Itu Jaringan Komputer Topologi Ring (Ring Topology) Dengan Token Passing?", "id": "Menggunakan Token Untuk Akses." },
  { "en": "Apa Itu Protokol Serial Universal Asynchronous Receiver Transmitter (UART)?", "id": "Protokol Serial Asinkron." },
  { "en": "Apa Itu Protokol Serial Synchronous Serial Interface (SSI)?", "id": "Protokol Serial Sinkron." },
  { "en": "Apa Itu Kabel Serat Optik Tipe Multi Mode Index Bertingkat (Step Index)?", "id": "Indeks Refraksi Seragam." },
  { "en": "Apa Itu Kabel Serat Optik Tipe Multi Mode Index Bergradasi (Graded Index)?", "id": "Indeks Refraksi Bergradasi." },
  { "en": "Apa Keunggulan Utama Serat Optik Multi Mode Index Bergradasi?", "id": "Dispersi Lebih Rendah." },
  { "en": "Apa Itu Wireless Personal Area Network (WPAN)?", "id": "Jaringan Nirkabel Jarak Pendek." },
  { "en": "Apa Kepanjangan Dari Istilah Bluetooth Low Energy (BLE)?", "id": "Bluetooth Energi Rendah." },
  { "en": "Apa Itu Sensor Kelembaban Relatif (Relative Humidity Sensor)?", "id": "Mengukur Kelembaban Udara." },
  { "en": "Apa Itu Sensor Kelembaban Absolut (Absolute Humidity Sensor)?", "id": "Mengukur Massa Uap Air." },
  { "en": "Apa Itu Piezoelectric Sensor (Sensor Piezoelektrik) Untuk Tekanan?", "id": "Mengubah Tekanan Ke Tegangan." },
  { "en": "Apa Itu Pressure Transducer (Transduser Tekanan)?", "id": "Mengubah Tekanan Ke Sinyal Listrik." },
  { "en": "Apa Itu Load Cell Tipe Shear Beam (Balok Geser)?", "id": "Load Cell Yang Mengukur Geser." },
  { "en": "Apa Itu Load Cell Tipe S Beam (Balok S)?", "id": "Load Cell Berbentuk S." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Half Bridge?", "id": "Dua Strain Gauge Terhubung Jembatan." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Full Bridge?", "id": "Empat Strain Gauge Terhubung Jembatan." },
  { "en": "Apa Keunggulan Utama Strain Gauge Tipe Full Bridge?", "id": "Sensitivitas Maksimum." },
  { "en": "Apa Itu Komponen Induktor Dalam Rangkaian Filter L-C?", "id": "Bersama Kapasitor Membentuk Filter." },
  { "en": "Apa Itu Rangkaian Filter Tipe Ladder (Tangga)?", "id": "Filter Yang Terdiri Dari Seksi Berulang." },
  { "en": "Apa Itu Rangkaian Filter Tipe T (Tee)?", "id": "Filter Dengan Tiga Komponen." },
  { "en": "Apa Itu Rangkaian Filter Tipe Pi (π)?", "id": "Filter Dengan Tiga Komponen." },
  { "en": "Apa Itu Penguat Tipe Class A (Kelas A) Dengan Beban Induktor?", "id": "Penguat Efisiensi Tinggi Kelas A." },
  { "en": "Apa Itu Penguat Tipe Class C (Kelas C) Dengan Tuning LC?", "id": "Penguat RF." },
  { "en": "Apa Itu Rangkaian Digital Tipe Synchronous Counter (Pencacah Sinkron)?", "id": "Flip Flop Dipicu Bersamaan." },
  { "en": "Apa Itu Rangkaian Digital Tipe Asynchronous Counter (Pencacah Asinkron)?", "id": "Output Flip Flop Memicu Yang Lain." },
  { "en": "Apa Keuntungan Utama Pencacah Sinkron?", "id": "Kecepatan Operasi Lebih Tinggi." },
  { "en": "Apa Itu Rangkaian Digital Tipe Ring Counter (Pencacah Cincin) Dengan N Flip Flop?", "id": "Memiliki N Keadaan Output." },
  { "en": "Apa Itu Rangkaian Digital Tipe Mod N Counter (Pencacah Mod N)?", "id": "Pencacah Dengan N Jumlah Keadaan." },
  { "en": "Apa Itu Rangkaian Digital Tipe Up/Down Counter?", "id": "Dapat Menghitung Naik Atau Turun." },
  { "en": "Apa Itu Logika Digital Tipe Positive Logic?", "id": "Logika Tinggi Adalah Satu." },
  { "en": "Apa Itu Logika Digital Tipe Negative Logic?", "id": "Logika Rendah Adalah Satu." },
  { "en": "Apa Itu Kepanjangan Dari Istilah Very High Speed Integrated Circuit (VHSIC)?", "id": "Sirkuit Terintegrasi Kecepatan Sangat Tinggi." },
  { "en": "Apa Itu Kepanjangan Dari Istilah Application Specific Integrated Circuit (ASIC)?", "id": "Sirkuit Terintegrasi Spesifik Aplikasi." },
  { "en": "Apa Keuntungan Utama ASIC Dibandingkan FPGA?", "id": "Kinerja Dan Efisiensi Daya Lebih Baik." },
  { "en": "Apa Kepanjangan Dari Istilah Field Programmable Gate Array (FPGA)?", "id": "Larikan Gerbang Yang Dapat Diprogram Lapangan." },
  { "en": "Apa Keuntungan Utama FPGA Dibandingkan ASIC?", "id": "Fleksibilitas Dan Waktu Pengembangan Lebih Cepat." },
  { "en": "Apa Itu Mikroprosesor Tipe CISC (Complex Instruction Set Computer)?", "id": "Set Instruksi Banyak Dan Kompleks." },
  { "en": "Apa Itu Mikroprosesor Tipe RISC (Reduced Instruction Set Computer)?", "id": "Set Instruksi Sedikit Dan Sederhana." },
  { "en": "Apa Itu Memori Tipe Cache?", "id": "Memori Sangat Cepat Dekat CPU." },
  { "en": "Apa Fungsi Utama Memori Cache?", "id": "Mempercepat Akses Data." },
  { "en": "Apa Itu Memori Tipe Static Random Access Memory (SRAM)?", "id": "RAM Statis." },
  { "en": "Apa Itu Memori Tipe Dynamic Random Access Memory (DRAM)?", "id": "RAM Dinamis." },
  { "en": "Apa Keuntungan Utama SRAM Dibandingkan DRAM?", "id": "Kecepatan Lebih Tinggi." },
  { "en": "Apa Itu Protokol Serial Controller Area Network (CAN)?", "id": "Protokol Komunikasi Kendaraan." },
  { "en": "Apa Fungsi Utama Protokol CAN?", "id": "Komunikasi Antar ECU Mobil." },
  { "en": "Apa Itu Protokol Serial Local Interconnect Network (LIN)?", "id": "Protokol Komunikasi Mobil Berbiaya Rendah." },
  { "en": "Apa Kepanjangan Dari Istilah Power Line Communications (PLC) Broadband?", "id": "Komunikasi Saluran Daya Pita Lebar." },
  { "en": "Apa Kepanjangan Dari Istilah Power Line Communications (PLC) Narrowband?", "id": "Komunikasi Saluran Daya Pita Sempit." },
  { "en": "Apa Itu Transmisi Daya Nirkabel (Wireless Power Transmission)?", "id": "Mentransfer Daya Tanpa Kabel." },
  { "en": "Apa Prinsip Dasar Transmisi Daya Nirkabel Jarak Pendek?", "id": "Induksi Elektromagnetik." },
  { "en": "Apa Prinsip Dasar Transmisi Daya Nirkabel Jarak Jauh?", "id": "Resonansi Atau Gelombang Mikro." },
  { "en": "Apa Itu Konsep Grid Connected Solar System?", "id": "Panel Surya Terhubung Ke Jaringan." },
  { "en": "Apa Itu Konsep Off Grid Solar System?", "id": "Panel Surya Tidak Terhubung Ke Jaringan." },
  { "en": "Apa Itu Baterai Tipe Valve Regulated Lead Acid (VRLA)?", "id": "Baterai Asam Timbal Tersegel." },
  { "en": "Apa Itu Baterai Tipe Absorbed Glass Mat (AGM)?", "id": "Baterai Dengan Pemisah Serat Kaca." },
  { "en": "Apa Itu Baterai Tipe Gel (Gel Battery)?", "id": "Baterai Dengan Elektrolit Gel." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Bahan Bakar Fosil (Fossil Fuel Power Plant)?", "id": "Menggunakan Batu Bara Atau Gas." },
  { "en": "Apa Itu Combined Cycle Power Plant (CCPP)?", "id": "Menggunakan Turbin Gas Dan Uap." },
  { "en": "Apa Keunggulan Utama Combined Cycle Power Plant (CCPP)?", "id": "Efisiensi Termal Tinggi." },
  { "en": "Apa Itu Boiler Pada Pembangkit Listrik Tenaga Uap (PLTU)?", "id": "Tempat Memproduksi Uap." },
  { "en": "Apa Fungsi Utama Kondensor Pada Pembangkit Listrik Tenaga Uap (PLTU)?", "id": "Mengubah Uap Menjadi Air." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Distributed Generation (DG)?", "id": "Pembangkitan Daya Dekat Beban." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Centralized Generation (CG)?", "id": "Pembangkitan Daya Terpusat." },
  { "en": "Apa Itu Virtual Power Plant (VPP)?", "id": "Mengelola Sumber Daya Terdistribusi." },
  { "en": "Apa Fungsi Utama Virtual Power Plant (VPP)?", "id": "Mengoptimalkan Pembangkitan Dan Konsumsi." },
  { "en": "Apa Itu Protokol IEC 61850 Dalam Gardu Induk?", "id": "Standar Komunikasi Otomasi Gardu." },
  { "en": "Apa Fungsi Utama Protokol IEC 61850?", "id": "Komunikasi Digital Cepat Dan Efisien." },
  { "en": "Apa Itu Intelligent Electronic Device (IED) Dalam Gardu Induk?", "id": "Perangkat Elektronik Cerdas." },
  { "en": "Apa Fungsi Utama IED Dalam Gardu Induk?", "id": "Kontrol Dan Proteksi." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Polikarbonat Metallized?", "id": "Menangani Tegangan Tinggi Dan Arus." },
  { "en": "Apa Itu Dioda Bidirectional Trigger Diode (DIAC)?", "id": "Dioda Pemicu Dua Arah." },
  { "en": "Apa Fungsi Utama DIAC Dalam Rangkaian Kontrol Daya?", "id": "Memicu TRIAC." },
  { "en": "Apa Kepanjangan Dari Komponen Triode For Alternating Current (TRIAC)?", "id": "Triode Untuk Arus Bolak Balik." },
  { "en": "Apa Fungsi Utama TRIAC Dalam Rangkaian Kontrol Daya?", "id": "Mengontrol Daya AC." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Collector (CC) Dengan Emitor Diberi Beban Resistor?", "id": "Penyangga Tegangan." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Base (CB) Dengan Basis Di Ground?", "id": "Penguat Arus." },
  { "en": "Apa Itu Penguat Logaritmik (Logarithmic Amplifier)?", "id": "Output Sebanding Logaritma Input." },
  { "en": "Apa Itu Penguat Anti Logaritmik (Anti-Logarithmic Amplifier)?", "id": "Output Sebanding Eksponensial Input." },
  { "en": "Apa Itu Rangkaian Clamper (Penjepit) Dengan Dioda Zener?", "id": "Penjepit Tegangan Presisi." },
  { "en": "Apa Itu Rangkaian Clipper (Pemotong) Dengan Dioda Zener?", "id": "Pembatas Tegangan Presisi." },
  { "en": "Apa Fungsi Utama Dari Rangkaian Voltage Doubler (Pengganda Tegangan)?", "id": "Menggandakan Tegangan Puncak." },
  { "en": "Apa Itu Rangkaian Voltage Tripler (Pengganda Tiga Kali Tegangan)?", "id": "Melipat Tigakan Tegangan Puncak." },
  { "en": "Apa Itu Rangkaian Voltage Multiplier (Pengganda Tegangan)?", "id": "Rangkaian Pengali Tegangan." },
  { "en": "Apa Itu Rangkaian Pencacah Tipe Dekade (Decade Counter)?", "id": "Mencacah Hingga Sepuluh." },
  { "en": "Apa Itu Rangkaian Pencacah Tipe Ripple (Riak)?", "id": "Pencacah Asinkron." },
  { "en": "Apa Kelemahan Utama Pencacah Asinkron?", "id": "Kecepatan Terbatas." },
  { "en": "Apa Itu Rangkaian Digital Tipe Register Geser Melingkar (Ring Shift Register)?", "id": "Output Akhir Kembali Ke Input Awal." },
  { "en": "Apa Itu Rangkaian Register Geser Johnson (Johnson Shift Register)?", "id": "Register Geser Melingkar Terbalik." },
  { "en": "Apa Fungsi Utama Dari Komparator Digital?", "id": "Membandingkan Dua Angka Biner." },
  { "en": "Apa Itu Parity Bit (Bit Paritas) Tipe Genap (Even Parity)?", "id": "Jumlah Bit Satu Genap." },
  { "en": "Apa Itu Parity Bit (Bit Paritas) Tipe Ganjil (Odd Parity)?", "id": "Jumlah Bit Satu Ganjil." },
  { "en": "Apa Fungsi Utama Parity Bit (Bit Paritas)?", "id": "Mendeteksi Error Satu Bit." },
  { "en": "Apa Itu Hamming Code Dalam Digital?", "id": "Kode Koreksi Error." },
  { "en": "Apa Itu Trafo Tipe Step Up Dengan Belitan Sekunder Lebih Banyak?", "id": "Trafo Menaikkan Tegangan." },
  { "en": "Apa Itu Trafo Tipe Step Down Dengan Belitan Primer Lebih Banyak?", "id": "Trafo Menurunkan Tegangan." },
  { "en": "Apa Itu Efisiensi Trafo (Transformer Efficiency)?", "id": "Daya Output Dibagi Daya Input." },
  { "en": "Kapan Efisiensi Trafo Mencapai Maksimum?", "id": "Kerugian Besi Sama Kerugian Tembaga." },
  { "en": "Apa Itu Motor Sinkron Dengan Eksitasi Magnet Permanen?", "id": "PMSM." },
  { "en": "Apa Itu Motor DC PMDC Yang Dikontrol Dengan Elektronika Daya?", "id": "Motor BLDC." },
  { "en": "Apa Itu Motor AC Satu Fasa Kapasitor Start?", "id": "Menggunakan Kapasitor Saat Start." },
  { "en": "Apa Itu Motor AC Satu Fasa Kapasitor Run?", "id": "Menggunakan Kapasitor Saat Berjalan." },
  { "en": "Apa Keuntungan Utama Motor AC Satu Fasa Kapasitor Run?", "id": "Efisiensi Dan Faktor Daya Lebih Baik." },
  { "en": "Apa Itu Torsi Tarik Keluar (Pull Out Torque) Motor Sinkron?", "id": "Torsi Maksimum Sebelum Kehilangan Sinkronisasi." },
  { "en": "Apa Itu Tegangan Terminal (Terminal Voltage) Motor?", "id": "Tegangan Pada Terminal Motor." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Impedansi (Impedance Relay)?", "id": "Relai Jarak." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Reaktansi (Reactance Relay)?", "id": "Relai Jarak." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Mho (Mho Relay)?", "id": "Relai Jarak Dengan Karakteristik Lingkaran." },
  { "en": "Apa Itu Sistem Proteksi Busbar (Busbar Protection) Tipe Arus Tinggi?", "id": "Proteksi Busbar Diferensial." },
  { "en": "Apa Itu Sistem Pembumian Tegangan Tinggi (High Voltage Grounding) Tipe Solid?", "id": "Pentanahan Langsung." },
  { "en": "Apa Itu Sistem Pembumian Tegangan Tinggi (High Voltage Grounding) Tipe Resistance?", "id": "Pentanahan Dengan Resistor." },
  { "en": "Apa Itu Power System Oscillation (Osilasi Sistem Daya) Inter Area?", "id": "Osilasi Antar Area Geografis." },
  { "en": "Apa Itu Power System Oscillation (Osilasi Sistem Daya) Lokal Area?", "id": "Osilasi Dalam Area Lokal." },
  { "en": "Apa Kepanjangan Dari Istilah Wide Area Measurement System (WAMS)?", "id": "Sistem Pengukuran Area Luas." },
  { "en": "Apa Fungsi Utama Dari Automatic Generation Control (AGC)?", "id": "Mengatur Daya Output Generator." },
  { "en": "Apa Itu Load Shedding (Pelepasan Beban) Dalam Sistem Daya?", "id": "Memutuskan Beban Secara Terprogram." },
  { "en": "Apa Tujuan Utama Load Shedding (Pelepasan Beban)?", "id": "Menjaga Kestabilan Sistem." },
  { "en": "Apa Itu Sensor Posisi Absolut (Absolute Position Sensor)?", "id": "Memberikan Posisi Mutlak." },
  { "en": "Apa Itu Sensor Posisi Inkremental (Incremental Position Sensor)?", "id": "Memberikan Perubahan Posisi." },
  { "en": "Apa Itu Sensor Proximity Induktif Tipe Shielded?", "id": "Medan Magnet Terfokus." },
  { "en": "Apa Itu Sensor Proximity Induktif Tipe Non Shielded?", "id": "Medan Magnet Tidak Terfokus." },
  { "en": "Apa Itu Sensor Tekanan Tipe Strain Gauge?", "id": "Menggunakan Strain Gauge Untuk Tekanan." },
  { "en": "Apa Itu Sensor Tekanan Tipe Piezoelektrik?", "id": "Menggunakan Efek Piezo Elektrik." },
  { "en": "Apa Itu Sensor Jarak Laser (Laser Distance Sensor)?", "id": "Mengukur Jarak Dengan Sinar Laser." },
  { "en": "Apa Itu Sensor Jarak Time Of Flight (TOF)?", "id": "Mengukur Jarak Dari Waktu Tempuh Cahaya." },
  { "en": "Apa Itu Resolusi (Resolution) Sensor Jarak?", "id": "Perubahan Jarak Terkecil Yang Terdeteksi." },
  { "en": "Apa Itu Akurasi (Accuracy) Sensor Jarak?", "id": "Kedekatan Pengukuran Dengan Nilai Sebenarnya." },
  { "en": "Apa Itu Rangkaian Sample And Hold (Sampel Dan Tahan)?", "id": "Mengambil Sampel Dan Mempertahankan Nilai." },
  { "en": "Apa Fungsi Utama Sample And Hold (Sampel Dan Tahan)?", "id": "Menstabilkan Input Untuk ADC." },
  { "en": "Apa Itu Rangkaian Konverter Suksesif Aproksimasi (SAR ADC)?", "id": "ADC Tipe Aproksimasi Suksesif." },
  { "en": "Apa Keunggulan Utama SAR ADC?", "id": "Resolusi Tinggi Dan Konsumsi Daya Rendah." },
  { "en": "Apa Itu Rangkaian Konverter Delta Sigma (Δ-Σ ADC)?", "id": "ADC Tipe Modulasi Delta Sigma." },
  { "en": "Apa Keunggulan Utama Δ-Σ ADC?", "id": "Resolusi Sangat Tinggi." },
  { "en": "Apa Itu Rangkaian Konverter Flash (Flash ADC)?", "id": "ADC Tipe Paralel." },
  { "en": "Apa Keunggulan Utama Flash ADC?", "id": "Kecepatan Konversi Sangat Tinggi." },
  { "en": "Apa Itu Memori Tipe Electrically Erasable Programmable Read Only Memory (EEPROM)?", "id": "ROM Yang Dapat Dihapus Secara Elektrik." },
  { "en": "Apa Itu Memori Tipe Flash Memory?", "id": "Memori Non Volatile Yang Cepat." },
  { "en": "Apa Keunggulan Utama Flash Memory?", "id": "Kecepatan Dan Kepadatan Tinggi." },
  { "en": "Apa Itu Protokol Serial Inter Integrated Circuit (I²C) Master?", "id": "Mengontrol Komunikasi Bus." },
  { "en": "Apa Itu Protokol Serial Inter Integrated Circuit (I²C) Slave?", "id": "Menanggapi Permintaan Master." },
  { "en": "Apa Itu Protokol Serial Serial Peripheral Interface (SPI) Master?", "id": "Mengontrol Komunikasi Bus." },
  { "en": "Apa Itu Protokol Serial Serial Peripheral Interface (SPI) Slave?", "id": "Menanggapi Permintaan Master." },
  { "en": "Apa Itu Kabel Jaringan Tipe Twisted Pair (Pasangan Terpilin) Unshielded (UTP)?", "id": "Kabel Tanpa Pelindung." },
  { "en": "Apa Itu Kabel Jaringan Tipe Twisted Pair (Pasangan Terpilin) Shielded (STP)?", "id": "Kabel Dengan Pelindung." },
  { "en": "Apa Keunggulan Utama Kabel STP Dibanding UTP?", "id": "Tahan Terhadap Noise." },
  { "en": "Apa Itu Penguat Tipe Low Noise Amplifier (LNA)?", "id": "Penguat Dengan Kebisingan Rendah." },
  { "en": "Apa Itu Penguat Tipe Power Amplifier (PA)?", "id": "Penguat Daya." },
  { "en": "Apa Fungsi Utama Low Noise Amplifier (LNA)?", "id": "Menguatkan Sinyal Sangat Kecil." },
  { "en": "Apa Itu Filter Tipe Keramik (Ceramic Filter)?", "id": "Filter Frekuensi Tinggi." },
  { "en": "Apa Itu Filter Tipe Surface Acoustic Wave (SAW)?", "id": "Filter Menggunakan Gelombang Akustik." },
  { "en": "Apa Keunggulan Utama SAW Filter?", "id": "Ukuran Kecil Dan Q Tinggi." },
  { "en": "Apa Itu Impedansi Input (Input Impedance) Rangkaian?", "id": "Hambatan Dilihat Dari Sumber." },
  { "en": "Apa Itu Impedansi Output (Output Impedance) Rangkaian?", "id": "Hambatan Dilihat Dari Beban." },
  { "en": "Apa Tujuan Utama Impedance Matching (Pencocokan Impedansi)?", "id": "Transfer Daya Maksimum." },
  { "en": "Apa Itu Faktor Kualitas (Quality Factor/Q) Rangkaian Resonansi?", "id": "Ukuran Ketajaman Resonansi." },
  { "en": "Apa Itu Bandwidth (Lebar Pita) Rangkaian Resonansi?", "id": "Rentang Frekuensi Operasi." },
  { "en": "Apa Itu Konsep Time Domain Reflectometry (TDR)?", "id": "Mendeteksi Kerusakan Kabel." },
  { "en": "Apa Fungsi Utama TDR Dalam Pengujian Kabel?", "id": "Menentukan Lokasi Gangguan Kabel." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP) Tipe Flash Steam?", "id": "Menggunakan Uap Basah." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP) Tipe Dry Steam?", "id": "Menggunakan Uap Kering." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP) Tipe Binary Cycle?", "id": "Menggunakan Fluida Kerja Kedua." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air Skala Kecil (Piko Hydro)?", "id": "Daya Dibawah Lima Kilo Watt (5 kW)." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air Skala Menengah (Mini Hydro)?", "id": "Daya Di Bawah Satu Mega Watt (1 MW)." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air Skala Besar (Large Hydro)?", "id": "Daya Di Atas Tiga Puluh Mega Watt (30 MW)." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Off Grid Dengan Baterai?", "id": "Tidak Terhubung Ke Grid." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Hybrid (Hibrida) Dengan Baterai?", "id": "Menggunakan Dua Sumber Daya Berbeda." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Tipe Compressed Air Energy Storage (CAES) Di Bawah Tanah?", "id": "Penyimpanan Udara Bertekanan Di Bawah Tanah." },
  { "en": "Apa Itu Sistem Penyimpanan Energi Tipe Power To Gas (P2G)?", "id": "Mengubah Listrik Berlebih Menjadi Gas." },
  { "en": "Apa Itu Pembangkit Listrik Virtual (Virtual Power Plant/VPP) Tipe Aggregator?", "id": "Menggabungkan Sumber Daya Kecil." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overcurrent Dengan Fungsi Fuse?", "id": "Relai Berfungsi Sebagai Sekering." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Undercurrent (Arus Kurang)?", "id": "Melindungi Dari Arus Yang Terlalu Rendah." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overvoltage (Tegangan Lebih)?", "id": "Melindungi Dari Tegangan Tinggi." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Undervoltage (Tegangan Kurang)?", "id": "Melindungi Dari Tegangan Rendah." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Elektrolit Padat?", "id": "Umur Panjang Dan Hambatan Rendah." },
  { "en": "Apa Itu Resistansi Seri Ekivalen (ESR) Yang Ideal?", "id": "Nol Ohm." },
  { "en": "Apa Itu Induktansi Seri Ekivalen (ESL) Pada Kapasitor?", "id": "Induktansi Parasitik." },
  { "en": "Apa Kepanjangan Dari Komponen Current Regulating Diode (CRD)?", "id": "Dioda Pengatur Arus." },
  { "en": "Apa Fungsi Utama Dioda Pengatur Arus (CRD)?", "id": "Menjaga Arus Tetap Konstan." },
  { "en": "Apa Kepanjangan Dari Komponen Diode For Alternating Current (DIAC)?", "id": "Dioda Untuk Arus Bolak Balik." },
  { "en": "Apa Itu Tegangan Breakdown DIAC?", "id": "Tegangan Pemicu." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Source (CS) Dengan Drain Diberi Beban Resistor?", "id": "Penguat Tegangan." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Dengan Drain Diberi Beban Induktor?", "id": "Penguat Buffer." },
  { "en": "Apa Itu Penguat Diferensial (Differential Amplifier) Mode Common?", "id": "Input Sama." },
  { "en": "Apa Itu Penguat Diferensial (Differential Amplifier) Mode Differential?", "id": "Input Berbeda." },
  { "en": "Apa Kepanjangan Dari Istilah Common Mode Rejection Ratio (CMRR) Yang Ideal?", "id": "Tak Terhingga." },
  { "en": "Apa Itu Rangkaian Comparator (Komparator) Dengan Histeresis?", "id": "Schmitt Trigger." },
  { "en": "Apa Itu Rangkaian Integrator (Integrator) Dengan Batas Tegangan?", "id": "Integrator Dengan Saturasi." },
  { "en": "Apa Itu Rangkaian Sinyal Clipper (Pemotong) Tipe Paralel?", "id": "Dioda Paralel Dengan Beban." },
  { "en": "Apa Itu Rangkaian Sinyal Clipper (Pemotong) Tipe Seri?", "id": "Dioda Seri Dengan Beban." },
  { "en": "Apa Itu Rangkaian Sinyal Clamper (Penjepit) Dengan Tegangan Bias?", "id": "Penjepit Dengan Pergeseran Level DC." },
  { "en": "Apa Itu Pencacah Tipe Sinkron Dengan Flip Flop JK?", "id": "Pencacah Sinkron JK." },
  { "en": "Apa Itu Pencacah Tipe Sinkron Dengan Flip Flop T?", "id": "Pencacah Sinkron T." },
  { "en": "Apa Itu Rangkaian Flip Flop JK Tipe Master Slave?", "id": "Dua Flip Flop JK Terhubung." },
  { "en": "Apa Keuntungan Utama Flip Flop Master Slave?", "id": "Mencegah Race Around Condition." },
  { "en": "Apa Itu Multiplexer (MUX) Delapan Ke Satu Dengan Tiga Input Pilih?", "id": "Tiga Garis Kontrol." },
  { "en": "Apa Itu Dekoder Biner Ke Desimal?", "id": "Mengubah Biner Ke Sepuluh Output." },
  { "en": "Apa Itu Memori Tipe Random Access Memory (RAM) Volatile?", "id": "Data Hilang Saat Daya Mati." },
  { "en": "Apa Itu Memori Tipe Read Only Memory (ROM) Non Volatile?", "id": "Data Tetap Tersimpan." },
  { "en": "Apa Kepanjangan Dari Istilah Erasable Programmable Read Only Memory (EPROM)?", "id": "ROM Diprogram Dan Dihapus UV." },
  { "en": "Apa Kepanjangan Dari Istilah Electrically Erasable Programmable Read Only Memory (EEPROM)?", "id": "ROM Diprogram Dan Dihapus Elektrik." },
  { "en": "Apa Itu Transistor Logic Level Shifter Tipe Bi-directional?", "id": "Mengubah Level Dua Arah." },
  { "en": "Apa Itu Transistor Logic Level Shifter Tipe Uni-directional?", "id": "Mengubah Level Satu Arah." },
  { "en": "Apa Itu Trafo Dengan Rasio Putaran Kumparan Tinggi?", "id": "Trafo Tegangan Tinggi." },
  { "en": "Apa Itu Trafo Dengan Rasio Putaran Kumparan Rendah?", "id": "Trafo Arus Tinggi." },
  { "en": "Apa Itu Trafo Yang Digunakan Untuk Welding (Pengelasan)?", "id": "Trafo Arus Tinggi Tegangan Rendah." },
  { "en": "Apa Fungsi Utama Dari Radiator Pada Trafo Daya?", "id": "Mempercepat Pendinginan Minyak." },
  { "en": "Apa Itu Pembangkit Listrik Tipe Distributed Generation (DG) Yang Terhubung Ke Grid?", "id": "Grid Tied DG." },
  { "en": "Apa Itu Pembangkit Listrik Tipe Distributed Generation (DG) Yang Beroperasi Sendiri?", "id": "Islanded DG." },
  { "en": "Apa Fungsi Utama Dari Synchronizer Pada Generator?", "id": "Menyesuaikan Frekuensi Dan Fasa." },
  { "en": "Apa Itu Mesin Induksi Dengan Kecepatan Rotor Nol?", "id": "Rotor Terkunci." },
  { "en": "Apa Itu Motor DC Separately Excited Dengan Arus Medan Konstan?", "id": "Motor DC Eksitasi Terpisah." },
  { "en": "Apa Itu Motor DC Series Dengan Beban Berat?", "id": "Torsi Sangat Tinggi." },
  { "en": "Apa Itu Torsi Tahan (Stall Torque) Motor?", "id": "Torsi Saat Rotor Diam." },
  { "en": "Apa Itu Torsi Puncak (Peak Torque) Motor?", "id": "Torsi Maksimum." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overcurrent Dengan Fungsi Instantaneous (Seketika)?", "id": "Proteksi Arus Lebih Seketika." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Underfrequency (Frekuensi Kurang)?", "id": "Melindungi Peralatan Dari Frekuensi Rendah." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overfrequency (Frekuensi Lebih)?", "id": "Melindungi Peralatan Dari Frekuensi Tinggi." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Power Reversal (Pembalikan Daya)?", "id": "Melindungi Dari Aliran Daya Balik." },
  { "en": "Apa Itu Pembumian Tipe Resistor Rendah (LRG) Dengan Hambatan Kecil?", "id": "Pentanahan Melalui Hambatan Rendah." },
  { "en": "Apa Itu Pembumian Tipe Reaktor (Reactor Grounding) Dengan Induktor?", "id": "Pentanahan Melalui Induktor." },
  { "en": "Apa Itu Sistem Power Quality Monitoring Tipe Permanent (Permanen)?", "id": "Pemantauan Kualitas Daya Terus Menerus." },
  { "en": "Apa Itu Sistem Power Quality Monitoring Tipe Portable (Portabel)?", "id": "Pemantauan Kualitas Daya Bergerak." },
  { "en": "Apa Itu Sensor Proximity Induktif Untuk Mendeteksi Logam Ferro?", "id": "Hanya Mendeteksi Logam Magnetik." },
  { "en": "Apa Itu Sensor Proximity Kapasitif Untuk Mendeteksi Cairan?", "id": "Mendeteksi Cairan Berbasis Konstanta Dielektrik." },
  { "en": "Apa Itu Sensor Ultrasonik Tipe Reflective (Reflektif)?", "id": "Menggunakan Pantulan Suara." },
  { "en": "Apa Itu Sensor Level Tipe Kapasitif?", "id": "Mengukur Level Berdasarkan Kapasitansi." },
  { "en": "Apa Itu Sensor Level Tipe Ultrasonik?", "id": "Mengukur Level Berdasarkan Pantulan Suara." },
  { "en": "Apa Itu Sensor Level Tipe Radar?", "id": "Mengukur Level Berdasarkan Gelombang Radar." },
  { "en": "Apa Itu Sensor Tekanan Tipe Strain Gauge Untuk Tekanan Relatif?", "id": "Mengukur Tekanan Relatif." },
  { "en": "Apa Itu Sensor Tekanan Tipe Strain Gauge Untuk Tekanan Absolut?", "id": "Mengukur Tekanan Absolut." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Linier?", "id": "Mengukur Regangan Dalam Satu Arah." },
  { "en": "Apa Itu Strain Gauge (Pengukur Regangan) Tipe Rosette?", "id": "Mengukur Regangan Dalam Beberapa Arah." },
  { "en": "Apa Itu Rangkaian Konverter Digital Ke Analog (DAC) Tipe Resistor Berbobot?", "id": "Menggunakan Resistor Berat." },
  { "en": "Apa Itu Rangkaian Konverter Digital Ke Analog (DAC) Tipe R-2R Ladder?", "id": "Menggunakan Resistor R Dan 2R." },
  { "en": "Apa Keunggulan Utama DAC Tipe R-2R Ladder?", "id": "Membutuhkan Dua Nilai Resistor Saja." },
  { "en": "Apa Itu Rangkaian Penahan (Holding Circuit) Digital?", "id": "Rangkaian Penyimpan Logika." },
  { "en": "Apa Itu Rangkaian Clock Generator (Pembangkit Jam)?", "id": "Rangkaian Yang Menghasilkan Pulsa Jam." },
  { "en": "Apa Fungsi Utama Clock Signal (Sinyal Jam) Dalam Digital?", "id": "Sinkronisasi Operasi." },
  { "en": "Apa Itu Rangkaian Gerbang Logika AND-OR-Invert (AOI)?", "id": "Gerbang Kombinasi AND, OR, Dan NOT." },
  { "en": "Apa Itu Rangkaian Gerbang Logika OR-AND-Invert (OAI)?", "id": "Gerbang Kombinasi OR, AND, Dan NOT." },
  { "en": "Apa Itu ALU Dalam Konteks Mikroprosesor?", "id": "Melakukan Operasi Aritmatika Dan Logika." },
  { "en": "Apa Itu Control Unit (CU) Dalam Mikroprosesor?", "id": "Mengontrol Semua Operasi CPU." },
  { "en": "Apa Itu Register General Purpose (GPR) Dalam Mikroprosesor?", "id": "Penyimpanan Data Sementara." },
  { "en": "Apa Itu Protokol Serial Universal Asynchronous Receiver Transmitter (UART) Untuk Komunikasi?", "id": "Mengirim Data Serial Asinkron." },
  { "en": "Apa Itu Protokol Serial Universal Synchronous Asynchronous Receiver Transmitter (USART)?", "id": "Mengirim Data Serial Sinkron Atau Asinkron." },
  { "en": "Apa Itu Bus Komunikasi Tipe Address Bus?", "id": "Bus Untuk Alamat Memori." },
  { "en": "Apa Itu Bus Komunikasi Tipe Data Bus?", "id": "Bus Untuk Data." },
  { "en": "Apa Itu Bus Komunikasi Tipe Control Bus?", "id": "Bus Untuk Sinyal Kontrol." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Dengan Output Di Source?", "id": "Source Follower." },
  { "en": "Apa Itu Konsep Impedansi Karakteristik Kabel Listrik?", "id": "Hambatan Pada Frekuensi Tinggi." },
  { "en": "Apa Itu Noise Figure (Angka Kebisingan) Yang Ideal?", "id": "Satu Atau Nol Desibel (0 dB)." },
  { "en": "Apa Itu Konsep Intermodulation Distortion (IMD) Dalam Penguat?", "id": "Distorsi Akibat Campuran Frekuensi." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Grid Tied Dengan Penyimpanan Energi?", "id": "Terhubung Grid Dengan Baterai." },
  { "en": "Apa Itu Sistem Tenaga Listrik Tipe Off Grid Dengan Generator Diesel?", "id": "Terisolasi Dengan Generator." },
  { "en": "Apa Itu Inverter Tipe String (String Inverter) Pada Panel Surya?", "id": "Inverter Untuk Rangkaian Seri Panel." },
  { "en": "Apa Itu Inverter Tipe Micro (Micro Inverter) Pada Panel Surya?", "id": "Inverter Untuk Setiap Panel." },
  { "en": "Apa Keunggulan Utama Micro Inverter?", "id": "Peningkatan Daya Individual Panel." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air Tipe Run Of River?", "id": "Menggunakan Aliran Sungai." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air Tipe Waduk (Reservoir)?", "id": "Menggunakan Air Yang Disimpan Di Waduk." },
  { "en": "Apa Fungsi Utama Dam (Bendungan) Pada Pembangkit Listrik Tenaga Air?", "id": "Menyimpan Air Dan Meningkatkan Ketinggian." },
  { "en": "Apa Itu Head (Ketinggian Air) Pada Pembangkit Listrik Tenaga Air?", "id": "Perbedaan Level Air." },
  { "en": "Apa Itu Turbin Kaplan Pada Pembangkit Listrik Tenaga Air?", "id": "Turbin Untuk Head Rendah." },
  { "en": "Apa Itu Turbin Francis Pada Pembangkit Listrik Tenaga Air?", "id": "Turbin Untuk Head Menengah." },
  { "en": "Apa Itu Turbin Pelton Pada Pembangkit Listrik Tenaga Air?", "id": "Turbin Untuk Head Tinggi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Biogas (PLTBg)?", "id": "Menggunakan Gas Metana Hasil Fermentasi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Panas Bumi (PLTP) Dengan Siklus Biner?", "id": "Menggunakan Fluida Kerja Kedua." },
  { "en": "Apa Itu Efek Tekanan Pada Tegangan Baterai?", "id": "Tegangan Baterai Turun." },
  { "en": "Apa Itu Self Discharge (Pelepasan Sendiri) Baterai?", "id": "Baterai Kehilangan Muatan Sendiri." },
  { "en": "Apa Itu Kapasitas Rating Baterai Tipe Ampere Hour (Ah)?", "id": "Jumlah Arus Yang Dapat Diberikan." },
  { "en": "Apa Itu Kapasitas Rating Baterai Tipe Watt Hour (Wh)?", "id": "Jumlah Energi Yang Dapat Diberikan." },
  { "en": "Apa Itu Sistem Kendali Tipe Bang Bang (On-Off)?", "id": "Kontrol On Atau Off Saja." },
  { "en": "Apa Itu Sistem Kendali Tipe Proporsional (P)?", "id": "Output Sebanding Kesalahan." },
  { "en": "Apa Itu Sistem Kendali Tipe Integral (I)?", "id": "Output Sebanding Jumlah Kesalahan." },
  { "en": "Apa Itu Sistem Kendali Tipe Derivatif (D)?", "id": "Output Sebanding Perubahan Kesalahan." },
  { "en": "Apa Fungsi Utama Dari Kontroler PI (Proporsional Integral)?", "id": "Mengurangi Kesalahan Steady State." },
  { "en": "Apa Fungsi Utama Dari Kontroler PD (Proporsional Derivatif)?", "id": "Meningkatkan Respon Transien." },
  { "en": "Apa Fungsi Utama Dari Kapasitor Elektrolit Tantalum?", "id": "Menyaring Frekuensi Menengah Rendah." },
  { "en": "Apa Itu Dioda Bidirectional Trigger Diode (DIAC)?", "id": "Komponen Pemicu Dua Arah." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Source (CS) Dengan Beban Induktor?", "id": "Penguat Dengan Respon Frekuensi Tinggi." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Gate (CG) Dengan Input Di Source?", "id": "Penguat Arus Terbaik." },
  { "en": "Apa Itu Rangkaian Penguat Tipe Common Drain (CD) Dengan Output Di Source?", "id": "Penyangga Tegangan Terbaik." },
  { "en": "Apa Itu Penguat Tipe Audio Power Amplifier (APA)?", "id": "Menguatkan Daya Sinyal Audio." },
  { "en": "Apa Itu Penguat Tipe Radio Frequency Amplifier (RFA)?", "id": "Menguatkan Sinyal Frekuensi Radio." },
  { "en": "Apa Itu Penguat Tipe Intermediate Frequency Amplifier (IFA)?", "id": "Menguatkan Sinyal Frekuensi Menengah." },
  { "en": "Apa Itu Penguat Tipe Low Noise Amplifier (LNA)?", "id": "Penguat Input Dengan Kebisingan Sangat Rendah." },
  { "en": "Apa Itu Rangkaian Pengganda Tegangan (Voltage Multiplier) Dengan Tiga Tingkat?", "id": "Voltage Tripler." },
  { "en": "Apa Itu Rangkaian Pengganda Tegangan (Voltage Multiplier) Dengan Empat Tingkat?", "id": "Voltage Quadrupler." },
  { "en": "Apa Itu Rangkaian Pencacah Modulo N Dengan N Flip Flop?", "id": "Pencacah Mod N." },
  { "en": "Apa Itu Rangkaian Pencacah Tipe Johnson Dengan Jumlah Keadaan 2N?", "id": "Pencacah Johnson." },
  { "en": "Apa Itu Rangkaian Pencacah Tipe Ring (Cincin) Dengan Jumlah Keadaan N?", "id": "Pencacah Cincin." },
  { "en": "Apa Itu Rangkaian Flip Flop JK Tipe Edge Triggered (Pemicu Tepi)?", "id": "Pemicuan Berdasarkan Tepi Sinyal Jam." },
  { "en": "Apa Itu Rangkaian Gerbang Logika AND-OR-Invert (AOI)?", "id": "Output Nol Jika Salah Satu AND Satu." },
  { "en": "Apa Itu Rangkaian Gerbang Logika OR-AND-Invert (OAI)?", "id": "Output Nol Jika Salah Satu OR Satu." },
  { "en": "Apa Itu Rangkaian Kontrol Daya Tipe Phase Control (Kontrol Fasa)?", "id": "Mengontrol Sudut Pemicuan Thyristor." },
  { "en": "Apa Itu Rangkaian Kontrol Daya Tipe Burst Firing (Penembakan Burst)?", "id": "Mengontrol Jumlah Siklus AC." },
  { "en": "Apa Itu Trafo Dengan Tegangan Sekunder Tinggi Dan Arus Rendah?", "id": "Trafo Step Up." },
  { "en": "Apa Itu Trafo Dengan Tegangan Sekunder Rendah Dan Arus Tinggi?", "id": "Trafo Step Down." },
  { "en": "Apa Itu Trafo Tipe Distribution (Distribusi)?", "id": "Menurunkan Tegangan Untuk Konsumen." },
  { "en": "Apa Itu Trafo Tipe Power (Daya)?", "id": "Trafo Untuk Jaringan Transmisi." },
  { "en": "Apa Fungsi Utama Dari Relai Buchholz Pada Trafo Daya?", "id": "Mendeteksi Gangguan Internal Gas." },
  { "en": "Apa Itu Tap Changer Off Load (Tidak Berbeban) Pada Trafo Daya?", "id": "Mengubah Tap Saat Trafo Mati." },
  { "en": "Apa Itu Tap Changer On Load (Berbeban) Pada Trafo Daya?", "id": "Mengubah Tap Saat Trafo Beroperasi." },
  { "en": "Apa Itu Motor DC PMDC Yang Menggunakan Encoder?", "id": "Motor DC Servo." },
  { "en": "Apa Itu Motor Sinkron Dengan Eksitasi Rotor Magnet Permanen?", "id": "Motor Sinkron Magnet Permanen." },
  { "en": "Apa Itu Kecepatan Sinkron (Synchronous Speed) Mesin AC?", "id": "Ns = 120f / P." },
  { "en": "Apa Itu Slip Pada Mesin Induksi Dengan Kecepatan Rotor 95% Ns?", "id": "Lima Persen (5%)." },
  { "en": "Apa Itu Tahanan Starter (Starting Resistance) Pada Motor DC?", "id": "Mengurangi Arus Starting." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Differential (Diferensial) Dengan Current Transformer (CT)?", "id": "Melindungi Zona Antara CT." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Overcurrent Dengan Dua Elemen?", "id": "Relai Arus Lebih Dua Tahap." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Earth Fault (Gangguan Tanah)?", "id": "Melindungi Dari Arus Gangguan Tanah." },
  { "en": "Apa Itu Pemutus Sirkuit Bertekanan Udara (Air Blast Circuit Breaker/ABCB)?", "id": "Menggunakan Udara Bertekanan." },
  { "en": "Apa Itu Pemutus Sirkuit Bertekanan Minyak Minimum (Minimum Oil Circuit Breaker/MOCB)?", "id": "Menggunakan Minyak Sedikit." },
  { "en": "Apa Itu Gardu Induk Tipe Outdoor (Luar Ruangan)?", "id": "Peralatan Terpasang Di Luar Ruangan." },
  { "en": "Apa Itu Gardu Induk Tipe Indoor (Dalam Ruangan)?", "id": "Peralatan Terpasang Di Dalam Ruangan." },
  { "en": "Apa Itu Alat Ukur Vector Network Analyzer (VNA)?", "id": "Menganalisis Parameter Jaringan RF." },
  { "en": "Apa Fungsi Utama Vector Network Analyzer (VNA)?", "id": "Mengukur Sinyal Refleksi Dan Transmisi." },
  { "en": "Apa Itu Sensor Proximity Induktif Tipe Analog?", "id": "Output Berbanding Jarak." },
  { "en": "Apa Itu Sensor Proximity Induktif Tipe Digital?", "id": "Output On Atau Off." },
  { "en": "Apa Itu Sensor Proximity Kapasitif Untuk Level Cairan Non Konduktif?", "id": "Mendeteksi Cairan Non Konduktif." },
  { "en": "Apa Itu Sensor Proximity Kapasitif Untuk Level Cairan Konduktif?", "id": "Mendeteksi Cairan Konduktif." },
  { "en": "Apa Itu Sensor Gas Tipe Elektrokimia?", "id": "Menggunakan Reaksi Kimia." },
  { "en": "Apa Itu Sensor Gas Tipe Katalitik?", "id": "Menggunakan Pembakaran." },
  { "en": "Apa Itu Sensor Gas Tipe Infra Merah?", "id": "Menggunakan Penyerapan Infra Merah." },
  { "en": "Apa Fungsi Utama Dari Aktuator Tipe Stepper Motor?", "id": "Gerakan Sudut Yang Akurat." },
  { "en": "Apa Fungsi Utama Dari Aktuator Tipe Servo Motor?", "id": "Kontrol Posisi Loop Tertutup." },
  { "en": "Apa Itu Linear Aktuator (Aktuator Linier)?", "id": "Menghasilkan Gerakan Linier." },
  { "en": "Apa Itu Rotary Aktuator (Aktuator Putar)?", "id": "Menghasilkan Gerakan Rotasi." },
  { "en": "Apa Itu Rangkaian ADC Tipe Dual Slope (Lereng Ganda)?", "id": "ADC Dengan Akurasi Tinggi." },
  { "en": "Apa Keunggulan Utama Dual Slope ADC?", "id": "Tahan Terhadap Noise." },
  { "en": "Apa Itu Rangkaian DAC Tipe Inverted R-2R Ladder?", "id": "Menggunakan Ground Virtual Op Amp." },
  { "en": "Apa Itu Rangkaian DAC Tipe Multiplying (Pengali)?", "id": "Merepresentasikan Nilai Referensi Berubah." },
  { "en": "Apa Itu Rangkaian Digital Tipe Register Geser Serial In Serial Out (SISO)?", "id": "Input Dan Output Serial." },
  { "en": "Apa Itu Rangkaian Register Geser Parallel In Parallel Out (PIPO)?", "id": "Input Dan Output Paralel." },
  { "en": "Apa Itu Rangkaian Flip Flop RS Latch (R-S Latch)?", "id": "Latch Dasar Set Dan Reset." },
  { "en": "Apa Itu Rangkaian Flip Flop D Latch (D Latch)?", "id": "Latch Dengan Satu Input Data." },
  { "en": "Apa Itu Rangkaian Digital Tipe Lookahead Carry Adder?", "id": "Penjumlah Dengan Carry Cepat." },
  { "en": "Apa Itu Rangkaian Digital Tipe Full Adder (Penjumlah Penuh)?", "id": "Menjumlahkan Tiga Bit." },
  { "en": "Apa Itu Rangkaian Digital Tipe Half Adder (Penjumlah Setengah)?", "id": "Menjumlahkan Dua Bit." },
  { "en": "Apa Itu Rangkaian Digital Tipe BCD Adder (Penjumlah BCD)?", "id": "Menjumlahkan Angka BCD." },
  { "en": "Apa Itu Mikroprosesor Tipe Embedded System?", "id": "Sistem Komputer Terintegrasi." },
  { "en": "Apa Itu Mikroprosesor Tipe Digital Signal Processor (DSP)?", "id": "CPU Khusus Pemrosesan Sinyal." },
  { "en": "Apa Keunggulan Utama DSP Dibandingkan CPU Biasa?", "id": "Kecepatan Operasi Matematika Cepat." },
  { "en": "Apa Itu Memori Tipe Static RAM (SRAM) Volatile?", "id": "RAM Statis." },
  { "en": "Apa Itu Memori Tipe Dynamic RAM (DRAM) Volatile?", "id": "RAM Dinamis." },
  { "en": "Apa Itu Memori Tipe Read Only Memory (ROM) Masked?", "id": "ROM Diprogram Selama Pabrikasi." },
  { "en": "Apa Itu Protokol Serial Universal Serial Bus (USB) Tipe Host?", "id": "Mengontrol Komunikasi Perangkat." },
  { "en": "Apa Itu Protokol Serial Universal Serial Bus (USB) Tipe Device?", "id": "Menanggapi Permintaan Host." },
  { "en": "Apa Itu Protokol Serial FireWire (IEEE 1394)?", "id": "Protokol Bus Serial Kecepatan Tinggi." },
  { "en": "Apa Itu Protokol Serial Peripheral Component Interconnect Express (PCIe)?", "id": "Bus Serial Kecepatan Tinggi Komputer." },
  { "en": "Apa Itu Kabel Jaringan Tipe Coaxial (Koaksial) Tipe Thinnet?", "id": "Kabel Koaksial Tipis." },
  { "en": "Apa Itu Kabel Jaringan Tipe Coaxial (Koaksial) Tipe Thicknet?", "id": "Kabel Koaksial Tebal." },
  { "en": "Apa Itu Penguat Tipe Class E (Kelas E)?", "id": "Penguat Switching Frekuensi Tinggi." },
  { "en": "Apa Itu Penguat Tipe Class F (Kelas F)?", "id": "Penguat Switching Dengan Efisiensi Sangat Tinggi." },
  { "en": "Apa Itu Penguat Tipe Doherty?", "id": "Penguat Efisiensi Tinggi Dengan Dua Sinyal Input." },
  { "en": "Apa Itu Impedansi Input (Input Impedance) Rangkaian Resistor?", "id": "Hambatan Total Dilihat Dari Input." },
  { "en": "Apa Itu Impedansi Output (Output Impedance) Rangkaian Resistor?", "id": "Hambatan Total Dilihat Dari Output." },
  { "en": "Apa Itu Teorema Reciprocity (Timbal Balik) Dalam Rangkaian?", "id": "Rangkaian Dapat Dipertukarkan." },
  { "en": "Apa Itu Teorema Maksimum Power Transfer (Transfer Daya Maksimum)?", "id": "Beban Sama Dengan Impedansi Sumber." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air (PLTA) Tipe Reservoir (Waduk)?", "id": "Menggunakan Air Yang Disimpan." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Air (PLTA) Tipe Pumped Storage?", "id": "Memompa Air Kembali." },
  { "en": "Apa Fungsi Utama Pumped Storage Pada Pembangkit Listrik Tenaga Air?", "id": "Menyimpan Energi Listrik." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Geothermal (PLTP) Tipe Enhanced Geothermal System (EGS)?", "id": "Menggunakan Batuan Panas Kering." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Biogas (PLTBg) Dengan Digester?", "id": "Menggunakan Tangki Fermentasi." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Biomassa (PLTBm) Dengan Gasifikasi?", "id": "Mengubah Biomassa Menjadi Gas." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Nuklir (PLTN) Tipe Reaktor Air Bertekanan (PWR)?", "id": "Reaktor Air Bertekanan." },
  { "en": "Apa Itu Pembangkit Listrik Tenaga Nuklir (PLTN) Tipe Reaktor Air Mendidih (BWR)?", "id": "Reaktor Air Mendidih." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Bus Differential (Diferensial Bus)?", "id": "Melindungi Busbar." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Transformer Differential (Diferensial Trafo)?", "id": "Melindungi Trafo Daya." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Generator Differential (Diferensial Generator)?", "id": "Melindungi Generator." },
  { "en": "Apa Itu Sistem Proteksi Relay Tipe Motor Differential (Diferensial Motor)?", "id": "Melindungi Motor Besar." },
  { "en": "Apa Itu Pembumian Tipe Impedansi Rendah (Low Impedance Grounding/LIG)?", "id": "Pentanahan Melalui Impedansi Rendah." },
  { "en": "Apa Itu Pembumian Tipe Impedansi Tinggi (High Impedance Grounding/HIG)?", "id": "Pentanahan Melalui Impedansi Tinggi." },
  { "en": "Apa Itu Sistem Power Quality Monitoring Tipe Transient Recorder?", "id": "Merekam Gangguan Transien." },
  { "en": "Apa Itu Sistem Power Quality Monitoring Tipe Harmonic Analyzer?", "id": "Menganalisis Harmonisa." },
  { "en": "Apa Itu Power System Simulation (Simulasi Sistem Daya) Tipe Digital?", "id": "Simulasi Berbasis Komputer." },
  { "en": "Apa Itu Power System Simulation (Simulasi Sistem Daya) Tipe Analog?", "id": "Simulasi Berbasis Rangkaian Listrik." },
  { "en": "Apa Itu Pemodelan Sistem Daya (Power System Modeling) Tipe Steady State?", "id": "Pemodelan Kondisi Stabil." },
  { "en": "Apa Itu Pemodelan Sistem Daya (Power System Modeling) Tipe Transient State?", "id": "Pemodelan Kondisi Transien." },
  { "en": "Apa Itu Protokol SCADA Tipe Modbus TCP/IP?", "id": "Modbus Melalui Ethernet." },
  { "en": "Apa Itu Protokol SCADA Tipe DNP3 Over IP?", "id": "DNP3 Melalui Ethernet." }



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
