# Absensikuliah
Sistem absensi dosen dan mahasiswa Dengan QR kode
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Absensi Kuliah - Kehadiran Siswa & Dosen</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; background-color: #f4f4f4; transition: background 0.3s; }
        body.dark { background-color: #333; color: #fff; }
        h1 { text-align: center; color: #333; }
        body.dark h1 { color: #fff; }
        .container { max-width: 1000px; margin: 0 auto; background: white; padding: 20px; border-radius: 10px; box-shadow: 0 0 10px rgba(0,0,0,0.1); transition: background 0.3s; }
        body.dark .container { background: #444; }
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { border: 1px solid #ddd; padding: 8px; text-align: left; }
        body.dark th, body.dark td { border-color: #666; }
        th { background-color: #4CAF50; color: white; }
        button { padding: 5px 10px; margin: 2px; cursor: pointer; border: none; border-radius: 5px; }
        .hadir { background-color: #d4edda; }
        .tidak { background-color: #f8d7da; }
        .telat { background-color: #fff3cd; }
        input, select { padding: 5px; margin: 5px; width: 200px; }
        #addMK { background-color: #007bff; color: white; }
        #addDosen, #addSiswaMK { background-color: #28a745; color: white; }
        #scanBtn { background-color: #28a745; color: white; }
        #exportCSV, #exportPDF { background-color: #17a2b8; color: white; }
        #toggleDark { background-color: #6c757d; color: white; float: right; }
        .stats { margin: 20px 0; padding: 10px; background: #e9ecef; border-radius: 5px; }
        body.dark .stats { background: #555; }
        #qrCanvas { margin: 10px; }
        #video { width: 300px; height: 200px; border: 1px solid #ddd; }
        .hidden { display: none; }
        #searchInput { width: 300px; }
        .section { margin-bottom: 30px; }
        .dosen-table { background-color: #e7f3ff; }
        .siswa-table { background-color: #f0f8ff; }
    </style>
    <!-- Library Gratis via CDN -->
    <script src="https://cdn.jsdelivr.net/npm/qrcode@1.5.3/build/qrcode.min.js"></script>
    <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
</head>
<body>
    <div class="container">
        <h1>Sistem Absensi Kuliah</h1>
        <button id="toggleDark" onclick="toggleDarkMode()">Mode Gelap</button>
        <p>Kelola kehadiran siswa dan dosen per mata kuliah dengan QR code.</p>
        
        <!-- Manajemen Mata Kuliah -->
        <div class="section">
            <h2>Mata Kuliah</h2>
            <input type="text" id="namaMK" placeholder="Nama Mata Kuliah (e.g., Matematika)">
            <button id="addMK" onclick="tambahMataKuliah()">Tambah Mata Kuliah</button>
            <select id="pilihMK" onchange="pilihMataKuliah()">
                <option value="">Pilih Mata Kuliah</option>
                <!-- Diisi otomatis -->
            </select>
        </div>
        
        <!-- Tambah Dosen -->
        <div class="section hidden" id="sectionDosen">
            <h2>Tambah Dosen untuk Mata Kuliah Ini</h2>
            <input type="text" id="namaDosen" placeholder="Nama Dosen">
            <button id="addDosen" onclick="tambahDosen()">Tambah Dosen</button>
        </div>
        
        <!-- Tambah Siswa ke MK -->
        <div class="section hidden" id="sectionSiswa">
            <h2>Tambah Siswa untuk Mata Kuliah Ini</h2>
            <input type="text" id="namaSiswaMK" placeholder="Nama Siswa">
            <button id="addSiswaMK" onclick="tambahSiswaMK()">Tambah Siswa</button>
        </div>
        
        <!-- Filter & Search -->
        <div class="section hidden" id="sectionFilter">
            <h3>Filter & Cari (untuk Mata Kuliah Terpilih)</h3>
            <input type="text" id="searchInput" placeholder="Cari nama..." onkeyup="filterSemua()">
            <select id="filterStatus" onchange="filterSemua()">
                <option value="">Semua Status</option>
                <option value="Hadir">Hadir</option>
                <option value="Tidak">Tidak</option>
                <option value="Telat">Telat</option>
            </select>
        </div>
        
        <!-- Scan QR -->
        <div class="section">
            <h2>Scan QR untuk Check-in (Siswa/Dosen)</h2>
            <button id="scanBtn" onclick="startScan()">Mulai Scan Webcam</button>
            <button onclick="stopScan()">Stop Scan</button>
            <div id="qrReader" class="hidden">
                <video id="video"></video>
                <canvas id="canvas" style="display:none;"></canvas>
            </div>
        </div>
        
        <!-- Tabel Dosen -->
        <div class="section hidden" id="tabelDosenSection">
            <h2>Kehadiran Dosen (Tanggal: <span id="currentDateDosen"></span>)</h2>
            <table id="tabelDosen" class="dosen-table">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Nama Dosen</th>
                        <th>Status</th>
                        <th>Tanggal</th>
                        <th>QR Code</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody id="daftarDosen">
                    <!-- Data akan dimuat di sini -->
                </tbody>
            </table>
        </div>
        
        <!-- Tabel Siswa -->
        <div class="section hidden" id="tabelSiswaSection">
            <h2>Kehadiran Siswa (Tanggal: <span id="currentDateSiswa"></span>)</h2>
            <table id="tabelKehadiran" class="siswa-table">
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Nama Siswa</th>
                        <th>Status</th>
                        <th>Tanggal</th>
                        <th>QR Code</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody id="daftarSiswa">
                    <!-- Data akan dimuat di sini -->
                </tbody>
            </table>
        </div>
        
        <!-- Statistik -->
        <div class="stats hidden" id="statsSection">
            <h3>Statistik per Mata Kuliah</h3>
            <div style="display: flex; justify-content: space-around;">
                <div>
                    <h4>Siswa</h4>
                    <canvas id="statsChartSiswa" width="200" height="200"></canvas>
                </div>
                <div>
                    <h4>Dosen</h4>
                    <canvas id="statsChartDosen" width="200" height="200"></canvas>
                </div>
            </div>
            <p id="statsText"></p>
        </div>
        
        <!-- Aksi -->
        <div class="section hidden" id="aksiSection">
            <button onclick="simpanData()">Simpan Data</button>
            <button onclick="loadData()">Muat Data</button>
            <button id="exportCSV" onclick="exportToCSV()">Export CSV (Siswa + Dosen)</button>
            <button id="exportPDF" onclick="exportToPDF()">Export PDF</button>
        </div>
    </div>

    <script>
        // Data utama: Mata Kuliah sebagai array, masing-masing punya siswa dan dosen
        let mataKuliah = JSON.parse(localStorage.getItem('mataKuliahData')) || [
            {
                id: 1, nama: 'Matematika', 
                dosen: [{ id: 1, nama: 'Dr. Andi', status: 'Hadir', tanggal: new Date().toISOString().split('T')[0] }],
                siswa: [
                    { id: 1, nama: 'Budi', status: 'Hadir', tanggal: new Date().toISOString().split('T')[0] },
                    { id: 2, nama: 'Citra', status: 'Tidak', tanggal: new Date().toISOString().split('T')[0] }
                ]
            },
            {
                id: 2, nama: 'Fisika', 
                dosen: [{ id: 2, nama: 'Prof. Dewi', status: 'Telat', tanggal: new Date().toISOString().split('T')[0] }],
                siswa: [
                    { id: 3, nama: 'Eko', status: 'Hadir', tanggal: new Date().toISOString().split('T')[0] }
                ]
            }
        ];
        let selectedMK = null; // ID mata kuliah terpilih
        let html5QrCode;
        let chartSiswa, chartDosen;

        // Inisialisasi tanggal
        const today = new Date().toLocaleDateString('id-ID');
        document.getElementById('currentDateDosen').textContent = today;
        document.getElementById('currentDateSiswa').textContent = today;

        // Update dropdown mata kuliah
        function updateDropdownMK() {
            const select = document.getElementById('pilihMK');
            select.innerHTML = '<option value="">Pilih Mata Kuliah</option>';
            mataKuliah.forEach(mk => {
                const option = document.createElement('option');
                option.value = mk.id;
                option.textContent = mk.nama;
                select.appendChild(option);
            });
        }

        // Pilih mata kuliah
        function pilihMataKuliah() {
            const mkId = parseInt(document.getElementById('pilihMK').value);
            selectedMK = mataKuliah.find(mk => mk.id === mkId);
            if (selectedMK) {
                document.getElementById('sectionDosen').classList.remove('hidden');
                document.getElementById('sectionSiswa').classList.remove('hidden');
                document.getElementById('sectionFilter').classList.remove('hidden');
                document.getElementById('tabelDosenSection').classList.remove('hidden');
                document.getElementById('tabelSiswaSection').classList.remove('hidden');
                document.getElementById('statsSection').classList.remove('hidden');
                document.getElementById('aksiSection').classList.remove('hidden');
                tampilkanTabelDosen();
                tampilkanTabelSiswa();
            } else {
                hideSections();
            }
        }

        // Sembunyikan section jika tidak ada MK terpilih
        function hideSections() {
            document.getElementById('sectionDosen').classList.add('hidden');
            document.getElementById('sectionSiswa').classList.add('hidden');
            document.getElementById('sectionFilter').classList.add('hidden');
            document.getElementById('tabelDosenSection').classList.add('hidden');
            document.getElementById('tabelSiswaSection').classList.add('hidden');
            document.getElementById('statsSection').classList.add('hidden');
            document.getElementById('aksiSection').classList.add('hidden');
        }

        // Tambah mata kuliah
        function tambahMataKuliah() {
            const nama = document.getElementById('namaMK').value.trim();
            if (nama) {
                const newId = Math.max(...mataKuliah.map(mk => mk.id), 0) + 1;
                mataKuliah.push({ id: newId, nama: nama, dosen: [], siswa: [] });
                document.getElementById('namaMK').value = '';
                updateDropdownMK();
                alert('Mata kuliah ditambahkan!');
            }
        }

        // Tambah dosen ke MK terpilih
        function tambahDosen() {
            if (!selectedMK) return alert('Pilih mata kuliah dulu!');
            const nama = document.getElementById('namaDosen').value.trim();
            if (nama) {
                const newId = Math.max(...selectedMK.dosen.map(d => d.id), 0) + 1;
                selectedMK.dosen.push({ id: newId, nama: nama, status: 'Hadir', tanggal: new Date().toISOString().split('T')[0] });
                document.getElementById('namaDosen').value = '';
                tampilkanTabelDosen();
                alert('Dosen ditambahkan!');
            }
        }

        // Tambah siswa ke MK terpilih
        function tambahSiswaMK() {
            if (!selectedMK) return alert('Pilih mata kuliah dulu!');
            const nama = document.getElementById('namaSiswaMK').value.trim();
            if (nama) {
                const newId = Math.max(...selectedMK.siswa.map(s => s.id), 0) + 1;
                selectedMK.siswa.push({ id: newId, nama: nama, status: 'Hadir', tanggal: new Date().toISOString().split('T')[0] });
                document.getElementById('namaSiswaMK').value = '';
                tampilkanTabelSiswa();
                alert('Siswa ditambahkan!');
            }
        }

        // Tampilkan tabel dosen
        function tampilkanTabelDosen(filteredDosen = selectedMK ? selectedMK.dosen : []) {
            const tbody = document.getElementById('daftarDosen');
            tbody.innerHTML = '';
            filteredDosen.forEach((d) => {
                const row = tbody.insertRow();
                row.className = d.status.toLowerCase();
                row.insertCell(0).textContent = d.id;
                row.insertCell(1).textContent = d.nama;
                row.insertCell(2).textContent = d.status;
                row.insertCell(3).textContent = d.tanggal;
                
                const qrCell = row.insertCell(4);
                const canvas = document.createElement('canvas');
                canvas.id = `qr-d-${d.id}`;
                qrCell.appendChild(canvas);
                QRCode.toCanvas(canvas, `Dosen: ${d.nama} - MK: ${selectedMK.nama} (ID: ${d.id})`, { width: 50 });
                
                const cellAksi = row.insertCell(5);
                cellAksi.innerHTML = `
                    <button onclick="ubahStatusDosen(${d.id}, 'Hadir')">Hadir</button>
                    <button onclick="ubahStatusDosen(${d.id}, 'Tidak')">Tidak</button>
                    <button onclick="ubahStatusDosen(${d.id}, 'Telat')">Telat</button>
                `;
            });
        }

        // Tampilkan tabel siswa
        function tampilkanTabelSiswa(filteredSiswa = selectedMK ? selectedMK.siswa : []) {
            const tbody = document.getElementById('daftarSiswa');
            tbody.innerHTML = '';
            filteredSiswa.forEach((s) => {
                const row = tbody.insertRow();
                row.className = s.status.toLowerCase();
                row.insertCell(0).textContent = s.id;
                row.insertCell(1).textContent = s.nama;
                row.insertCell(2).textContent = s.status;
                row.insertCell(3).textContent = s.tanggal;
                
                const qrCell = row.insertCell(4);
                const canvas = document.createElement('canvas');
                canvas.id = `qr-s-${s.id}`;
                qrCell.appendChild(canvas);
                QRCode.toCanvas(canvas, `Siswa: ${s.nama} - MK: ${selectedMK.nama} (ID: ${s.id})`, { width: 50 });
                
                const cellAksi = row.insertCell(5);
                cellAksi.innerHTML = `
                    <button onclick="ubahStatusSiswa(${s.id}, 'Hadir')">Hadir</button>
                    <button onclick="ubahStatusSiswa(${s.id}, 'Tidak')">Tidak</button>
                    <button onclick="ubahStatusSiswa(${s.id}, 'Telat')">Telat</button>
                `;
            });
        }

        // Ubah status dosen
        function ubahStatusDosen(id, statusBaru) {
            if (!selectedMK) return;
            const dosenIndex = selectedMK.dosen.findIndex(d => d
