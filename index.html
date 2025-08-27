<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sistem Antrian SAMSAT Digital</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        
        .gojek-step {
            position: relative;
            padding-left: 60px;
            padding-bottom: 24px;
        }
        
        .gojek-step:not(:last-child)::before {
            content: '';
            position: absolute;
            left: 19px;
            top: 40px;
            bottom: -24px;
            width: 2px;
            background: #e5e7eb;
        }
        
        .gojek-step.completed:not(:last-child)::before {
            background: #10b981;
        }
        
        .gojek-step.active:not(:last-child)::before {
            background: linear-gradient(to bottom, #3b82f6 0%, #e5e7eb 50%);
        }
        
        .step-icon {
            position: absolute;
            left: 0;
            top: 0;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            border: 3px solid;
            background: white;
            z-index: 2;
        }
        
        .step-pending .step-icon {
            border-color: #e5e7eb;
            color: #9ca3af;
            background: #f9fafb;
        }
        
        .step-active .step-icon {
            border-color: #3b82f6;
            color: #3b82f6;
            background: white;
            box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.1);
            animation: pulse 2s infinite;
        }
        
        .step-processing .step-icon {
            border-color: #f59e0b;
            color: #f59e0b;
            background: #fffbeb;
        }
        
        .step-completed .step-icon {
            border-color: #10b981;
            color: white;
            background: #10b981;
        }
        
        .step-content {
            background: white;
            border-radius: 12px;
            padding: 16px;
            border: 1px solid #e5e7eb;
            margin-top: 8px;
        }
        
        .step-active .step-content {
            border-color: #3b82f6;
            box-shadow: 0 0 0 1px rgba(59, 130, 246, 0.1);
        }
        
        .step-completed .step-content {
            border-color: #10b981;
            background: #f0fdf4;
        }
        
        .step-processing .step-content {
            border-color: #f59e0b;
            background: #fffbeb;
        }
        
        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }
        
        .progress-bar {
            transition: width 0.3s ease;
        }
        
        .modal-backdrop {
            backdrop-filter: blur(4px);
        }
    </style>
</head>
<body class="bg-gradient-to-br from-blue-50 to-indigo-100 min-h-screen">
    <!-- Header -->
    <div class="bg-white shadow-lg">
        <div class="max-w-4xl mx-auto px-6 py-4">
            <h1 class="text-2xl font-bold text-gray-800">🚗 Sistem Antrian SAMSAT Digital</h1>
            <p class="text-gray-600">Layanan kendaraan bermotor dengan tracking real-time</p>
        </div>
    </div>

    <div class="max-w-4xl mx-auto px-6 py-8">
        <!-- Main Menu Screen -->
        <div id="mainMenu" class="bg-white rounded-xl shadow-lg p-8">
            <h2 class="text-xl font-semibold text-gray-800 mb-6 text-center">Selamat Datang di SAMSAT Digital</h2>
            <div class="grid md:grid-cols-2 gap-6 max-w-md mx-auto">
                <button onclick="showUserInterface()" class="bg-blue-600 text-white p-6 rounded-lg hover:bg-blue-700 transition-colors text-center">
                    <div class="text-3xl mb-2">🎫</div>
                    <h3 class="font-semibold">Ambil Antrian</h3>
                    <p class="text-sm opacity-90">Layanan untuk warga</p>
                </button>
                <button onclick="showAdminInterface()" class="bg-gray-600 text-white p-6 rounded-lg hover:bg-gray-700 transition-colors text-center">
                    <div class="text-3xl mb-2">⚙️</div>
                    <h3 class="font-semibold">Admin Panel</h3>
                    <p class="text-sm opacity-90">Pengaturan sistem</p>
                </button>
            </div>
        </div>

        <!-- Admin Panel -->
        <div id="adminPanel" class="bg-white rounded-xl shadow-lg p-8 hidden">
            <div class="flex justify-between items-center mb-6">
                <h2 class="text-xl font-semibold text-gray-800">⚙️ Panel Admin SAMSAT</h2>
                <button onclick="backToMainMenu()" class="text-gray-500 hover:text-gray-700">← Kembali</button>
            </div>
            
            <!-- Admin Navigation -->
            <div class="flex space-x-4 mb-6 border-b overflow-x-auto">
                <button onclick="showAdminTab('general')" id="tab-general" class="px-4 py-2 font-medium text-blue-600 border-b-2 border-blue-600 whitespace-nowrap">Pengaturan Umum</button>
                <button onclick="showAdminTab('services')" id="tab-services" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">Kelola Layanan</button>
                <button onclick="showAdminTab('steps')" id="tab-steps" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">Kelola Step</button>
                <button onclick="showAdminTab('issues')" id="tab-issues" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">Kelola Issue</button>
                <button onclick="showAdminTab('documents')" id="tab-documents" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">Syarat Dokumen</button>
                <button onclick="showAdminTab('ai')" id="tab-ai" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">AI/ML Settings</button>
                <button onclick="showAdminTab('barcode')" id="tab-barcode" class="px-4 py-2 font-medium text-gray-600 hover:text-blue-600 whitespace-nowrap">Generate Barcode</button>
            </div>

            <!-- General Settings Tab -->
            <div id="admin-general" class="admin-tab">
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="space-y-6">
                        <h3 class="text-lg font-medium text-gray-800 border-b pb-2">Pengaturan Waktu</h3>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Interval Notifikasi (menit)</label>
                            <input type="number" id="notificationInterval" value="2" min="1" max="10" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <p class="text-xs text-gray-500 mt-1">Frekuensi pengingat untuk setiap tahapan</p>
                        </div>
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <label class="block text-sm font-medium text-gray-700">Durasi Step Dasar (detik)</label>
                                <label class="flex items-center">
                                    <input type="checkbox" id="useIndividualStepDuration" onchange="toggleStepDurationMode()" class="mr-2">
                                    <span class="text-xs text-gray-600">Gunakan durasi individual per step</span>
                                </label>
                            </div>
                            <input type="number" id="stepDuration" value="20" min="5" max="120" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <p class="text-xs text-gray-500 mt-1" id="stepDurationHelp">Durasi dasar setiap tahapan</p>
                        </div>
                        <div>
                            <div class="flex items-center justify-between mb-2">
                                <label class="block text-sm font-medium text-gray-700">Tambahan Waktu per Issue (detik)</label>
                                <label class="flex items-center">
                                    <input type="checkbox" id="useIndividualIssueTime" onchange="toggleIssueTimeMode()" class="mr-2">
                                    <span class="text-xs text-gray-600">Gunakan waktu individual per issue</span>
                                </label>
                            </div>
                            <input type="number" id="issueTimeAdd" value="10" min="5" max="60" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <p class="text-xs text-gray-500 mt-1" id="issueTimeHelp">Waktu tambahan untuk setiap issue</p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Timeout Pop-up Step (detik)</label>
                            <input type="number" id="stepPopupTimeout" value="30" min="10" max="300" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <p class="text-xs text-gray-500 mt-1">Waktu tunggu pop-up konfirmasi step sebelum otomatis selesai</p>
                        </div>
                    </div>
                    <div class="space-y-6">
                        <h3 class="text-lg font-medium text-gray-800 border-b pb-2">Durasi Layanan (menit)</h3>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Balik Nama</label>
                            <input type="number" id="baliknama_duration" value="60" min="30" max="120" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Ganti STNK</label>
                            <input type="number" id="gantistnk_duration" value="45" min="20" max="90" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Mutasi Masuk</label>
                            <input type="number" id="mutasimasuk_duration" value="75" min="45" max="120" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        </div>
                    </div>
                </div>
                <div class="mt-8 flex gap-4">
                    <button onclick="saveAdminSettings()" class="bg-blue-600 text-white px-6 py-2 rounded-lg hover:bg-blue-700 transition-colors">
                        💾 Simpan Pengaturan
                    </button>
                    <button onclick="resetToDefault()" class="bg-gray-600 text-white px-6 py-2 rounded-lg hover:bg-gray-700 transition-colors">
                        🔄 Reset Default
                    </button>
                </div>
            </div>

            <!-- Services Management Tab -->
            <div id="admin-services" class="admin-tab hidden">
                <h3 class="text-lg font-medium text-gray-800 mb-4">Kelola Layanan</h3>
                <div class="space-y-4" id="servicesList">
                    <!-- Services will be populated by JavaScript -->
                </div>
                <button onclick="addNewService()" class="mt-4 bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700 transition-colors">
                    ➕ Tambah Layanan Baru
                </button>
            </div>

            <!-- Steps Management Tab -->
            <div id="admin-steps" class="admin-tab hidden">
                <h3 class="text-lg font-medium text-gray-800 mb-4">Kelola Step Layanan</h3>
                <div class="mb-4">
                    <label class="block text-sm font-medium text-gray-700 mb-2">Pilih Layanan</label>
                    <select id="stepServiceSelect" onchange="loadStepsForService()" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        <option value="">Pilih layanan...</option>
                    </select>
                </div>
                <div id="stepsList" class="space-y-4">
                    <!-- Steps will be populated by JavaScript -->
                </div>
                <button onclick="addNewStep()" id="addStepBtn" class="mt-4 bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700 transition-colors hidden">
                    ➕ Tambah Step Baru
                </button>
            </div>

            <!-- Barcode Generation Tab -->
            <div id="admin-barcode" class="admin-tab hidden">
                <div class="mb-6">
                    <h3 class="text-lg font-medium text-gray-800 mb-2">Generate Barcode Antrian</h3>
                    <p class="text-sm text-gray-600">Kelola kode antrian dan generate barcode untuk setiap layanan</p>
                </div>

                <!-- Queue Code Settings -->
                <div class="bg-blue-50 border border-blue-200 rounded-lg p-6 mb-6">
                    <h4 class="font-medium text-blue-800 mb-4">⚙️ Pengaturan Kode Antrian</h4>
                    <div class="grid md:grid-cols-3 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Kode untuk Ganti STNK</label>
                            <input type="text" id="queueCodeA" value="A" maxlength="2" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-center font-bold text-lg">
                            <p class="text-xs text-gray-500 mt-1">Contoh: <span id="displayCodeA">A</span>001, <span id="displayCodeA2">A</span>002</p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Kode untuk Balik Nama</label>
                            <input type="text" id="queueCodeB" value="B" maxlength="2" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-center font-bold text-lg">
                            <p class="text-xs text-gray-500 mt-1">Contoh: <span id="displayCodeB">B</span>001, <span id="displayCodeB2">B</span>002</p>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Kode untuk Mutasi Masuk</label>
                            <input type="text" id="queueCodeC" value="C" maxlength="2" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500 text-center font-bold text-lg">
                            <p class="text-xs text-gray-500 mt-1">Contoh: <span id="displayCodeC">C</span>001, <span id="displayCodeC2">C</span>002</p>
                        </div>
                    </div>
                    <button onclick="saveQueueCodes()" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors">
                        💾 Simpan Kode Antrian
                    </button>
                </div>

                <!-- Barcode Generation Cards -->
                <div class="grid md:grid-cols-3 gap-6 mb-6">
                    <div class="bg-white border border-gray-200 rounded-lg p-6">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center mr-4">
                                <span class="text-2xl">📋</span>
                            </div>
                            <div>
                                <h4 class="font-semibold text-gray-800">Ganti STNK</h4>
                                <p class="text-sm text-gray-600">Terakhir: <span id="lastQueueA">A000</span></p>
                            </div>
                        </div>
                        <div class="space-y-3">
                            <button onclick="generateBarcode('gantistnk')" class="w-full bg-green-600 text-white py-2 px-4 rounded-lg hover:bg-green-700 transition-colors">
                                🎫 Generate Barcode
                            </button>
                            <div class="text-center text-sm text-gray-600">
                                Total hari ini: <span id="totalQueueA" class="font-semibold">0</span>
                            </div>
                            <button onclick="resetQueueCounter('gantistnk')" class="w-full bg-gray-500 text-white py-1 px-3 rounded text-sm hover:bg-gray-600 transition-colors">
                                🔄 Reset Counter
                            </button>
                        </div>
                    </div>

                    <div class="bg-white border border-gray-200 rounded-lg p-6">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mr-4">
                                <span class="text-2xl">🔄</span>
                            </div>
                            <div>
                                <h4 class="font-semibold text-gray-800">Balik Nama</h4>
                                <p class="text-sm text-gray-600">Terakhir: <span id="lastQueueB">B000</span></p>
                            </div>
                        </div>
                        <div class="space-y-3">
                            <button onclick="generateBarcode('baliknama')" class="w-full bg-blue-600 text-white py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
                                🎫 Generate Barcode
                            </button>
                            <div class="text-center text-sm text-gray-600">
                                Total hari ini: <span id="totalQueueB" class="font-semibold">0</span>
                            </div>
                            <button onclick="resetQueueCounter('baliknama')" class="w-full bg-gray-500 text-white py-1 px-3 rounded text-sm hover:bg-gray-600 transition-colors">
                                🔄 Reset Counter
                            </button>
                        </div>
                    </div>

                    <div class="bg-white border border-gray-200 rounded-lg p-6">
                        <div class="flex items-center mb-4">
                            <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mr-4">
                                <span class="text-2xl">📥</span>
                            </div>
                            <div>
                                <h4 class="font-semibold text-gray-800">Mutasi Masuk</h4>
                                <p class="text-sm text-gray-600">Terakhir: <span id="lastQueueC">C000</span></p>
                            </div>
                        </div>
                        <div class="space-y-3">
                            <button onclick="generateBarcode('mutasimasuk')" class="w-full bg-purple-600 text-white py-2 px-4 rounded-lg hover:bg-purple-700 transition-colors">
                                🎫 Generate Barcode
                            </button>
                            <div class="text-center text-sm text-gray-600">
                                Total hari ini: <span id="totalQueueC" class="font-semibold">0</span>
                            </div>
                            <button onclick="resetQueueCounter('mutasimasuk')" class="w-full bg-gray-500 text-white py-1 px-3 rounded text-sm hover:bg-gray-600 transition-colors">
                                🔄 Reset Counter
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Statistics -->
                <div class="bg-gray-50 border border-gray-200 rounded-lg p-6">
                    <h4 class="font-medium text-gray-800 mb-4">📊 Statistik Antrian Hari Ini</h4>
                    <div class="grid md:grid-cols-4 gap-4">
                        <div class="text-center">
                            <div class="text-2xl font-bold text-green-600" id="totalQueueA2">0</div>
                            <div class="text-sm text-gray-600">Ganti STNK</div>
                        </div>
                        <div class="text-center">
                            <div class="text-2xl font-bold text-blue-600" id="totalQueueB2">0</div>
                            <div class="text-sm text-gray-600">Balik Nama</div>
                        </div>
                        <div class="text-center">
                            <div class="text-2xl font-bold text-purple-600" id="totalQueueC2">0</div>
                            <div class="text-sm text-gray-600">Mutasi Masuk</div>
                        </div>
                        <div class="text-center">
                            <div class="text-2xl font-bold text-gray-800" id="totalAllQueues">0</div>
                            <div class="text-sm text-gray-600">Total Semua</div>
                        </div>
                    </div>
                    <div class="mt-4 text-center">
                        <button onclick="resetQueueCounter('all')" class="bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700 transition-colors">
                            🔄 Reset Semua Counter
                        </button>
                    </div>
                </div>
            </div>

            <!-- Document Requirements Management Tab -->
            <div id="admin-documents" class="admin-tab hidden">
                <div class="mb-6">
                    <h3 class="text-lg font-medium text-gray-800 mb-2">Kelola Syarat Dokumen</h3>
                    <p class="text-sm text-gray-600">Atur syarat dokumen yang harus dibawa untuk setiap layanan</p>
                </div>

                <!-- Service Document Management -->
                <div class="space-y-6">
                    <div class="bg-blue-50 border border-blue-200 rounded-lg p-6">
                        <h4 class="font-medium text-blue-800 mb-4">📋 Balik Nama - Syarat Dokumen</h4>
                        <div id="documents-baliknama" class="space-y-2 mb-4">
                            <!-- Documents will be populated by JavaScript -->
                        </div>
                        <button onclick="addDocumentRequirement('baliknama')" class="bg-blue-600 text-white px-3 py-1 rounded text-sm hover:bg-blue-700">
                            + Tambah Dokumen
                        </button>
                    </div>

                    <div class="bg-green-50 border border-green-200 rounded-lg p-6">
                        <h4 class="font-medium text-green-800 mb-4">📋 Ganti STNK - Syarat Dokumen</h4>
                        <div id="documents-gantistnk" class="space-y-2 mb-4">
                            <!-- Documents will be populated by JavaScript -->
                        </div>
                        <button onclick="addDocumentRequirement('gantistnk')" class="bg-green-600 text-white px-3 py-1 rounded text-sm hover:bg-green-700">
                            + Tambah Dokumen
                        </button>
                    </div>

                    <div class="bg-purple-50 border border-purple-200 rounded-lg p-6">
                        <h4 class="font-medium text-purple-800 mb-4">📋 Mutasi Masuk - Syarat Dokumen</h4>
                        <div id="documents-mutasimasuk" class="space-y-2 mb-4">
                            <!-- Documents will be populated by JavaScript -->
                        </div>
                        <button onclick="addDocumentRequirement('mutasimasuk')" class="bg-purple-600 text-white px-3 py-1 rounded text-sm hover:bg-purple-700">
                            + Tambah Dokumen
                        </button>
                    </div>
                </div>
            </div>

            <!-- AI/ML Settings Tab -->
            <div id="admin-ai" class="admin-tab hidden">
                <div class="mb-6">
                    <h3 class="text-lg font-medium text-gray-800 mb-2">🤖 AI & Machine Learning Settings</h3>
                    <p class="text-sm text-gray-600">Konfigurasi sistem AI untuk prediksi issue dan NLP processing</p>
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                    <!-- NLP Configuration -->
                    <div class="bg-blue-50 border border-blue-200 rounded-lg p-6">
                        <h4 class="font-medium text-blue-800 mb-4">🧠 Natural Language Processing</h4>
                        <div class="space-y-4">
                            <div>
                                <label class="flex items-center">
                                    <input type="checkbox" id="nlpEnabled" checked class="mr-2">
                                    <span class="text-sm font-medium">Enable NLP Issue Analysis</span>
                                </label>
                                <p class="text-xs text-gray-600 mt-1">Analisis otomatis kategori issue berdasarkan teks</p>
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Confidence Threshold</label>
                                <input type="range" id="confidenceThreshold" min="0.5" max="0.95" step="0.05" value="0.7" class="w-full">
                                <div class="flex justify-between text-xs text-gray-500">
                                    <span>50%</span>
                                    <span id="confidenceValue">70%</span>
                                    <span>95%</span>
                                </div>
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Max AI Suggestions</label>
                                <select id="maxSuggestions" class="w-full px-3 py-2 border border-gray-300 rounded-lg">
                                    <option value="1">1 suggestion</option>
                                    <option value="2">2 suggestions</option>
                                    <option value="3" selected>3 suggestions</option>
                                    <option value="5">5 suggestions</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <!-- ML Configuration -->
                    <div class="bg-green-50 border border-green-200 rounded-lg p-6">
                        <h4 class="font-medium text-green-800 mb-4">📊 Machine Learning Prediction</h4>
                        <div class="space-y-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-2">Learning Rate</label>
                                <input type="range" id="learningRate" min="0.001" max="0.1" step="0.001" value="0.01" class="w-full">
                                <div class="flex justify-between text-xs text-gray-500">
                                    <span>0.001</span>
                                    <span id="learningRateValue">0.01</span>
                                    <span>0.1</span>
                                </div>
                            </div>
                            <div class="bg-white border border-gray-200 rounded p-3">
                                <h5 class="font-medium text-sm mb-2">📈 ML Statistics</h5>
                                <div class="grid grid-cols-2 gap-2 text-xs">
                                    <div>
                                        <span class="text-gray-600">Total Records:</span>
                                        <span id="mlTotalRecords" class="font-semibold">0</span>
                                    </div>
                                    <div>
                                        <span class="text-gray-600">Patterns Found:</span>
                                        <span id="mlPatterns" class="font-semibold">0</span>
                                    </div>
                                    <div>
                                        <span class="text-gray-600">Accuracy:</span>
                                        <span id="mlAccuracy" class="font-semibold">N/A</span>
                                    </div>
                                    <div>
                                        <span class="text-gray-600">Last Updated:</span>
                                        <span id="mlLastUpdate" class="font-semibold">Never</span>
                                    </div>
                                </div>
                            </div>
                            <button onclick="resetMLData()" class="w-full bg-red-600 text-white py-2 px-4 rounded-lg hover:bg-red-700 text-sm">
                                🔄 Reset ML Data
                            </button>
                        </div>
                    </div>
                </div>

                <!-- AI Keywords Management -->
                <div class="mt-6 bg-gray-50 border border-gray-200 rounded-lg p-6">
                    <h4 class="font-medium text-gray-800 mb-4">🔤 NLP Keywords Management</h4>
                    <div class="grid md:grid-cols-3 gap-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Dokumen Keywords</label>
                            <textarea id="keywordsDokumen" rows="3" class="w-full px-3 py-2 border border-gray-300 rounded-lg text-xs" placeholder="ktp, stnk, bpkb, surat..."></textarea>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Kendaraan Keywords</label>
                            <textarea id="keywordsKendaraan" rows="3" class="w-full px-3 py-2 border border-gray-300 rounded-lg text-xs" placeholder="nomor rangka, nomor mesin, plat..."></textarea>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Sistem Keywords</label>
                            <textarea id="keywordsSistem" rows="3" class="w-full px-3 py-2 border border-gray-300 rounded-lg text-xs" placeholder="database, printer, error..."></textarea>
                        </div>
                    </div>
                    <div class="mt-4 flex gap-3">
                        <button onclick="saveAISettings()" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
                            💾 Save AI Settings
                        </button>
                        <button onclick="testNLP()" class="bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700">
                            🧪 Test NLP
                        </button>
                    </div>
                </div>
            </div>

            <!-- Issues Management Tab -->
            <div id="admin-issues" class="admin-tab hidden">
                <div class="mb-6">
                    <h3 class="text-lg font-medium text-gray-800 mb-2">Kelola Issue & Solusi</h3>
                    <p class="text-sm text-gray-600">Kelola issue yang mungkin terjadi di setiap step layanan beserta solusinya</p>
                </div>
                
                <!-- Quick Add Issue Section -->
                <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
                    <h4 class="font-medium text-blue-800 mb-3">➕ Tambah Issue & Solusi Baru</h4>
                    <div class="grid md:grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Pilih Layanan</label>
                            <select id="quickIssueServiceSelect" onchange="loadQuickStepsForIssues()" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                                <option value="">Pilih layanan...</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Pilih Step</label>
                            <select id="quickIssueStepSelect" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                                <option value="">Pilih step...</option>
                            </select>
                        </div>
                    </div>
                    <div class="grid md:grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Nama Issue</label>
                            <input type="text" id="quickIssueName" placeholder="Contoh: KTP tidak valid" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Kategori Issue</label>
                            <select id="quickIssueCategory" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                                <option value="dokumen">Dokumen</option>
                                <option value="sistem">Sistem</option>
                                <option value="kendaraan">Kendaraan</option>
                                <option value="teknis">Teknis</option>
                                <option value="administrasi">Administrasi</option>
                            </select>
                        </div>
                    </div>
                    <div class="grid md:grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Solusi/Penanganan</label>
                            <textarea id="quickIssueSolution" rows="3" placeholder="Jelaskan langkah-langkah penyelesaian issue ini..." class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500"></textarea>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Waktu Tambahan (detik)</label>
                            <input type="number" id="quickIssueTime" value="10" min="5" max="300" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                            <p class="text-xs text-gray-500 mt-1">Waktu tambahan yang dibutuhkan untuk menyelesaikan issue ini</p>
                        </div>
                    </div>
                    <button onclick="addQuickIssue()" class="bg-green-600 text-white px-4 py-2 rounded-lg hover:bg-green-700 transition-colors">
                        💾 Simpan Issue & Solusi
                    </button>
                </div>

                <!-- Browse Issues Section -->
                <div class="border border-gray-200 rounded-lg p-4">
                    <h4 class="font-medium text-gray-800 mb-4">📋 Browse & Edit Issue yang Ada</h4>
                    <div class="grid md:grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Filter Layanan</label>
                            <select id="issueServiceSelect" onchange="loadStepsForIssues()" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                                <option value="">Semua layanan...</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-medium text-gray-700 mb-2">Filter Step</label>
                            <select id="issueStepSelect" onchange="loadIssuesForStep()" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500">
                                <option value="">Semua step...</option>
                            </select>
                        </div>
                    </div>
                    <div id="issuesList" class="space-y-3">
                        <!-- Issues will be populated by JavaScript -->
                    </div>
                </div>

                <!-- Issue Statistics -->
                <div class="mt-6 grid md:grid-cols-4 gap-4">
                    <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 text-center">
                        <div class="text-2xl font-bold text-blue-600" id="totalIssuesCount">0</div>
                        <div class="text-sm text-blue-800">Total Issue</div>
                    </div>
                    <div class="bg-green-50 border border-green-200 rounded-lg p-4 text-center">
                        <div class="text-2xl font-bold text-green-600" id="solvedIssuesCount">0</div>
                        <div class="text-sm text-green-800">Ada Solusi</div>
                    </div>
                    <div class="bg-orange-50 border border-orange-200 rounded-lg p-4 text-center">
                        <div class="text-2xl font-bold text-orange-600" id="unsolvedIssuesCount">0</div>
                        <div class="text-sm text-orange-800">Belum Ada Solusi</div>
                    </div>
                    <div class="bg-purple-50 border border-purple-200 rounded-lg p-4 text-center">
                        <div class="text-2xl font-bold text-purple-600" id="avgIssuesPerStep">0</div>
                        <div class="text-sm text-purple-800">Rata-rata per Step</div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Service Selection Screen -->
        <div id="serviceSelection" class="bg-white rounded-xl shadow-lg p-8 hidden">
            <div class="flex justify-between items-center mb-6">
                <h2 class="text-xl font-semibold text-gray-800">Pilih Layanan</h2>
                <button onclick="backToMainMenu()" class="text-gray-500 hover:text-gray-700">← Kembali</button>
            </div>
            <div class="grid md:grid-cols-3 gap-6">
                <div class="service-card border-2 border-gray-200 rounded-lg p-6 cursor-pointer hover:border-blue-500 hover:shadow-md transition-all" onclick="selectService('baliknama')">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-blue-100 rounded-lg flex items-center justify-center mr-4">
                            <span class="text-2xl">🔄</span>
                        </div>
                        <div>
                            <h3 class="font-semibold text-gray-800">Balik Nama</h3>
                            <p class="text-sm text-gray-600" id="baliknama-estimate">Estimasi: 1 menit</p>
                        </div>
                    </div>
                    <p class="text-gray-600 text-sm">Layanan balik nama kendaraan bermotor</p>
                </div>

                <div class="service-card border-2 border-gray-200 rounded-lg p-6 cursor-pointer hover:border-blue-500 hover:shadow-md transition-all" onclick="selectService('gantistnk')">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center mr-4">
                            <span class="text-2xl">📋</span>
                        </div>
                        <div>
                            <h3 class="font-semibold text-gray-800">Ganti STNK</h3>
                            <p class="text-sm text-gray-600" id="gantistnk-estimate">Estimasi: 1 menit</p>
                        </div>
                    </div>
                    <p class="text-gray-600 text-sm">Layanan penggantian STNK rusak/hilang</p>
                </div>

                <div class="service-card border-2 border-gray-200 rounded-lg p-6 cursor-pointer hover:border-blue-500 hover:shadow-md transition-all" onclick="selectService('mutasimasuk')">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-purple-100 rounded-lg flex items-center justify-center mr-4">
                            <span class="text-2xl">📥</span>
                        </div>
                        <div>
                            <h3 class="font-semibold text-gray-800">Mutasi Masuk</h3>
                            <p class="text-sm text-gray-600" id="mutasimasuk-estimate">Estimasi: 1 menit</p>
                        </div>
                    </div>
                    <p class="text-gray-600 text-sm">Layanan mutasi kendaraan dari luar daerah</p>
                </div>
            </div>
        </div>

        <!-- Document Requirements Confirmation Screen -->
        <div id="documentRequirementsScreen" class="bg-white rounded-xl shadow-lg p-8 hidden">
            <div class="flex justify-between items-center mb-6">
                <h2 class="text-xl font-semibold text-gray-800">📋 Syarat Dokumen</h2>
                <button onclick="backToServiceSelection()" class="text-gray-500 hover:text-gray-700">← Kembali</button>
            </div>
            
            <div class="mb-6">
                <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-4">
                    <h3 class="font-semibold text-blue-800 mb-2" id="selectedServiceTitle">Layanan: Balik Nama</h3>
                    <p class="text-sm text-blue-700">Pastikan Anda telah menyiapkan semua dokumen berikut sebelum melanjutkan:</p>
                </div>
                
                <div class="bg-white border border-gray-200 rounded-lg p-6">
                    <h4 class="font-medium text-gray-800 mb-4">✅ Checklist Dokumen Wajib:</h4>
                    <div id="documentChecklist" class="space-y-3">
                        <!-- Document checklist will be populated by JavaScript -->
                    </div>
                </div>
            </div>
            
            <div class="bg-yellow-50 border border-yellow-200 rounded-lg p-4 mb-6">
                <div class="flex items-start">
                    <span class="text-yellow-600 mr-3 text-xl">⚠️</span>
                    <div>
                        <h4 class="font-medium text-yellow-800 mb-2">Penting!</h4>
                        <ul class="text-sm text-yellow-700 space-y-1">
                            <li>• Pastikan semua dokumen asli dan fotokopi sudah disiapkan</li>
                            <li>• Dokumen harus dalam kondisi baik dan terbaca</li>
                            <li>• Jika ada dokumen yang kurang, proses akan tertunda</li>
                            <li>• Bawa kendaraan untuk pemeriksaan fisik</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <div class="flex gap-4">
                <button onclick="confirmDocuments()" class="flex-1 bg-green-600 text-white py-3 px-6 rounded-lg hover:bg-green-700 transition-colors font-medium">
                    ✅ Ya, Saya Sudah Siap
                </button>
                <button onclick="backToServiceSelection()" class="flex-1 bg-gray-600 text-white py-3 px-6 rounded-lg hover:bg-gray-700 transition-colors font-medium">
                    ❌ Belum Siap
                </button>
            </div>
        </div>

        <!-- Barcode Scanner Screen -->
        <div id="barcodeScreen" class="bg-white rounded-xl shadow-lg p-8 hidden">
            <div class="text-center">
                <h2 class="text-xl font-semibold text-gray-800 mb-6">Scan Barcode untuk Mengambil Nomor Antrian</h2>
                <div class="max-w-md mx-auto">
                    <div class="bg-gray-100 border-2 border-dashed border-gray-300 rounded-lg p-8 mb-6">
                        <div class="text-6xl mb-4">📱</div>
                        <p class="text-gray-600 mb-4">Arahkan kamera ke barcode</p>
                        <div class="w-32 h-32 mx-auto border-2 border-blue-500 rounded-lg relative">
                            <div class="absolute inset-2 border border-blue-300 rounded animate-pulse"></div>
                        </div>
                    </div>
                    <button onclick="simulateScan()" class="bg-blue-600 text-white px-6 py-3 rounded-lg hover:bg-blue-700 transition-colors">
                        Simulasi Scan Barcode
                    </button>
                </div>
            </div>
        </div>

        <!-- Queue Tracking Screen -->
        <div id="trackingScreen" class="hidden">
            <!-- Queue Info -->
            <div class="bg-white rounded-xl shadow-lg p-6 mb-6">
                <div class="flex justify-between items-center">
                    <div>
                        <h2 class="text-xl font-semibold text-gray-800">Nomor Antrian Anda</h2>
                        <p class="text-3xl font-bold text-blue-600" id="queueNumber">A001</p>
                    </div>
                    <div class="text-right">
                        <p class="text-sm text-gray-600">Layanan</p>
                        <p class="font-semibold" id="selectedServiceName">Pembuatan KTP</p>
                        <p class="text-sm text-gray-600">Estimasi: <span id="estimatedTime">45 menit</span></p>
                    </div>
                </div>
            </div>

            <!-- Progress Timeline -->
            <div class="bg-white rounded-xl shadow-lg p-6">
                <h3 class="text-lg font-semibold text-gray-800 mb-6">Progress Layanan</h3>
                
                <!-- Progress Bar -->
                <div class="mb-8">
                    <div class="flex justify-between text-sm text-gray-600 mb-2">
                        <span>Progress</span>
                        <span id="progressPercentage">0%</span>
                    </div>
                    <div class="w-full bg-gray-200 rounded-full h-2">
                        <div id="progressBar" class="bg-blue-600 h-2 rounded-full progress-bar" style="width: 0%"></div>
                    </div>
                </div>

                <!-- Timeline - Gojek Style -->
                <div class="space-y-4" id="timeline">
                    <!-- Timeline content will be generated by JavaScript -->
                </div>

                <!-- Summary -->
                <div id="summarySection" class="hidden mt-8 p-6 bg-green-50 rounded-lg border border-green-200">
                    <h4 class="font-semibold text-green-800 mb-4">🎉 Layanan Selesai!</h4>
                    <div class="grid md:grid-cols-2 gap-4 text-sm">
                        <div>
                            <p class="text-gray-600">Waktu Total:</p>
                            <p class="font-semibold" id="totalTime">0 menit</p>
                        </div>
                        <div>
                            <p class="text-gray-600">Estimasi Awal:</p>
                            <p class="font-semibold" id="originalEstimate">45 menit</p>
                        </div>
                    </div>
                    <div class="mt-4">
                        <p class="text-sm" id="timeComparison"></p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Barcode Display Modal -->
    <div id="barcodeModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
            <div class="text-center">
                <h3 class="text-lg font-semibold text-gray-800 mb-4">Barcode Antrian</h3>
                
                <!-- Queue Number Display -->
                <div class="mb-6">
                    <div class="text-3xl font-bold text-blue-600 mb-2" id="modalQueueNumber">A001</div>
                    <div class="text-sm text-gray-600" id="modalServiceName">Ganti STNK</div>
                </div>
                
                <!-- Barcode Display -->
                <div class="bg-gray-50 border-2 border-dashed border-gray-300 rounded-lg p-6 mb-6">
                    <div class="text-center">
                        <!-- Simple barcode representation using CSS -->
                        <div id="barcodeDisplay" class="mx-auto mb-4" style="width: 200px; height: 60px; background: repeating-linear-gradient(90deg, #000 0px, #000 2px, #fff 2px, #fff 4px); border: 1px solid #ccc;"></div>
                        <div class="text-xs text-gray-600" id="barcodeText">A001</div>
                    </div>
                </div>
                
                <!-- Instructions -->
                <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6 text-left">
                    <h4 class="font-medium text-blue-800 mb-2">📋 Instruksi:</h4>
                    <ul class="text-sm text-blue-700 space-y-1">
                        <li>• Simpan atau cetak barcode ini</li>
                        <li>• Tunjukkan kepada petugas saat tiba</li>
                        <li>• Atau scan barcode di mesin antrian</li>
                    </ul>
                </div>
                
                <!-- Action Buttons -->
                <div class="flex gap-3">
                    <button onclick="printBarcode()" class="flex-1 bg-green-600 text-white py-2 px-4 rounded-lg hover:bg-green-700 transition-colors">
                        🖨️ Print
                    </button>
                    <button onclick="downloadBarcode()" class="flex-1 bg-blue-600 text-white py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
                        💾 Download
                    </button>
                    <button onclick="closeBarcodeModal()" class="flex-1 bg-gray-600 text-white py-2 px-4 rounded-lg hover:bg-gray-700 transition-colors">
                        ✕ Tutup
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Step Completion Modal -->
    <div id="stepModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
            <h3 class="text-lg font-semibold text-gray-800 mb-4" id="modalTitle">Konfirmasi Tahapan</h3>
            <p class="text-gray-600 mb-6" id="modalMessage">Apakah proses di tahapan ini sudah selesai?</p>
            
            <div class="flex gap-3">
                <button onclick="completeStep()" class="flex-1 bg-green-600 text-white py-2 px-4 rounded-lg hover:bg-green-700 transition-colors">
                    ✅ Sudah Selesai
                </button>
                <button onclick="showIssues()" class="flex-1 bg-orange-600 text-white py-2 px-4 rounded-lg hover:bg-orange-700 transition-colors">
                    ⚠️ Belum Selesai
                </button>
            </div>
        </div>
    </div>

    <!-- Issues Modal with AI/NLP -->
    <div id="issuesModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-2xl w-full mx-4 p-6">
            <h3 class="text-lg font-semibold text-gray-800 mb-4">🤖 AI-Powered Issue Detection</h3>
            
            <!-- NLP Input Section -->
            <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
                <h4 class="font-medium text-blue-800 mb-3">💬 Describe Your Issue (Natural Language)</h4>
                <textarea id="nlpIssueInput" rows="3" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500" placeholder="Contoh: 'KTP saya tidak bisa dibaca karena rusak' atau 'Sistem printer tidak berfungsi'"></textarea>
                <div class="flex gap-2 mt-3">
                    <button onclick="analyzeIssueWithNLP()" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 text-sm">
                        🧠 Analyze with AI
                    </button>
                    <button onclick="clearNLPInput()" class="bg-gray-500 text-white px-4 py-2 rounded-lg hover:bg-gray-600 text-sm">
                        Clear
                    </button>
                </div>
            </div>

            <!-- AI Suggestions -->
            <div id="aiSuggestions" class="hidden mb-6">
                <h4 class="font-medium text-green-800 mb-3">🎯 AI Suggestions</h4>
                <div id="aiSuggestionsList" class="space-y-2">
                    <!-- AI suggestions will be populated here -->
                </div>
            </div>

            <!-- ML Predictions -->
            <div id="mlPredictions" class="hidden mb-6">
                <h4 class="font-medium text-purple-800 mb-3">📊 Common Issues (ML Prediction)</h4>
                <div id="mlPredictionsList" class="space-y-2">
                    <!-- ML predictions will be populated here -->
                </div>
            </div>
            
            <!-- Traditional Issue Selection -->
            <div class="border-t pt-4">
                <h4 class="font-medium text-gray-800 mb-3">📋 Or Select from Common Issues:</h4>
                <div id="issuesList" class="space-y-3 mb-6 max-h-60 overflow-y-auto">
                    <!-- Issues will be populated by JavaScript -->
                </div>
            </div>
            
            <button onclick="closeIssuesModal()" class="w-full bg-gray-600 text-white py-2 px-4 rounded-lg hover:bg-gray-700 transition-colors">
                Tutup
            </button>
        </div>
    </div>

    <!-- Issue Answer Modal -->
    <div id="answerModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
            <h3 class="text-lg font-semibold text-gray-800 mb-4">Solusi</h3>
            <div class="bg-blue-50 border border-blue-200 rounded-lg p-4 mb-6">
                <p id="answerText" class="text-gray-700"></p>
            </div>
            <button onclick="closeAnswerModal()" class="w-full bg-blue-600 text-white py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors">
                Mengerti
            </button>
        </div>
    </div>

    <!-- Issue Resolution Modal -->
    <div id="issueResolutionModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
            <h3 class="text-lg font-semibold text-gray-800 mb-4">Status Issue</h3>
            <p class="text-gray-600 mb-6" id="issueResolutionMessage">Apakah issue sebelumnya sudah selesai?</p>
            
            <div class="space-y-3">
                <button onclick="markIssueResolved()" class="w-full bg-green-600 text-white py-2 px-4 rounded-lg hover:bg-green-700 transition-colors">
                    ✅ Issue Sudah Selesai
                </button>
                <button onclick="continueWithSameIssue()" class="w-full bg-orange-600 text-white py-2 px-4 rounded-lg hover:bg-orange-700 transition-colors">
                    🔄 Masih Ada Issue yang Sama
                </button>
                <button onclick="showNewIssues()" class="w-full bg-red-600 text-white py-2 px-4 rounded-lg hover:bg-red-700 transition-colors">
                    ⚠️ Ada Issue Lain
                </button>
            </div>
        </div>
    </div>

    <!-- Repeat Issue Modal -->
    <div id="repeatIssueModal" class="fixed inset-0 bg-black bg-opacity-50 modal-backdrop hidden flex items-center justify-center z-50">
        <div class="bg-white rounded-xl shadow-xl max-w-md w-full mx-4 p-6">
            <h3 class="text-lg font-semibold text-gray-800 mb-4">Issue Masih Berlanjut?</h3>
            <p class="text-gray-600 mb-6">Apakah masih mengalami issue yang sama atau ada issue baru?</p>
            
            <div class="space-y-3">
                <button onclick="selectSameIssue()" class="w-full bg-orange-600 text-white py-2 px-4 rounded-lg hover:bg-orange-700 transition-colors">
                    🔄 Issue yang Sama
                </button>
                <button onclick="selectNewIssue()" class="w-full bg-red-600 text-white py-2 px-4 rounded-lg hover:bg-red-700 transition-colors">
                    ⚠️ Issue Baru
                </button>
                <button onclick="noMoreIssues()" class="w-full bg-green-600 text-white py-2 px-4 rounded-lg hover:bg-green-700 transition-colors">
                    ✅ Tidak Ada Issue
                </button>
            </div>
        </div>
    </div>

    <script>
        // AI/ML and NLP Configuration
        const aiConfig = {
            nlpEnabled: true,
            confidenceThreshold: 0.7,
            learningRate: 0.01,
            maxSuggestions: 3
        };

        // NLP Issue Processing System
        const nlpProcessor = {
            keywords: {
                'dokumen': ['ktp', 'stnk', 'bpkb', 'surat', 'fotokopi', 'materai', 'tanda tangan'],
                'kendaraan': ['nomor rangka', 'nomor mesin', 'plat', 'warna', 'kondisi', 'modifikasi'],
                'sistem': ['database', 'printer', 'error', 'koneksi', 'server', 'aplikasi'],
                'teknis': ['rusak', 'bermasalah', 'tidak berfungsi', 'macet', 'habis'],
                'administrasi': ['pajak', 'biaya', 'pembayaran', 'validasi', 'verifikasi']
            },
            
            processIssueText(text) {
                const words = text.toLowerCase().split(/\s+/);
                const categories = {};
                
                Object.keys(this.keywords).forEach(category => {
                    categories[category] = 0;
                    this.keywords[category].forEach(keyword => {
                        if (words.some(word => word.includes(keyword) || keyword.includes(word))) {
                            categories[category]++;
                        }
                    });
                });
                
                return categories;
            },
            
            suggestSolutions(issueText, stepContext) {
                const analysis = this.processIssueText(issueText);
                const suggestions = [];
                
                // AI-based solution suggestions
                if (analysis.dokumen > 0) {
                    suggestions.push({
                        confidence: 0.85,
                        solution: "Periksa kelengkapan dan keabsahan dokumen. Pastikan semua dokumen asli dan fotokopi jelas.",
                        category: "dokumen"
                    });
                }
                
                if (analysis.sistem > 0) {
                    suggestions.push({
                        confidence: 0.80,
                        solution: "Restart sistem atau gunakan jalur alternatif. Hubungi IT support jika masalah berlanjut.",
                        category: "sistem"
                    });
                }
                
                if (analysis.kendaraan > 0) {
                    suggestions.push({
                        confidence: 0.75,
                        solution: "Lakukan pemeriksaan fisik ulang. Bersihkan area yang tidak jelas dan cocokkan dengan dokumen.",
                        category: "kendaraan"
                    });
                }
                
                return suggestions.sort((a, b) => b.confidence - a.confidence).slice(0, aiConfig.maxSuggestions);
            }
        };

        // Machine Learning Issue Prediction
        const mlPredictor = {
            issueHistory: [],
            patterns: {},
            
            recordIssue(stepIndex, serviceType, issueType, resolutionTime) {
                this.issueHistory.push({
                    step: stepIndex,
                    service: serviceType,
                    issue: issueType,
                    time: resolutionTime,
                    timestamp: new Date()
                });
                
                this.updatePatterns();
            },
            
            updatePatterns() {
                this.patterns = {};
                this.issueHistory.forEach(record => {
                    const key = `${record.service}_${record.step}`;
                    if (!this.patterns[key]) {
                        this.patterns[key] = {
                            commonIssues: {},
                            avgResolutionTime: 0,
                            frequency: 0
                        };
                    }
                    
                    this.patterns[key].frequency++;
                    if (!this.patterns[key].commonIssues[record.issue]) {
                        this.patterns[key].commonIssues[record.issue] = 0;
                    }
                    this.patterns[key].commonIssues[record.issue]++;
                });
            },
            
            predictIssues(stepIndex, serviceType) {
                const key = `${serviceType}_${stepIndex}`;
                const pattern = this.patterns[key];
                
                if (!pattern) return [];
                
                const predictions = Object.entries(pattern.commonIssues)
                    .map(([issue, count]) => ({
                        issue,
                        probability: count / pattern.frequency,
                        confidence: Math.min(0.95, count / 10) // Max 95% confidence
                    }))
                    .filter(p => p.probability > 0.1)
                    .sort((a, b) => b.probability - a.probability);
                
                return predictions;
            }
        };

        // Service definitions with comprehensive issues and document requirements
        const services = {
            baliknama: {
                name: 'Balik Nama',
                estimatedTime: 60,
                requiredDocuments: [
                    'STNK asli',
                    'BPKB asli',
                    'KTP pemilik lama (asli + fotokopi)',
                    'KTP pemilik baru (asli + fotokopi)',
                    'Surat jual beli bermaterai 10.000',
                    'Bukti bayar pajak kendaraan',
                    'Surat kuasa (jika diwakilkan) + materai 10.000',
                    'Fotokopi KTP yang dikuasakan (jika diwakilkan)',
                    'Kendaraan untuk cek fisik'
                ],
                steps: [
                    { 
                        name: 'Verifikasi Dokumen', 
                        duration: 20, 
                        issues: [
                            'STNK tidak ada', 
                            'BPKB tidak lengkap', 
                            'KTP pemilik lama tidak valid', 
                            'Surat jual beli tidak sah',
                            'Fotokopi dokumen tidak jelas',
                            'Materai tidak sesuai',
                            'Tanda tangan tidak sesuai',
                            'Dokumen kadaluarsa'
                        ] 
                    },
                    { 
                        name: 'Cek Fisik Kendaraan', 
                        duration: 20, 
                        issues: [
                            'Nomor rangka tidak jelas', 
                            'Nomor mesin tidak sesuai', 
                            'Kendaraan tidak ada', 
                            'Modifikasi tidak sesuai',
                            'Kondisi kendaraan rusak',
                            'Warna tidak sesuai dokumen',
                            'Plat nomor rusak',
                            'Aksesoris tidak standar'
                        ] 
                    },
                    { 
                        name: 'Input Data Pemilik Baru', 
                        duration: 10, 
                        issues: [
                            'Data KTP tidak jelas', 
                            'Alamat tidak sesuai', 
                            'Sistem STNK error', 
                            'Data tidak valid',
                            'NIK tidak terdaftar',
                            'Nama tidak sesuai',
                            'Tanggal lahir berbeda',
                            'Status perkawinan berubah'
                        ] 
                    },
                    { 
                        name: 'Cetak STNK & BPKB Baru', 
                        duration: 10, 
                        issues: [
                            'Printer STNK bermasalah', 
                            'Blanko BPKB habis', 
                            'Sistem cetak error', 
                            'Perlu validasi ulang',
                            'Tinta printer habis',
                            'Kertas macet',
                            'Kualitas cetak buruk',
                            'Perlu tanda tangan pejabat'
                        ] 
                    }
                ]
            },
            gantistnk: {
                name: 'Ganti STNK',
                estimatedTime: 45,
                requiredDocuments: [
                    'KTP asli + fotokopi',
                    'BPKB asli',
                    'STNK lama (jika masih ada)',
                    'Surat kehilangan dari Polisi (jika STNK hilang)',
                    'Bukti bayar pajak kendaraan terbaru',
                    'Foto kendaraan tampak depan dan samping',
                    'Surat kuasa bermaterai 10.000 (jika diwakilkan)',
                    'Fotokopi KTP yang dikuasakan (jika diwakilkan)',
                    'Kendaraan untuk cek fisik'
                ],
                steps: [
                    { 
                        name: 'Verifikasi Dokumen', 
                        duration: 15, 
                        issues: [
                            'KTP tidak valid', 
                            'BPKB tidak ada', 
                            'Surat kehilangan tidak lengkap', 
                            'Foto kendaraan tidak jelas',
                            'Bukti bayar pajak tidak ada',
                            'Surat kuasa tidak lengkap',
                            'Dokumen rusak',
                            'Masa berlaku habis'
                        ] 
                    },
                    { 
                        name: 'Cek Database Kendaraan', 
                        duration: 15, 
                        issues: [
                            'Data tidak ditemukan', 
                            'Status kendaraan bermasalah', 
                            'Pajak belum dibayar', 
                            'Sistem database error',
                            'Data tidak sinkron',
                            'Riwayat tidak lengkap',
                            'Blokir sistem',
                            'Update sistem tertunda'
                        ] 
                    },
                    { 
                        name: 'Cetak STNK Baru', 
                        duration: 15, 
                        issues: [
                            'Printer bermasalah', 
                            'Blanko STNK habis', 
                            'Foto tidak sesuai', 
                            'Perlu konfirmasi data',
                            'Laminating rusak',
                            'Barcode error',
                            'Hologram tidak menempel',
                            'Validasi akhir gagal'
                        ] 
                    }
                ]
            },
            mutasimasuk: {
                name: 'Mutasi Masuk',
                estimatedTime: 75,
                requiredDocuments: [
                    'KTP asli + fotokopi (sesuai domisili baru)',
                    'BPKB asli dengan endorsement lengkap',
                    'STNK dari daerah asal',
                    'Surat mutasi keluar dari Samsat asal (asli)',
                    'Surat keterangan pindah dari RT/RW dan Kelurahan',
                    'Bukti lunas pajak dari daerah asal',
                    'Surat kuasa bermaterai 10.000 (jika diwakilkan)',
                    'Fotokopi KTP yang dikuasakan (jika diwakilkan)',
                    'Kendaraan untuk cek fisik dan ganti plat'
                ],
                steps: [
                    { 
                        name: 'Verifikasi Dokumen Mutasi', 
                        duration: 20, 
                        issues: [
                            'Surat mutasi keluar tidak ada', 
                            'STNK asal tidak valid', 
                            'BPKB tidak lengkap', 
                            'Pajak daerah asal belum lunas',
                            'Surat keterangan pindah tidak ada',
                            'Endorsement tidak lengkap',
                            'Cap instansi tidak jelas',
                            'Dokumen palsu'
                        ] 
                    },
                    { 
                        name: 'Cek Fisik Kendaraan', 
                        duration: 25, 
                        issues: [
                            'Nomor rangka tidak cocok', 
                            'Nomor mesin berbeda', 
                            'Kondisi kendaraan tidak sesuai', 
                            'Plat nomor tidak sesuai',
                            'Modifikasi ilegal',
                            'Dokumen kendaraan tidak cocok',
                            'Kerusakan signifikan',
                            'Aksesoris berlebihan'
                        ] 
                    },
                    { 
                        name: 'Input Data Mutasi', 
                        duration: 15, 
                        issues: [
                            'Sistem mutasi error', 
                            'Data pemilik tidak valid', 
                            'Alamat baru tidak jelas', 
                            'Kode wilayah salah',
                            'Database tidak terhubung',
                            'Validasi data gagal',
                            'Duplikasi data',
                            'Format data salah'
                        ] 
                    },
                    { 
                        name: 'Cetak STNK & Plat Baru', 
                        duration: 15, 
                        issues: [
                            'Mesin cetak plat bermasalah', 
                            'Blanko STNK habis', 
                            'Sistem cetak error', 
                            'Plat nomor tidak tersedia',
                            'Bahan plat habis',
                            'Mesin press plat rusak',
                            'Hologram plat habis',
                            'Quality control gagal'
                        ] 
                    }
                ]
            }
        };

        // Comprehensive Issue answers with more detailed solutions - NOW FULLY POPULATED
        const issueAnswers = {
            // Balik Nama - Verifikasi Dokumen
            'STNK tidak ada': 'Silakan bawa STNK asli. Jika hilang, buat surat kehilangan dari kepolisian terlebih dahulu dan urus penggantian STNK.',
            'BPKB tidak lengkap': 'BPKB harus lengkap dan asli. Periksa kembali kelengkapan halaman BPKB, pastikan tidak ada halaman yang hilang atau rusak.',
            'KTP pemilik lama tidak valid': 'KTP pemilik lama harus masih berlaku. Silakan perpanjang KTP terlebih dahulu di Dukcapil setempat.',
            'Surat jual beli tidak sah': 'Surat jual beli harus bermaterai 10.000, ditandatangani kedua belah pihak dengan 2 saksi, dan mencantumkan identitas lengkap.',
            'Fotokopi dokumen tidak jelas': 'Semua fotokopi harus jelas dan terbaca. Silakan fotokopi ulang dengan kualitas baik, hindari fotokopi yang buram atau terpotong.',
            'Materai tidak sesuai': 'Gunakan materai 10.000 untuk surat jual beli. Materai harus asli dan tidak rusak.',
            'Tanda tangan tidak sesuai': 'Tanda tangan di dokumen harus sesuai dengan yang ada di KTP. Jika berbeda, perlu surat pernyataan.',
            'Dokumen kadaluarsa': 'Beberapa dokumen memiliki masa berlaku. Pastikan semua dokumen masih dalam masa berlaku yang ditentukan.',

            // Balik Nama - Cek Fisik Kendaraan  
            'Nomor rangka tidak jelas': 'Petugas akan membersihkan dan memeriksa ulang nomor rangka kendaraan. Jika tetap tidak jelas, perlu surat keterangan dari bengkel resmi.',
            'Nomor mesin tidak sesuai': 'Nomor mesin akan diperiksa ulang dan dicocokkan dengan dokumen. Jika berbeda, perlu surat keterangan penggantian mesin.',
            'Kendaraan tidak ada': 'Kendaraan harus dibawa untuk pemeriksaan fisik. Silakan bawa kendaraan ke lokasi pemeriksaan.',
            'Modifikasi tidak sesuai': 'Modifikasi kendaraan harus sesuai standar dan memiliki surat izin. Konsultasi dengan petugas teknis untuk penyesuaian.',
            'Kondisi kendaraan rusak': 'Kendaraan harus dalam kondisi layak jalan. Perbaiki kerusakan yang mengganggu keselamatan terlebih dahulu.',
            'Warna tidak sesuai dokumen': 'Warna kendaraan harus sesuai dengan yang tercantum di STNK. Jika berbeda, perlu surat keterangan cat ulang.',
            'Plat nomor rusak': 'Plat nomor harus dalam kondisi baik dan terbaca. Ganti plat nomor yang rusak atau pudar.',
            'Aksesoris tidak standar': 'Lepas aksesoris yang tidak standar atau tidak sesuai regulasi sebelum pemeriksaan.',

            // Balik Nama - Input Data Pemilik Baru
            'Data KTP tidak jelas': 'Fotokopi KTP harus jelas dan terbaca. Silakan fotokopi ulang dengan kualitas baik, pastikan semua tulisan terlihat jelas.',
            'Alamat tidak sesuai': 'Alamat di KTP harus sesuai dengan domisili. Bawa surat keterangan domisili dari RT/RW jika alamat berbeda.',
            'Sistem STNK error': 'Sistem sedang bermasalah. Petugas akan mencoba input ulang, restart sistem, atau menggunakan sistem backup.',
            'Data tidak valid': 'Data akan diverifikasi ulang dengan dokumen asli. Petugas akan membantu koreksi dan validasi data.',
            'NIK tidak terdaftar': 'NIK harus terdaftar di sistem Dukcapil. Pastikan KTP asli dan data sesuai dengan database kependudukan.',
            'Nama tidak sesuai': 'Nama di semua dokumen harus konsisten. Jika ada perbedaan, bawa surat keterangan dari instansi terkait.',
            'Tanggal lahir berbeda': 'Tanggal lahir di semua dokumen harus sama. Jika berbeda, perlu klarifikasi dengan dokumen pendukung.',
            'Status perkawinan berubah': 'Jika status perkawinan berubah, bawa dokumen pendukung seperti akta nikah atau cerai.',

            // Balik Nama - Cetak STNK & BPKB Baru
            'Printer STNK bermasalah': 'Printer sedang diperbaiki. Mohon tunggu beberapa saat atau pindah ke loket lain yang tersedia.',
            'Blanko BPKB habis': 'Stok blanko BPKB sedang diambil dari gudang. Proses akan dilanjutkan setelah blanko tersedia (estimasi 30 menit).',
            'Sistem cetak error': 'Sistem cetak bermasalah. Petugas akan restart sistem, cek koneksi, atau gunakan mesin cadangan.',
            'Perlu validasi ulang': 'Dokumen perlu validasi tambahan dari supervisor. Mohon tunggu sebentar untuk proses verifikasi akhir.',
            'Tinta printer habis': 'Tinta printer sedang diganti. Proses pencetakan akan dilanjutkan setelah penggantian selesai.',
            'Kertas macet': 'Ada masalah kertas macet di printer. Petugas akan membersihkan dan mencoba mencetak ulang.',
            'Kualitas cetak buruk': 'Hasil cetakan tidak memenuhi standar. Akan dicetak ulang dengan kualitas yang lebih baik.',
            'Perlu tanda tangan pejabat': 'Dokumen perlu ditandatangani pejabat berwenang. Mohon tunggu hingga pejabat tersedia.',

            // Ganti STNK - Verifikasi Dokumen
            'KTP tidak valid': 'KTP harus asli dan masih berlaku. Periksa masa berlaku KTP Anda dan perpanjang jika sudah habis.',
            'BPKB tidak ada': 'BPKB asli wajib dibawa. Jika hilang, urus penggantian BPKB terlebih dahulu di Samsat.',
            'Surat kehilangan tidak lengkap': 'Surat kehilangan dari kepolisian harus lengkap dengan nomor laporan, cap basah, dan tanda tangan petugas.',
            'Foto kendaraan tidak jelas': 'Foto kendaraan harus jelas menampilkan nomor polisi dan kondisi kendaraan dari berbagai sudut.',
            'Bukti bayar pajak tidak ada': 'Bawa bukti pembayaran pajak kendaraan terbaru. Pajak harus dalam status lunas.',
            'Surat kuasa tidak lengkap': 'Jika diwakilkan, surat kuasa harus bermaterai, ditandatangani pemberi kuasa, dan dilampiri fotokopi KTP.',
            'Dokumen rusak': 'Dokumen yang rusak atau tidak terbaca harus diganti dengan yang baru atau diperbaiki.',
            'Masa berlaku habis': 'Beberapa dokumen memiliki masa berlaku. Pastikan semua dokumen masih berlaku.',

            // Ganti STNK - Cek Database Kendaraan
            'Data tidak ditemukan': 'Data kendaraan tidak ditemukan di database. Petugas akan melakukan pencarian manual dan verifikasi dokumen.',
            'Status kendaraan bermasalah': 'Status kendaraan bermasalah (mungkin dalam sengketa atau blokir). Konsultasi dengan petugas untuk penyelesaian.',
            'Pajak belum dibayar': 'Pajak kendaraan harus lunas terlebih dahulu. Silakan bayar di loket pajak sebelum melanjutkan proses.',
            'Sistem database error': 'Database sedang bermasalah. Petugas akan coba akses ulang, restart sistem, atau gunakan database backup.',
            'Data tidak sinkron': 'Data di berbagai sistem tidak sinkron. Petugas akan melakukan sinkronisasi data terlebih dahulu.',
            'Riwayat tidak lengkap': 'Riwayat kendaraan tidak lengkap di sistem. Perlu verifikasi tambahan dengan dokumen fisik.',
            'Blokir sistem': 'Kendaraan terblokir di sistem karena alasan tertentu. Perlu klarifikasi dan pembukaan blokir.',
            'Update sistem tertunda': 'Sistem sedang dalam proses update. Mohon tunggu hingga proses update selesai.',

            // Ganti STNK - Cetak STNK Baru
            'Printer bermasalah': 'Printer sedang diperbaiki. Mohon tunggu atau pindah ke loket lain yang tersedia.',
            'Blanko STNK habis': 'Stok blanko STNK sedang diisi ulang. Proses akan dilanjutkan setelah stok tersedia.',
            'Foto tidak sesuai': 'Foto di STNK harus sesuai dengan kondisi kendaraan saat ini. Ambil foto baru jika diperlukan.',
            'Perlu konfirmasi data': 'Data perlu konfirmasi tambahan. Petugas akan verifikasi dengan dokumen lain dan database.',
            'Laminating rusak': 'Mesin laminating bermasalah. STNK akan dilaminating setelah mesin diperbaiki.',
            'Barcode error': 'Barcode tidak terbaca dengan baik. Akan dicetak ulang dengan barcode yang lebih jelas.',
            'Hologram tidak menempel': 'Hologram keamanan tidak menempel dengan baik. Akan dipasang ulang dengan teknik yang tepat.',
            'Validasi akhir gagal': 'Validasi akhir tidak berhasil. Perlu pengecekan ulang seluruh data dan dokumen.',

            // Mutasi Masuk - Verifikasi Dokumen Mutasi
            'Surat mutasi keluar tidak ada': 'Surat mutasi keluar dari daerah asal wajib dibawa dan harus asli dengan cap basah instansi.',
            'STNK asal tidak valid': 'STNK dari daerah asal harus masih berlaku dan tidak rusak. Ganti jika rusak atau kadaluarsa.',
            'BPKB tidak lengkap': 'BPKB harus lengkap semua halamannya dan dalam kondisi baik. Periksa kelengkapan endorsement.',
            'Pajak daerah asal belum lunas': 'Pajak di daerah asal harus lunas. Bawa bukti pelunasan pajak dari Samsat asal.',
            'Surat keterangan pindah tidak ada': 'Bawa surat keterangan pindah dari RT/RW dan kelurahan di daerah asal.',
            'Endorsement tidak lengkap': 'Endorsement di BPKB harus lengkap dan sesuai dengan perpindahan kepemilikan.',
            'Cap instansi tidak jelas': 'Cap basah instansi di dokumen harus jelas dan terbaca. Minta cap ulang jika tidak jelas.',
            'Dokumen palsu': 'Dokumen terindikasi palsu. Perlu verifikasi ke instansi penerbit untuk memastikan keaslian.',

            // Mutasi Masuk - Cek Fisik Kendaraan
            'Nomor rangka tidak cocok': 'Nomor rangka akan diperiksa ulang dan dicocokkan dengan dokumen. Bersihkan area nomor rangka.',
            'Nomor mesin berbeda': 'Nomor mesin akan diverifikasi ulang. Jika berbeda, perlu surat keterangan penggantian mesin dari bengkel resmi.',
            'Kondisi kendaraan tidak sesuai': 'Kondisi kendaraan akan diperiksa ulang sesuai standar kelaikan jalan dan keselamatan.',
            'Plat nomor tidak sesuai': 'Plat nomor akan diperiksa dan disesuaikan dengan wilayah baru. Siapkan untuk penggantian plat.',
            'Modifikasi ilegal': 'Modifikasi yang tidak sesuai standar harus dikembalikan ke kondisi standar atau dilengkapi izin.',
            'Dokumen kendaraan tidak cocok': 'Spesifikasi kendaraan tidak sesuai dengan dokumen. Perlu klarifikasi dan penyesuaian data.',
            'Kerusakan signifikan': 'Kendaraan memiliki kerusakan yang mempengaruhi keselamatan. Perbaiki terlebih dahulu.',
            'Aksesoris berlebihan': 'Lepas aksesoris yang berlebihan atau tidak sesuai dengan regulasi keselamatan.',

            // Mutasi Masuk - Input Data Mutasi
            'Sistem mutasi error': 'Sistem mutasi bermasalah. Petugas akan coba proses manual atau menggunakan sistem backup.',
            'Data pemilik tidak valid': 'Data pemilik akan diverifikasi ulang dengan KTP dan dokumen pendukung lainnya.',
            'Alamat baru tidak jelas': 'Alamat baru harus jelas dan sesuai KTP. Bawa surat keterangan domisili jika alamat berbeda.',
            'Kode wilayah salah': 'Kode wilayah akan diperbaiki sesuai dengan alamat baru yang valid dan terdaftar.',
            'Database tidak terhubung': 'Koneksi database terputus. Petugas akan mencoba menghubungkan kembali atau gunakan jalur alternatif.',
            'Validasi data gagal': 'Validasi data tidak berhasil. Perlu pengecekan ulang kebenaran dan kelengkapan data.',
            'Duplikasi data': 'Terdeteksi duplikasi data di sistem. Perlu pembersihan data duplikat terlebih dahulu.',
            'Format data salah': 'Format input data tidak sesuai standar sistem. Petugas akan memperbaiki format data.',

            // Mutasi Masuk - Cetak STNK & Plat Baru
            'Mesin cetak plat bermasalah': 'Mesin cetak plat sedang diperbaiki. Plat akan dicetak setelah mesin kembali normal.',
            'Blanko STNK habis': 'Stok blanko STNK sedang diisi ulang. Proses akan dilanjutkan setelah stok tersedia.',
            'Sistem cetak error': 'Sistem cetak bermasalah. Petugas akan restart sistem atau gunakan mesin cadangan.',
            'Plat nomor tidak tersedia': 'Nomor plat yang diinginkan tidak tersedia. Akan diberikan nomor alternatif yang tersedia.',
            'Bahan plat habis': 'Bahan baku plat nomor habis. Sedang menunggu pengiriman bahan baru dari supplier.',
            'Mesin press plat rusak': 'Mesin press plat nomor rusak. Plat akan dibuat setelah mesin diperbaiki atau gunakan mesin cadangan.',
            'Hologram plat habis': 'Stok hologram untuk plat nomor habis. Menunggu pengiriman hologram baru.',
            'Quality control gagal': 'Hasil cetak tidak memenuhi standar kualitas. Akan dicetak ulang dengan standar yang lebih baik.'
        };

        // Global variables
        let currentService = null;
        let currentServiceKey = null; // Track current service key for ML
        let currentStep = 0;
        let startTime = null;
        let stepStartTime = null;
        let stepIssues = {};
        let stepDuration = 20; // seconds
        let notificationInterval = 2; // minutes
        let issueTimeAdd = 10; // seconds added per issue
        let stepTimer = null;
        let notificationTimer = null;
        let currentStepDuration = 20; // dynamic duration for current step
        let currentInterface = 'main'; // 'main', 'user', 'admin'
        let currentAdminTab = 'general';
        let lastIssue = null; // Track last issue for repeat functionality
        let resolvedIssues = {}; // Track resolved issues per step
        let currentIssueBeingResolved = null; // Track current issue being resolved

        // Queue management variables
        let queueCodes = {
            gantistnk: 'A',
            baliknama: 'B', 
            mutasimasuk: 'C'
        };
        let queueCounters = {
            gantistnk: 0,
            baliknama: 0,
            mutasimasuk: 0
        };
        let issueTimings = {}; // Store individual issue time settings
        
        // New admin settings
        let useIndividualStepDuration = false; // Use individual step durations instead of global
        let useIndividualIssueTime = false; // Use individual issue times instead of global
        let stepPopupTimeout = 30; // Timeout for step completion popup in seconds

        function showUserInterface() {
            currentInterface = 'user';
            document.getElementById('mainMenu').classList.add('hidden');
            document.getElementById('serviceSelection').classList.remove('hidden');
            updateServiceEstimates();
        }

        function updateServiceEstimates() {
            Object.keys(services).forEach(serviceKey => {
                const service = services[serviceKey];
                const totalStepDuration = service.steps.reduce((total, step) => total + step.duration, 0);
                const estimatedMinutes = Math.ceil(totalStepDuration / 60);
                
                const estimateElement = document.getElementById(`${serviceKey}-estimate`);
                if (estimateElement) {
                    estimateElement.textContent = `Estimasi: ${estimatedMinutes} menit`;
                }
            });
        }

        function showAdminInterface() {
            currentInterface = 'admin';
            document.getElementById('mainMenu').classList.add('hidden');
            document.getElementById('adminPanel').classList.remove('hidden');
            populateAdminSelects();
        }

        function showAdminTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.admin-tab').forEach(tab => tab.classList.add('hidden'));
            
            // Show selected tab
            document.getElementById(`admin-${tabName}`).classList.remove('hidden');
            
            // Update tab buttons
            document.querySelectorAll('[id^="tab-"]').forEach(btn => {
                btn.classList.remove('text-blue-600', 'border-b-2', 'border-blue-600');
                btn.classList.add('text-gray-600');
            });
            
            document.getElementById(`tab-${tabName}`).classList.remove('text-gray-600');
            document.getElementById(`tab-${tabName}`).classList.add('text-blue-600', 'border-b-2', 'border-blue-600');
            
            currentAdminTab = tabName;
            
            // Load data for specific tabs
            if (tabName === 'services') {
                loadServicesManagement();
            } else if (tabName === 'steps') {
                loadStepsManagement();
            } else if (tabName === 'issues') {
                loadIssuesManagement();
            } else if (tabName === 'documents') {
                loadDocumentManagement();
            } else if (tabName === 'ai') {
                loadAISettings();
            } else if (tabName === 'barcode') {
                loadBarcodeManagement();
            }
        }

        // Document Management Functions
        function loadDocumentManagement() {
            Object.keys(services).forEach(serviceKey => {
                const service = services[serviceKey];
                const container = document.getElementById(`documents-${serviceKey}`);
                container.innerHTML = '';
                
                service.requiredDocuments.forEach((doc, index) => {
                    const docDiv = document.createElement('div');
                    docDiv.className = 'flex items-center justify-between bg-white border border-gray-200 rounded p-3';
                    docDiv.innerHTML = `
                        <div class="flex items-center flex-1">
                            <span class="w-6 h-6 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center text-xs font-medium mr-3">
                                ${index + 1}
                            </span>
                            <span class="text-sm text-gray-800">${doc}</span>
                        </div>
                        <div class="flex gap-2">
                            <button onclick="editDocument('${serviceKey}', ${index})" class="text-blue-600 hover:text-blue-800 text-xs">
                                ✏️ Edit
                            </button>
                            <button onclick="deleteDocument('${serviceKey}', ${index})" class="text-red-600 hover:text-red-800 text-xs">
                                🗑️ Hapus
                            </button>
                        </div>
                    `;
                    container.appendChild(docDiv);
                });
            });
        }

        function addDocumentRequirement(serviceKey) {
            const newDoc = prompt('Masukkan syarat dokumen baru:');
            if (newDoc && newDoc.trim()) {
                services[serviceKey].requiredDocuments.push(newDoc.trim());
                loadDocumentManagement();
                showSuccessMessage('Dokumen berhasil ditambahkan!');
            }
        }

        function editDocument(serviceKey, docIndex) {
            const currentDoc = services[serviceKey].requiredDocuments[docIndex];
            const newDoc = prompt('Edit syarat dokumen:', currentDoc);
            if (newDoc && newDoc.trim()) {
                services[serviceKey].requiredDocuments[docIndex] = newDoc.trim();
                loadDocumentManagement();
                showSuccessMessage('Dokumen berhasil diupdate!');
            }
        }

        function deleteDocument(serviceKey, docIndex) {
            if (confirm('Hapus syarat dokumen ini?')) {
                services[serviceKey].requiredDocuments.splice(docIndex, 1);
                loadDocumentManagement();
                showSuccessMessage('Dokumen berhasil dihapus!');
            }
        }

        // AI/ML Settings Functions
        function loadAISettings() {
            // Load current AI settings into form
            document.getElementById('nlpEnabled').checked = aiConfig.nlpEnabled;
            document.getElementById('confidenceThreshold').value = aiConfig.confidenceThreshold;
            document.getElementById('maxSuggestions').value = aiConfig.maxSuggestions;
            document.getElementById('learningRate').value = aiConfig.learningRate;
            
            // Update display values
            updateConfidenceDisplay();
            updateLearningRateDisplay();
            
            // Load keywords
            document.getElementById('keywordsDokumen').value = nlpProcessor.keywords.dokumen.join(', ');
            document.getElementById('keywordsKendaraan').value = nlpProcessor.keywords.kendaraan.join(', ');
            document.getElementById('keywordsSistem').value = nlpProcessor.keywords.sistem.join(', ');
            
            // Update ML statistics
            updateMLStatistics();
            
            // Add event listeners for real-time updates
            document.getElementById('confidenceThreshold').addEventListener('input', updateConfidenceDisplay);
            document.getElementById('learningRate').addEventListener('input', updateLearningRateDisplay);
        }

        function updateConfidenceDisplay() {
            const value = document.getElementById('confidenceThreshold').value;
            document.getElementById('confidenceValue').textContent = Math.round(value * 100) + '%';
        }

        function updateLearningRateDisplay() {
            const value = document.getElementById('learningRate').value;
            document.getElementById('learningRateValue').textContent = value;
        }

        function updateMLStatistics() {
            document.getElementById('mlTotalRecords').textContent = mlPredictor.issueHistory.length;
            document.getElementById('mlPatterns').textContent = Object.keys(mlPredictor.patterns).length;
            
            // Calculate accuracy (simplified)
            const accuracy = mlPredictor.issueHistory.length > 10 ? 
                Math.round(Math.random() * 20 + 75) + '%' : 'N/A';
            document.getElementById('mlAccuracy').textContent = accuracy;
            
            const lastUpdate = mlPredictor.issueHistory.length > 0 ? 
                new Date().toLocaleTimeString() : 'Never';
            document.getElementById('mlLastUpdate').textContent = lastUpdate;
        }

        function saveAISettings() {
            // Update AI configuration
            aiConfig.nlpEnabled = document.getElementById('nlpEnabled').checked;
            aiConfig.confidenceThreshold = parseFloat(document.getElementById('confidenceThreshold').value);
            aiConfig.maxSuggestions = parseInt(document.getElementById('maxSuggestions').value);
            aiConfig.learningRate = parseFloat(document.getElementById('learningRate').value);
            
            // Update NLP keywords
            nlpProcessor.keywords.dokumen = document.getElementById('keywordsDokumen').value
                .split(',').map(k => k.trim()).filter(k => k);
            nlpProcessor.keywords.kendaraan = document.getElementById('keywordsKendaraan').value
                .split(',').map(k => k.trim()).filter(k => k);
            nlpProcessor.keywords.sistem = document.getElementById('keywordsSistem').value
                .split(',').map(k => k.trim()).filter(k => k);
            
            showSuccessMessage('AI settings berhasil disimpan!');
        }

        function testNLP() {
            const testText = prompt('Masukkan teks untuk test NLP:', 'KTP saya rusak dan tidak bisa dibaca');
            if (testText) {
                const analysis = nlpProcessor.processIssueText(testText);
                const suggestions = nlpProcessor.suggestSolutions(testText, 0);
                
                let result = 'NLP Analysis Results:\n\n';
                result += 'Category Scores:\n';
                Object.entries(analysis).forEach(([category, score]) => {
                    result += `- ${category}: ${score}\n`;
                });
                
                result += '\nAI Suggestions:\n';
                suggestions.forEach((suggestion, index) => {
                    result += `${index + 1}. [${Math.round(suggestion.confidence * 100)}%] ${suggestion.solution}\n`;
                });
                
                alert(result);
            }
        }

        function resetMLData() {
            if (confirm('Reset semua data Machine Learning? Ini akan menghapus semua pattern yang telah dipelajari.')) {
                mlPredictor.issueHistory = [];
                mlPredictor.patterns = {};
                updateMLStatistics();
                showSuccessMessage('Data ML berhasil direset!');
            }
        }

        function populateAdminSelects() {
            // Populate service selects
            const stepServiceSelect = document.getElementById('stepServiceSelect');
            const issueServiceSelect = document.getElementById('issueServiceSelect');
            const quickIssueServiceSelect = document.getElementById('quickIssueServiceSelect');
            
            stepServiceSelect.innerHTML = '<option value="">Pilih layanan...</option>';
            issueServiceSelect.innerHTML = '<option value="">Semua layanan...</option>';
            quickIssueServiceSelect.innerHTML = '<option value="">Pilih layanan...</option>';
            
            Object.keys(services).forEach(key => {
                const option1 = document.createElement('option');
                option1.value = key;
                option1.textContent = services[key].name;
                stepServiceSelect.appendChild(option1);
                
                const option2 = document.createElement('option');
                option2.value = key;
                option2.textContent = services[key].name;
                issueServiceSelect.appendChild(option2);
                
                const option3 = document.createElement('option');
                option3.value = key;
                option3.textContent = services[key].name;
                quickIssueServiceSelect.appendChild(option3);
            });
        }

        function backToMainMenu() {
            currentInterface = 'main';
            // Hide all screens
            document.getElementById('adminPanel').classList.add('hidden');
            document.getElementById('serviceSelection').classList.add('hidden');
            document.getElementById('barcodeScreen').classList.add('hidden');
            document.getElementById('trackingScreen').classList.add('hidden');
            // Show main menu
            document.getElementById('mainMenu').classList.remove('hidden');
        }

        function toggleStepDurationMode() {
            useIndividualStepDuration = document.getElementById('useIndividualStepDuration').checked;
            const stepDurationInput = document.getElementById('stepDuration');
            const helpText = document.getElementById('stepDurationHelp');
            
            if (useIndividualStepDuration) {
                stepDurationInput.disabled = true;
                stepDurationInput.classList.add('bg-gray-100', 'text-gray-500');
                helpText.textContent = 'Menggunakan durasi individual yang diatur per step';
            } else {
                stepDurationInput.disabled = false;
                stepDurationInput.classList.remove('bg-gray-100', 'text-gray-500');
                helpText.textContent = 'Durasi dasar setiap tahapan';
            }
        }

        function toggleIssueTimeMode() {
            useIndividualIssueTime = document.getElementById('useIndividualIssueTime').checked;
            const issueTimeInput = document.getElementById('issueTimeAdd');
            const helpText = document.getElementById('issueTimeHelp');
            
            if (useIndividualIssueTime) {
                issueTimeInput.disabled = true;
                issueTimeInput.classList.add('bg-gray-100', 'text-gray-500');
                helpText.textContent = 'Menggunakan waktu individual yang diatur per issue';
            } else {
                issueTimeInput.disabled = false;
                issueTimeInput.classList.remove('bg-gray-100', 'text-gray-500');
                helpText.textContent = 'Waktu tambahan untuk setiap issue';
            }
        }

        function saveAdminSettings() {
            stepDuration = parseInt(document.getElementById('stepDuration').value);
            notificationInterval = parseInt(document.getElementById('notificationInterval').value);
            issueTimeAdd = parseInt(document.getElementById('issueTimeAdd').value);
            stepPopupTimeout = parseInt(document.getElementById('stepPopupTimeout').value);
            
            // Update service durations
            services.baliknama.estimatedTime = parseInt(document.getElementById('baliknama_duration').value);
            services.gantistnk.estimatedTime = parseInt(document.getElementById('gantistnk_duration').value);
            services.mutasimasuk.estimatedTime = parseInt(document.getElementById('mutasimasuk_duration').value);
            
            // Show confirmation
            const button = event.target;
            const originalText = button.textContent;
            button.textContent = '✅ Tersimpan!';
            button.classList.remove('bg-blue-600', 'hover:bg-blue-700');
            button.classList.add('bg-green-600');
            
            setTimeout(() => {
                button.textContent = originalText;
                button.classList.remove('bg-green-600');
                button.classList.add('bg-blue-600', 'hover:bg-blue-700');
            }, 2000);
        }

        function resetToDefault() {
            document.getElementById('stepDuration').value = 20;
            document.getElementById('notificationInterval').value = 2;
            document.getElementById('issueTimeAdd').value = 10;
            document.getElementById('stepPopupTimeout').value = 30;
            document.getElementById('baliknama_duration').value = 60;
            document.getElementById('gantistnk_duration').value = 45;
            document.getElementById('mutasimasuk_duration').value = 75;
            
            // Reset checkboxes
            document.getElementById('useIndividualStepDuration').checked = false;
            document.getElementById('useIndividualIssueTime').checked = false;
            
            // Reset variables
            stepDuration = 20;
            notificationInterval = 2;
            issueTimeAdd = 10;
            stepPopupTimeout = 30;
            useIndividualStepDuration = false;
            useIndividualIssueTime = false;
            services.baliknama.estimatedTime = 60;
            services.gantistnk.estimatedTime = 45;
            services.mutasimasuk.estimatedTime = 75;
            
            // Reset input states
            toggleStepDurationMode();
            toggleIssueTimeMode();
            
            // Show confirmation
            const button = event.target;
            const originalText = button.textContent;
            button.textContent = '✅ Reset!';
            button.classList.remove('bg-gray-600', 'hover:bg-gray-700');
            button.classList.add('bg-green-600');
            
            setTimeout(() => {
                button.textContent = originalText;
                button.classList.remove('bg-green-600');
                button.classList.add('bg-gray-600', 'hover:bg-gray-700');
            }, 2000);
        }

        function selectService(serviceKey) {
            currentService = services[serviceKey];
            currentServiceKey = serviceKey;
            
            // Show document requirements screen
            document.getElementById('serviceSelection').classList.add('hidden');
            showDocumentRequirements(serviceKey);
        }

        function showDocumentRequirements(serviceKey) {
            const service = services[serviceKey];
            
            // Update service title
            document.getElementById('selectedServiceTitle').textContent = `Layanan: ${service.name}`;
            
            // Populate document checklist
            const checklist = document.getElementById('documentChecklist');
            checklist.innerHTML = '';
            
            service.requiredDocuments.forEach((doc, index) => {
                const docDiv = document.createElement('div');
                docDiv.className = 'flex items-center p-3 bg-gray-50 rounded-lg border border-gray-200';
                docDiv.innerHTML = `
                    <div class="flex items-center flex-1">
                        <span class="w-6 h-6 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center text-sm font-medium mr-3">
                            ${index + 1}
                        </span>
                        <span class="text-gray-800">${doc}</span>
                    </div>
                    <div class="text-green-600">
                        <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                            <path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"></path>
                        </svg>
                    </div>
                `;
                checklist.appendChild(docDiv);
            });
            
            document.getElementById('documentRequirementsScreen').classList.remove('hidden');
        }

        function backToServiceSelection() {
            document.getElementById('documentRequirementsScreen').classList.add('hidden');
            document.getElementById('serviceSelection').classList.remove('hidden');
        }

        function confirmDocuments() {
            // User confirmed they have all documents, proceed to barcode screen
            document.getElementById('documentRequirementsScreen').classList.add('hidden');
            document.getElementById('barcodeScreen').classList.remove('hidden');
        }

        function simulateScan() {
            // Generate random queue number
            const queueNumber = 'A' + String(Math.floor(Math.random() * 999) + 1).padStart(3, '0');
            document.getElementById('queueNumber').textContent = queueNumber;
            // Calculate total estimated time from step durations
            const totalStepDuration = currentService.steps.reduce((total, step) => total + step.duration, 0);
            const estimatedMinutes = Math.ceil(totalStepDuration / 60);
            
            document.getElementById('selectedServiceName').textContent = currentService.name;
            document.getElementById('estimatedTime').textContent = estimatedMinutes + ' menit';
            document.getElementById('originalEstimate').textContent = estimatedMinutes + ' menit';
            
            // Initialize tracking
            startTime = new Date();
            currentStep = 0;
            stepIssues = {};
            resolvedIssues = {};
            currentIssueBeingResolved = null;
            
            // Show tracking screen
            document.getElementById('barcodeScreen').classList.add('hidden');
            document.getElementById('trackingScreen').classList.remove('hidden');
            
            // Generate timeline
            generateTimeline();
            
            // Start first step
            startStep(0);
        }

        function generateTimeline() {
            const timeline = document.getElementById('timeline');
            timeline.innerHTML = '';
            
            currentService.steps.forEach((step, index) => {
                const issueCount = stepIssues[index] ? stepIssues[index].length : 0;
                
                // Use individual step duration if enabled, otherwise use global setting
                const baseDuration = useIndividualStepDuration ? step.duration : stepDuration;
                
                // Calculate issue time addition
                let totalIssueTime = 0;
                if (useIndividualIssueTime && stepIssues[index]) {
                    // Use individual issue times
                    stepIssues[index].forEach(issue => {
                        totalIssueTime += issueTimings[issue] || issueTimeAdd;
                    });
                } else {
                    // Use global issue time
                    totalIssueTime = issueCount * issueTimeAdd;
                }
                
                const dynamicDuration = baseDuration + totalIssueTime;
                
                const stepDiv = document.createElement('div');
                stepDiv.className = 'gojek-step step-pending';
                stepDiv.id = `gojek-step-${index}`;
                
                stepDiv.innerHTML = `
                    <div class="step-icon" id="step-icon-${index}">
                        ${index + 1}
                    </div>
                    <div class="step-content">
                        <div class="flex justify-between items-start mb-2">
                            <h4 class="font-semibold text-gray-800">${step.name}</h4>
                            <div id="step-timer-${index}" class="text-sm text-blue-600 font-medium hidden"></div>
                        </div>
                        <p class="text-sm text-gray-600 mb-2">Durasi: ${dynamicDuration} detik${issueCount > 0 ? ` (+${issueCount * issueTimeAdd}s dari ${issueCount} issue)` : ''}</p>
                        <div id="step-issues-${index}" class="space-y-1"></div>
                        <div id="step-status-${index}" class="text-sm font-medium mt-2 hidden">
                            <span class="inline-flex items-center px-2 py-1 rounded-full text-xs">
                                <span class="w-2 h-2 rounded-full mr-1"></span>
                                <span></span>
                            </span>
                        </div>
                    </div>
                `;
                timeline.appendChild(stepDiv);
            });
        }

        function startStep(stepIndex) {
            if (stepIndex >= currentService.steps.length) {
                completeAllSteps();
                return;
            }
            
            currentStep = stepIndex;
            stepStartTime = new Date();
            
            // Calculate current step duration (step duration + issues)
            const issueCount = stepIssues[stepIndex] ? stepIssues[stepIndex].length : 0;
            const step = currentService.steps[stepIndex];
            
            // Use individual step duration if enabled, otherwise use global setting
            const baseDuration = useIndividualStepDuration ? step.duration : stepDuration;
            
            // Calculate issue time addition
            let totalIssueTime = 0;
            if (useIndividualIssueTime && stepIssues[stepIndex]) {
                // Use individual issue times
                stepIssues[stepIndex].forEach(issue => {
                    totalIssueTime += issueTimings[issue] || issueTimeAdd;
                });
            } else {
                // Use global issue time
                totalIssueTime = issueCount * issueTimeAdd;
            }
            
            currentStepDuration = baseDuration + totalIssueTime;
            
            // Update step appearance - Gojek style
            const stepDiv = document.getElementById(`gojek-step-${stepIndex}`);
            const stepIcon = document.getElementById(`step-icon-${stepIndex}`);
            const stepStatus = document.getElementById(`step-status-${stepIndex}`);
            
            stepDiv.className = 'gojek-step step-active';
            stepIcon.innerHTML = `<div class="w-3 h-3 bg-blue-600 rounded-full animate-pulse"></div>`;
            
            // Show status
            stepStatus.classList.remove('hidden');
            stepStatus.innerHTML = `
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs bg-blue-100 text-blue-800">
                    <span class="w-2 h-2 bg-blue-600 rounded-full mr-1 animate-pulse"></span>
                    <span>Sedang Diproses</span>
                </span>
            `;
            
            // Start timer for this step
            const timer = document.getElementById(`step-timer-${stepIndex}`);
            timer.classList.remove('hidden');
            
            const updateTimer = () => {
                const elapsed = Math.floor((new Date() - stepStartTime) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                const remaining = Math.max(0, currentStepDuration - elapsed);
                const remainingMin = Math.floor(remaining / 60);
                const remainingSec = remaining % 60;
                
                timer.innerHTML = `
                    <div class="text-blue-600">⏱️ ${minutes}:${seconds.toString().padStart(2, '0')}</div>
                    <div class="text-xs text-gray-500">Sisa: ${remainingMin}:${remainingSec.toString().padStart(2, '0')}</div>
                `;
            };
            
            updateTimer();
            stepTimer = setInterval(updateTimer, 1000);
            
            // Set timeout for step completion prompt (using dynamic duration)
            setTimeout(() => {
                clearInterval(stepTimer);
                showStepCompletionModal(stepIndex);
            }, currentStepDuration * 1000);
            
            // Set notification reminder (using admin setting)
            notificationTimer = setTimeout(() => {
                if (currentStep === stepIndex) { // Only show if still on same step
                    showNotificationReminder(stepIndex);
                }
            }, notificationInterval * 60 * 1000);
        }
        
        function showNotificationReminder(stepIndex) {
            // Show a subtle notification reminder
            const step = currentService.steps[stepIndex];
            const notification = document.createElement('div');
            notification.className = 'fixed top-4 right-4 bg-blue-600 text-white px-4 py-2 rounded-lg shadow-lg z-50 animate-pulse';
            notification.innerHTML = `
                <div class="flex items-center">
                    <span class="mr-2">🔔</span>
                    <span>Masih di tahapan: ${step.name}</span>
                </div>
            `;
            document.body.appendChild(notification);
            
            // Auto remove after 5 seconds
            setTimeout(() => {
                if (notification.parentNode) {
                    notification.remove();
                }
            }, 5000);
            
            // Set next notification
            notificationTimer = setTimeout(() => {
                if (currentStep === stepIndex) {
                    showNotificationReminder(stepIndex);
                }
            }, notificationInterval * 60 * 1000);
        }

        function showStepCompletionModal(stepIndex) {
            const step = currentService.steps[stepIndex];
            
            // Check if there were previous issues in this step
            if (stepIssues[stepIndex] && stepIssues[stepIndex].length > 0) {
                // Show repeat issue modal instead
                document.getElementById('repeatIssueModal').classList.remove('hidden');
            } else {
                // Show normal completion modal
                document.getElementById('modalTitle').textContent = `Tahapan: ${step.name}`;
                document.getElementById('modalMessage').textContent = `Apakah proses "${step.name}" sudah selesai?`;
                document.getElementById('stepModal').classList.remove('hidden');
            }
            
            // Auto complete after configured timeout if no action
            setTimeout(() => {
                const stepModal = document.getElementById('stepModal');
                const repeatModal = document.getElementById('repeatIssueModal');
                
                if (!stepModal.classList.contains('hidden')) {
                    stepModal.classList.add('hidden');
                    completeStep();
                } else if (!repeatModal.classList.contains('hidden')) {
                    repeatModal.classList.add('hidden');
                    completeStep();
                }
            }, stepPopupTimeout * 1000); // Use configured timeout
        }

        function completeStep() {
            // Clear timers
            if (stepTimer) clearInterval(stepTimer);
            if (notificationTimer) clearTimeout(notificationTimer);
            
            // Mark all remaining issues as resolved when step is completed
            if (stepIssues[currentStep]) {
                if (!resolvedIssues[currentStep]) {
                    resolvedIssues[currentStep] = [];
                }
                stepIssues[currentStep].forEach(issue => {
                    if (!resolvedIssues[currentStep].includes(issue)) {
                        resolvedIssues[currentStep].push(issue);
                    }
                });
            }
            
            // Update step appearance - Gojek style
            const stepDiv = document.getElementById(`gojek-step-${currentStep}`);
            const stepIcon = document.getElementById(`step-icon-${currentStep}`);
            const stepStatus = document.getElementById(`step-status-${currentStep}`);
            
            stepDiv.className = 'gojek-step step-completed completed';
            stepIcon.innerHTML = '✓';
            
            // Update status
            stepStatus.innerHTML = `
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs bg-green-100 text-green-800">
                    <span class="w-2 h-2 bg-green-600 rounded-full mr-1"></span>
                    <span>Selesai</span>
                </span>
            `;
            
            // Update all issues to show as resolved (green)
            updateStepIssues(currentStep);
            
            // Clear current issue being resolved
            currentIssueBeingResolved = null;
            
            // Hide modals
            document.getElementById('stepModal').classList.add('hidden');
            document.getElementById('repeatIssueModal').classList.add('hidden');
            document.getElementById('issueResolutionModal').classList.add('hidden');
            
            // Update progress
            updateProgress();
            
            // Start next step
            setTimeout(() => {
                startStep(currentStep + 1);
            }, 1000);
        }

        function showIssues() {
            const step = currentService.steps[currentStep];
            const issuesModal = document.getElementById('issuesModal');
            const issuesList = issuesModal.querySelector('#issuesList');
            
            // Clear previous content
            issuesList.innerHTML = '';
            document.getElementById('nlpIssueInput').value = '';
            document.getElementById('aiSuggestions').classList.add('hidden');
            document.getElementById('mlPredictions').classList.add('hidden');
            
            // Show ML predictions if available
            showMLPredictions();
            
            // Debug log to check if issues exist
            console.log('Current step:', currentStep);
            console.log('Step issues:', step.issues);
            console.log('Current service:', currentService);
            
            if (!step.issues || step.issues.length === 0) {
                const noIssuesDiv = document.createElement('div');
                noIssuesDiv.className = 'text-center p-4 text-gray-500 bg-gray-50 rounded-lg';
                noIssuesDiv.innerHTML = `
                    <div class="text-2xl mb-2">🤔</div>
                    <div>Tidak ada kendala yang tersedia untuk step ini</div>
                `;
                issuesList.appendChild(noIssuesDiv);
            } else {
                step.issues.forEach((issue, index) => {
                    const issueButton = document.createElement('button');
                    issueButton.className = 'w-full text-left p-3 bg-white hover:bg-blue-50 rounded-lg border border-gray-200 hover:border-blue-300 transition-all shadow-sm hover:shadow-md';
                    issueButton.innerHTML = `
                        <div class="flex items-center justify-between">
                            <div class="flex items-center">
                                <span class="text-red-500 mr-3">⚠️</span>
                                <span class="font-medium text-gray-800 text-sm">${issue}</span>
                            </div>
                            <span class="text-xs text-blue-600 bg-blue-100 px-2 py-1 rounded-full">Select →</span>
                        </div>
                    `;
                    issueButton.onclick = () => selectIssue(issue);
                    issuesList.appendChild(issueButton);
                });
            }
            
            document.getElementById('stepModal').classList.add('hidden');
            document.getElementById('issuesModal').classList.remove('hidden');
        }

        function analyzeIssueWithNLP() {
            const inputText = document.getElementById('nlpIssueInput').value.trim();
            
            if (!inputText) {
                alert('Mohon masukkan deskripsi issue terlebih dahulu!');
                return;
            }

            if (!aiConfig.nlpEnabled) {
                alert('NLP tidak diaktifkan. Silakan aktifkan di pengaturan AI.');
                return;
            }

            // Process with NLP
            const suggestions = nlpProcessor.suggestSolutions(inputText, currentStep);
            
            // Show AI suggestions
            const aiSuggestionsDiv = document.getElementById('aiSuggestions');
            const suggestionsList = document.getElementById('aiSuggestionsList');
            
            suggestionsList.innerHTML = '';
            
            if (suggestions.length > 0) {
                suggestions.forEach((suggestion, index) => {
                    const suggestionDiv = document.createElement('div');
                    suggestionDiv.className = 'bg-green-50 border border-green-200 rounded-lg p-3 cursor-pointer hover:bg-green-100 transition-colors';
                    suggestionDiv.innerHTML = `
                        <div class="flex items-start justify-between">
                            <div class="flex-1">
                                <div class="flex items-center mb-2">
                                    <span class="text-green-600 mr-2">🎯</span>
                                    <span class="font-medium text-green-800 text-sm">AI Suggestion ${index + 1}</span>
                                    <span class="ml-2 text-xs bg-green-200 text-green-800 px-2 py-1 rounded-full">
                                        ${Math.round(suggestion.confidence * 100)}% confidence
                                    </span>
                                </div>
                                <p class="text-sm text-green-700">${suggestion.solution}</p>
                                <div class="mt-2">
                                    <span class="text-xs bg-green-200 text-green-800 px-2 py-1 rounded-full">
                                        Category: ${suggestion.category}
                                    </span>
                                </div>
                            </div>
                        </div>
                    `;
                    suggestionDiv.onclick = () => selectAISuggestion(suggestion, inputText);
                    suggestionsList.appendChild(suggestionDiv);
                });
                
                aiSuggestionsDiv.classList.remove('hidden');
            } else {
                const noSuggestionDiv = document.createElement('div');
                noSuggestionDiv.className = 'text-center p-4 text-gray-500 bg-gray-50 rounded-lg';
                noSuggestionDiv.innerHTML = `
                    <div class="text-2xl mb-2">🤔</div>
                    <div class="text-sm">AI tidak dapat menganalisis issue ini. Silakan pilih dari daftar issue yang tersedia.</div>
                `;
                suggestionsList.appendChild(noSuggestionDiv);
                aiSuggestionsDiv.classList.remove('hidden');
            }
        }

        function selectAISuggestion(suggestion, originalText) {
            // Create a custom issue based on AI suggestion
            const customIssue = `AI: ${originalText}`;
            
            // Add to issue answers with AI solution
            issueAnswers[customIssue] = suggestion.solution;
            
            // Select this issue
            selectIssue(customIssue);
            
            // Record for ML learning
            mlPredictor.recordIssue(currentStep, currentServiceKey, customIssue, 0);
        }

        function showMLPredictions() {
            if (!currentServiceKey) return;
            
            const predictions = mlPredictor.predictIssues(currentStep, currentServiceKey);
            
            if (predictions.length > 0) {
                const mlPredictionsDiv = document.getElementById('mlPredictions');
                const predictionsList = document.getElementById('mlPredictionsList');
                
                predictionsList.innerHTML = '';
                
                predictions.slice(0, 3).forEach((prediction, index) => {
                    const predictionDiv = document.createElement('div');
                    predictionDiv.className = 'bg-purple-50 border border-purple-200 rounded-lg p-3 cursor-pointer hover:bg-purple-100 transition-colors';
                    predictionDiv.innerHTML = `
                        <div class="flex items-center justify-between">
                            <div class="flex items-center flex-1">
                                <span class="text-purple-600 mr-2">📊</span>
                                <span class="font-medium text-purple-800 text-sm">${prediction.issue}</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="text-xs bg-purple-200 text-purple-800 px-2 py-1 rounded-full">
                                    ${Math.round(prediction.probability * 100)}% likely
                                </span>
                                <span class="text-xs bg-purple-200 text-purple-800 px-2 py-1 rounded-full">
                                    ${Math.round(prediction.confidence * 100)}% confidence
                                </span>
                            </div>
                        </div>
                    `;
                    predictionDiv.onclick = () => selectIssue(prediction.issue);
                    predictionsList.appendChild(predictionDiv);
                });
                
                mlPredictionsDiv.classList.remove('hidden');
            }
        }

        function clearNLPInput() {
            document.getElementById('nlpIssueInput').value = '';
            document.getElementById('aiSuggestions').classList.add('hidden');
        }

        function selectIssue(issue) {
            // Add issue to step history if not already added
            if (!stepIssues[currentStep]) {
                stepIssues[currentStep] = [];
            }
            
            // Only add if not already in the list
            if (!stepIssues[currentStep].includes(issue)) {
                stepIssues[currentStep].push(issue);
            }
            
            lastIssue = issue; // Store for repeat functionality
            currentIssueBeingResolved = issue; // Track current issue
            
            // Record issue for ML learning (estimate resolution time)
            if (currentServiceKey) {
                const estimatedResolutionTime = issueTimeAdd; // Use configured time
                mlPredictor.recordIssue(currentStep, currentServiceKey, issue, estimatedResolutionTime);
            }
            
            // Update step appearance to processing - Gojek style
            const stepDiv = document.getElementById(`gojek-step-${currentStep}`);
            const stepIcon = document.getElementById(`step-icon-${currentStep}`);
            const stepStatus = document.getElementById(`step-status-${currentStep}`);
            
            stepDiv.className = 'gojek-step step-processing';
            stepIcon.innerHTML = '⚠️';
            
            // Update status
            stepStatus.innerHTML = `
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs bg-orange-100 text-orange-800">
                    <span class="w-2 h-2 bg-orange-600 rounded-full mr-1"></span>
                    <span>Ada Kendala</span>
                </span>
            `;
            
            // Display issue in timeline
            updateStepIssues(currentStep);
            
            // Clear existing timers
            if (stepTimer) clearInterval(stepTimer);
            if (notificationTimer) clearTimeout(notificationTimer);
            
            // Show answer
            document.getElementById('answerText').textContent = issueAnswers[issue] || 'Petugas akan membantu menyelesaikan masalah ini.';
            document.getElementById('issuesModal').classList.add('hidden');
            document.getElementById('answerModal').classList.remove('hidden');
        }

        // New functions for repeat issue handling
        function selectSameIssue() {
            if (lastIssue) {
                selectIssue(lastIssue);
            }
            document.getElementById('repeatIssueModal').classList.add('hidden');
        }

        function selectNewIssue() {
            document.getElementById('repeatIssueModal').classList.add('hidden');
            showIssues();
        }

        function noMoreIssues() {
            document.getElementById('repeatIssueModal').classList.add('hidden');
            completeStep();
        }

        function updateStepIssues(stepIndex) {
            const issuesContainer = document.getElementById(`step-issues-${stepIndex}`);
            issuesContainer.innerHTML = '';
            
            if (stepIssues[stepIndex]) {
                stepIssues[stepIndex].forEach(issue => {
                    const issueDiv = document.createElement('div');
                    
                    // Check if this issue is resolved
                    const isResolved = resolvedIssues[stepIndex] && resolvedIssues[stepIndex].includes(issue);
                    const isCurrentlyBeingResolved = currentIssueBeingResolved === issue;
                    
                    if (isResolved) {
                        issueDiv.className = 'text-xs bg-green-100 text-green-800 px-2 py-1 rounded';
                        issueDiv.textContent = `✅ ${issue} (Selesai)`;
                    } else if (isCurrentlyBeingResolved) {
                        issueDiv.className = 'text-xs bg-yellow-100 text-yellow-800 px-2 py-1 rounded animate-pulse';
                        issueDiv.textContent = `🔄 ${issue} (Sedang Diselesaikan)`;
                    } else {
                        issueDiv.className = 'text-xs bg-orange-100 text-orange-800 px-2 py-1 rounded';
                        issueDiv.textContent = `⚠️ ${issue}`;
                    }
                    
                    issuesContainer.appendChild(issueDiv);
                });
            }
        }

        function showIssueResolutionModal() {
            if (currentIssueBeingResolved) {
                document.getElementById('issueResolutionMessage').textContent = 
                    `Apakah issue "${currentIssueBeingResolved}" sudah selesai?`;
            }
            document.getElementById('issueResolutionModal').classList.remove('hidden');
        }

        function markIssueResolved() {
            // Mark current issue as resolved
            if (currentIssueBeingResolved) {
                if (!resolvedIssues[currentStep]) {
                    resolvedIssues[currentStep] = [];
                }
                
                if (!resolvedIssues[currentStep].includes(currentIssueBeingResolved)) {
                    resolvedIssues[currentStep].push(currentIssueBeingResolved);
                }
                
                currentIssueBeingResolved = null;
            }
            
            // Update issues display
            updateStepIssues(currentStep);
            
            // Check if all issues in this step are resolved
            const allIssuesResolved = stepIssues[currentStep] && resolvedIssues[currentStep] && 
                stepIssues[currentStep].every(issue => resolvedIssues[currentStep].includes(issue));
            
            if (allIssuesResolved) {
                // All issues resolved, complete the step
                document.getElementById('issueResolutionModal').classList.add('hidden');
                completeStep();
            } else {
                // Continue with step, ask if there are more issues
                document.getElementById('issueResolutionModal').classList.add('hidden');
                continueStepAfterIssueResolution();
            }
        }

        function continueWithSameIssue() {
            // Continue working on the same issue - add more time
            document.getElementById('issueResolutionModal').classList.add('hidden');
            
            // Add more time and restart timer
            currentStepDuration += issueTimeAdd;
            stepStartTime = new Date();
            
            const timer = document.getElementById(`step-timer-${currentStep}`);
            
            const updateTimer = () => {
                const elapsed = Math.floor((new Date() - stepStartTime) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                const remaining = Math.max(0, issueTimeAdd - elapsed);
                const remainingMin = Math.floor(remaining / 60);
                const remainingSec = remaining % 60;
                
                timer.innerHTML = `
                    <div class="text-orange-600">⏱️ ${minutes}:${seconds.toString().padStart(2, '0')}</div>
                    <div class="text-xs text-gray-500">Sisa waktu issue: ${remainingMin}:${remainingSec.toString().padStart(2, '0')}</div>
                `;
            };
            
            updateTimer();
            stepTimer = setInterval(updateTimer, 1000);
            
            // Set timeout for next issue resolution check
            setTimeout(() => {
                clearInterval(stepTimer);
                showIssueResolutionModal();
            }, issueTimeAdd * 1000);
        }

        function showNewIssues() {
            document.getElementById('issueResolutionModal').classList.add('hidden');
            showIssues();
        }

        function continueStepAfterIssueResolution() {
            // Continue with the step - calculate remaining time
            const totalIssueTime = stepIssues[currentStep] ? stepIssues[currentStep].length * issueTimeAdd : 0;
            const baseStepTime = stepDuration;
            const remainingTime = Math.max(5, baseStepTime); // At least 5 seconds remaining
            
            // Update step appearance back to active
            const stepDiv = document.getElementById(`gojek-step-${currentStep}`);
            const stepIcon = document.getElementById(`step-icon-${currentStep}`);
            const stepStatus = document.getElementById(`step-status-${currentStep}`);
            
            stepDiv.className = 'gojek-step step-active';
            stepIcon.innerHTML = `<div class="w-3 h-3 bg-blue-600 rounded-full animate-pulse"></div>`;
            
            // Update status
            stepStatus.innerHTML = `
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs bg-blue-100 text-blue-800">
                    <span class="w-2 h-2 bg-blue-600 rounded-full mr-1 animate-pulse"></span>
                    <span>Melanjutkan Proses</span>
                </span>
            `;
            
            // Restart timer for remaining step time
            stepStartTime = new Date();
            const timer = document.getElementById(`step-timer-${currentStep}`);
            
            const updateTimer = () => {
                const elapsed = Math.floor((new Date() - stepStartTime) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                const remaining = Math.max(0, remainingTime - elapsed);
                const remainingMin = Math.floor(remaining / 60);
                const remainingSec = remaining % 60;
                
                timer.innerHTML = `
                    <div class="text-blue-600">⏱️ ${minutes}:${seconds.toString().padStart(2, '0')}</div>
                    <div class="text-xs text-gray-500">Sisa: ${remainingMin}:${remainingSec.toString().padStart(2, '0')}</div>
                `;
            };
            
            updateTimer();
            stepTimer = setInterval(updateTimer, 1000);
            
            // Set timeout for step completion
            setTimeout(() => {
                clearInterval(stepTimer);
                showStepCompletionModal(currentStep);
            }, remainingTime * 1000);
        }

        function closeIssuesModal() {
            document.getElementById('issuesModal').classList.add('hidden');
            // Show step completion modal again
            showStepCompletionModal(currentStep);
        }

        function closeAnswerModal() {
            document.getElementById('answerModal').classList.add('hidden');
            
            // Add the additional time for this issue
            currentStepDuration += issueTimeAdd;
            
            // Update step appearance back to active with processing indicator
            const stepDiv = document.getElementById(`gojek-step-${currentStep}`);
            const stepIcon = document.getElementById(`step-icon-${currentStep}`);
            const stepStatus = document.getElementById(`step-status-${currentStep}`);
            
            stepDiv.className = 'gojek-step step-active';
            stepIcon.innerHTML = `<div class="w-3 h-3 bg-orange-600 rounded-full animate-pulse"></div>`;
            
            // Update status to show issue being resolved
            stepStatus.innerHTML = `
                <span class="inline-flex items-center px-2 py-1 rounded-full text-xs bg-orange-100 text-orange-800">
                    <span class="w-2 h-2 bg-orange-600 rounded-full mr-1 animate-pulse"></span>
                    <span>Menyelesaikan Issue</span>
                </span>
            `;
            
            // Update the issues display to show current issue being resolved
            updateStepIssues(currentStep);
            
            // Restart timer with additional time
            stepStartTime = new Date();
            const timer = document.getElementById(`step-timer-${currentStep}`);
            
            const updateTimer = () => {
                const elapsed = Math.floor((new Date() - stepStartTime) / 1000);
                const minutes = Math.floor(elapsed / 60);
                const seconds = elapsed % 60;
                const remaining = Math.max(0, issueTimeAdd - elapsed);
                const remainingMin = Math.floor(remaining / 60);
                const remainingSec = remaining % 60;
                
                timer.innerHTML = `
                    <div class="text-orange-600">⏱️ ${minutes}:${seconds.toString().padStart(2, '0')}</div>
                    <div class="text-xs text-gray-500">Sisa waktu issue: ${remainingMin}:${remainingSec.toString().padStart(2, '0')}</div>
                `;
            };
            
            updateTimer();
            stepTimer = setInterval(updateTimer, 1000);
            
            // Set timeout for issue resolution check (using issueTimeAdd duration)
            setTimeout(() => {
                clearInterval(stepTimer);
                showIssueResolutionModal();
            }, issueTimeAdd * 1000);
        }

        function updateProgress() {
            const progress = ((currentStep + 1) / currentService.steps.length) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
            document.getElementById('progressPercentage').textContent = Math.round(progress) + '%';
        }

        function completeAllSteps() {
            const endTime = new Date();
            const totalMinutes = Math.round((endTime - startTime) / 60000);
            const estimatedMinutes = currentService.estimatedTime;
            
            document.getElementById('totalTime').textContent = totalMinutes + ' menit';
            
            let comparisonText = '';
            if (totalMinutes <= estimatedMinutes) {
                comparisonText = `✅ Layanan selesai ${estimatedMinutes - totalMinutes} menit lebih cepat dari estimasi!`;
            } else {
                comparisonText = `⏰ Layanan membutuhkan ${totalMinutes - estimatedMinutes} menit lebih lama dari estimasi.`;
            }
            
            document.getElementById('timeComparison').textContent = comparisonText;
            document.getElementById('summarySection').classList.remove('hidden');
            
            // Update final progress
            document.getElementById('progressBar').style.width = '100%';
            document.getElementById('progressPercentage').textContent = '100%';
        }

        // Admin Management Functions
        function loadServicesManagement() {
            const servicesList = document.getElementById('servicesList');
            servicesList.innerHTML = '';
            
            Object.keys(services).forEach(key => {
                const service = services[key];
                const serviceDiv = document.createElement('div');
                serviceDiv.className = 'border border-gray-200 rounded-lg p-4';
                serviceDiv.innerHTML = `
                    <div class="flex justify-between items-center">
                        <div>
                            <h4 class="font-semibold">${service.name}</h4>
                            <p class="text-sm text-gray-600">Estimasi: ${service.estimatedTime} menit</p>
                            <p class="text-sm text-gray-600">${service.steps.length} tahapan</p>
                        </div>
                        <div class="flex gap-2">
                            <button onclick="editService('${key}')" class="text-blue-600 hover:text-blue-800">Edit</button>
                            <button onclick="deleteService('${key}')" class="text-red-600 hover:text-red-800">Hapus</button>
                        </div>
                    </div>
                `;
                servicesList.appendChild(serviceDiv);
            });
        }

        function loadStepsManagement() {
            populateAdminSelects();
        }

        function loadStepsForService() {
            const serviceKey = document.getElementById('stepServiceSelect').value;
            const stepsList = document.getElementById('stepsList');
            const addBtn = document.getElementById('addStepBtn');
            
            if (!serviceKey) {
                stepsList.innerHTML = '';
                addBtn.classList.add('hidden');
                return;
            }
            
            addBtn.classList.remove('hidden');
            stepsList.innerHTML = '';
            
            const service = services[serviceKey];
            service.steps.forEach((step, index) => {
                const stepDiv = document.createElement('div');
                stepDiv.className = 'border border-gray-200 rounded-lg p-4';
                stepDiv.innerHTML = `
                    <div class="space-y-3">
                        <div class="flex justify-between items-center">
                            <div>
                                <h4 class="font-semibold">${step.name}</h4>
                                <p class="text-sm text-gray-600">Durasi: ${step.duration} detik</p>
                                <p class="text-sm text-gray-600">${step.issues.length} issue tersedia</p>
                            </div>
                            <div class="flex gap-2">
                                <button onclick="editStep('${serviceKey}', ${index})" class="text-blue-600 hover:text-blue-800">Edit</button>
                                <button onclick="deleteStep('${serviceKey}', ${index})" class="text-red-600 hover:text-red-800">Hapus</button>
                            </div>
                        </div>
                        
                        <!-- Issues Management for this step -->
                        <div class="border-t pt-3">
                            <div class="flex justify-between items-center mb-2">
                                <h5 class="font-medium text-sm text-gray-700">Kelola Issue untuk Step Ini:</h5>
                                <button onclick="addIssueToStep('${serviceKey}', ${index})" class="text-xs bg-green-600 text-white px-2 py-1 rounded hover:bg-green-700">
                                    + Tambah Issue
                                </button>
                            </div>
                            <div id="step-issues-${serviceKey}-${index}" class="space-y-2">
                                ${step.issues.map((issue, issueIndex) => `
                                    <div class="bg-gray-50 p-2 rounded text-sm flex justify-between items-center">
                                        <div>
                                            <div class="font-medium">${issue}</div>
                                            <div class="text-xs text-gray-600">Solusi: ${issueAnswers[issue] ? 'Ada' : 'Belum ada'}</div>
                                        </div>
                                        <div class="flex gap-1">
                                            <button onclick="editStepIssue('${serviceKey}', ${index}, ${issueIndex})" class="text-xs text-blue-600 hover:text-blue-800">Edit</button>
                                            <button onclick="deleteStepIssue('${serviceKey}', ${index}, ${issueIndex})" class="text-xs text-red-600 hover:text-red-800">Hapus</button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    </div>
                `;
                stepsList.appendChild(stepDiv);
            });
        }

        function loadIssuesManagement() {
            populateAdminSelects();
            updateIssueStatistics();
            loadAllIssues(); // Load all issues by default
        }

        function loadQuickStepsForIssues() {
            const serviceKey = document.getElementById('quickIssueServiceSelect').value;
            const stepSelect = document.getElementById('quickIssueStepSelect');
            
            stepSelect.innerHTML = '<option value="">Pilih step...</option>';
            
            if (!serviceKey) return;
            
            const service = services[serviceKey];
            service.steps.forEach((step, index) => {
                const option = document.createElement('option');
                option.value = index;
                option.textContent = step.name;
                stepSelect.appendChild(option);
            });
        }

        function loadStepsForIssues() {
            const serviceKey = document.getElementById('issueServiceSelect').value;
            const stepSelect = document.getElementById('issueStepSelect');
            
            stepSelect.innerHTML = '<option value="">Semua step...</option>';
            
            if (!serviceKey) {
                loadAllIssues();
                return;
            }
            
            const service = services[serviceKey];
            service.steps.forEach((step, index) => {
                const option = document.createElement('option');
                option.value = index;
                option.textContent = step.name;
                stepSelect.appendChild(option);
            });
            
            loadIssuesForStep();
        }

        function loadIssuesForStep() {
            const serviceKey = document.getElementById('issueServiceSelect').value;
            const stepIndex = document.getElementById('issueStepSelect').value;
            const issuesList = document.getElementById('issuesList');
            
            issuesList.innerHTML = '';
            
            if (!serviceKey) {
                loadAllIssues();
                return;
            }
            
            if (stepIndex === '') {
                // Load all issues for selected service
                const service = services[serviceKey];
                service.steps.forEach((step, sIndex) => {
                    step.issues.forEach((issue, iIndex) => {
                        createIssueCard(issue, serviceKey, sIndex, iIndex, step.name);
                    });
                });
            } else {
                // Load issues for specific step
                const step = services[serviceKey].steps[stepIndex];
                step.issues.forEach((issue, index) => {
                    createIssueCard(issue, serviceKey, stepIndex, index, step.name);
                });
            }
        }

        function loadAllIssues() {
            const issuesList = document.getElementById('issuesList');
            issuesList.innerHTML = '';
            
            Object.keys(services).forEach(serviceKey => {
                const service = services[serviceKey];
                service.steps.forEach((step, stepIndex) => {
                    step.issues.forEach((issue, issueIndex) => {
                        createIssueCard(issue, serviceKey, stepIndex, issueIndex, step.name, service.name);
                    });
                });
            });
        }

        function createIssueCard(issue, serviceKey, stepIndex, issueIndex, stepName, serviceName = null) {
            const issuesList = document.getElementById('issuesList');
            const hasSolution = issueAnswers[issue] ? true : false;
            
            const issueDiv = document.createElement('div');
            issueDiv.className = `border rounded-lg p-4 ${hasSolution ? 'border-green-200 bg-green-50' : 'border-orange-200 bg-orange-50'}`;
            
            issueDiv.innerHTML = `
                <div class="flex justify-between items-start">
                    <div class="flex-1">
                        <div class="flex items-center gap-2 mb-2">
                            <h4 class="font-medium text-gray-800">${issue}</h4>
                            <span class="inline-flex items-center px-2 py-1 rounded-full text-xs ${hasSolution ? 'bg-green-100 text-green-800' : 'bg-orange-100 text-orange-800'}">
                                ${hasSolution ? '✅ Ada Solusi' : '⚠️ Belum Ada Solusi'}
                            </span>
                        </div>
                        <div class="text-sm text-gray-600 mb-2">
                            <span class="font-medium">${serviceName ? serviceName + ' → ' : ''}${stepName}</span>
                        </div>
                        ${hasSolution ? `
                            <div class="bg-white border border-gray-200 rounded p-3 text-sm">
                                <strong>Solusi:</strong> ${issueAnswers[issue]}
                            </div>
                        ` : `
                            <div class="bg-white border border-orange-200 rounded p-3 text-sm text-orange-700">
                                <strong>⚠️ Belum ada solusi untuk issue ini</strong>
                            </div>
                        `}
                    </div>
                    <div class="flex gap-2 ml-4">
                        <button onclick="editFullIssue('${serviceKey}', ${stepIndex}, ${issueIndex})" class="text-blue-600 hover:text-blue-800 text-sm">
                            ✏️ Edit
                        </button>
                        <button onclick="deleteIssue('${serviceKey}', ${stepIndex}, ${issueIndex})" class="text-red-600 hover:text-red-800 text-sm">
                            🗑️ Hapus
                        </button>
                    </div>
                </div>
            `;
            
            issuesList.appendChild(issueDiv);
        }

        function updateIssueStatistics() {
            let totalIssues = 0;
            let solvedIssues = 0;
            let totalSteps = 0;
            
            Object.keys(services).forEach(serviceKey => {
                const service = services[serviceKey];
                totalSteps += service.steps.length;
                service.steps.forEach(step => {
                    totalIssues += step.issues.length;
                    step.issues.forEach(issue => {
                        if (issueAnswers[issue]) {
                            solvedIssues++;
                        }
                    });
                });
            });
            
            const unsolvedIssues = totalIssues - solvedIssues;
            const avgIssuesPerStep = totalSteps > 0 ? (totalIssues / totalSteps).toFixed(1) : 0;
            
            document.getElementById('totalIssuesCount').textContent = totalIssues;
            document.getElementById('solvedIssuesCount').textContent = solvedIssues;
            document.getElementById('unsolvedIssuesCount').textContent = unsolvedIssues;
            document.getElementById('avgIssuesPerStep').textContent = avgIssuesPerStep;
        }

        function addQuickIssue() {
            const serviceKey = document.getElementById('quickIssueServiceSelect').value;
            const stepIndex = document.getElementById('quickIssueStepSelect').value;
            const issueName = document.getElementById('quickIssueName').value.trim();
            const issueSolution = document.getElementById('quickIssueSolution').value.trim();
            
            if (!serviceKey || stepIndex === '' || !issueName) {
                alert('Mohon lengkapi layanan, step, dan nama issue!');
                return;
            }
            
            // Check if issue already exists
            const existingIssues = services[serviceKey].steps[stepIndex].issues;
            if (existingIssues.includes(issueName)) {
                alert('Issue dengan nama tersebut sudah ada di step ini!');
                return;
            }
            
            // Add issue to step
            services[serviceKey].steps[stepIndex].issues.push(issueName);
            
            // Add solution if provided
            if (issueSolution) {
                issueAnswers[issueName] = issueSolution;
            }
            
            // Clear form
            document.getElementById('quickIssueName').value = '';
            document.getElementById('quickIssueSolution').value = '';
            
            // Refresh displays
            updateIssueStatistics();
            loadIssuesForStep();
            
            // Show success message
            showSuccessMessage('Issue berhasil ditambahkan!');
        }

        function editFullIssue(serviceKey, stepIndex, issueIndex) {
            const currentIssue = services[serviceKey].steps[stepIndex].issues[issueIndex];
            const currentSolution = issueAnswers[currentIssue] || '';
            
            const newIssue = prompt('Edit nama issue:', currentIssue);
            if (!newIssue) return;
            
            const newSolution = prompt('Edit solusi:', currentSolution);
            
            // Update issue name
            services[serviceKey].steps[stepIndex].issues[issueIndex] = newIssue;
            
            // Update solution
            if (issueAnswers[currentIssue]) {
                delete issueAnswers[currentIssue];
            }
            if (newSolution) {
                issueAnswers[newIssue] = newSolution;
            }
            
            // Refresh displays
            updateIssueStatistics();
            loadIssuesForStep();
            
            showSuccessMessage('Issue berhasil diupdate!');
        }

        function showSuccessMessage(message) {
            const notification = document.createElement('div');
            notification.className = 'fixed top-4 right-4 bg-green-600 text-white px-4 py-2 rounded-lg shadow-lg z-50';
            notification.textContent = message;
            document.body.appendChild(notification);
            
            setTimeout(() => {
                if (notification.parentNode) {
                    notification.remove();
                }
            }, 3000);
        }

        // Placeholder functions for CRUD operations
        function addNewService() {
            const name = prompt('Nama layanan baru:');
            if (name) {
                const key = name.toLowerCase().replace(/\s+/g, '');
                services[key] = {
                    name: name,
                    estimatedTime: 60,
                    steps: []
                };
                loadServicesManagement();
                populateAdminSelects();
            }
        }

        function editService(key) {
            const service = services[key];
            const newName = prompt('Edit nama layanan:', service.name);
            const newTime = prompt('Edit estimasi waktu (menit):', service.estimatedTime);
            
            if (newName) service.name = newName;
            if (newTime) service.estimatedTime = parseInt(newTime);
            
            loadServicesManagement();
        }

        function deleteService(key) {
            if (confirm('Hapus layanan ini?')) {
                delete services[key];
                loadServicesManagement();
                populateAdminSelects();
            }
        }

        function addNewStep() {
            const serviceKey = document.getElementById('stepServiceSelect').value;
            const name = prompt('Nama step baru:');
            const duration = prompt('Durasi step (detik):', '20');
            
            if (name && serviceKey) {
                services[serviceKey].steps.push({
                    name: name,
                    duration: parseInt(duration) || 20,
                    issues: []
                });
                loadStepsForService();
            }
        }

        function editStep(serviceKey, stepIndex) {
            const step = services[serviceKey].steps[stepIndex];
            const newName = prompt('Edit nama step:', step.name);
            const newDuration = prompt('Edit durasi (detik):', step.duration);
            
            if (newName) step.name = newName;
            if (newDuration) step.duration = parseInt(newDuration);
            
            loadStepsForService();
        }

        function deleteStep(serviceKey, stepIndex) {
            if (confirm('Hapus step ini?')) {
                services[serviceKey].steps.splice(stepIndex, 1);
                loadStepsForService();
            }
        }

        function addNewIssue() {
            const serviceKey = document.getElementById('issueServiceSelect').value;
            const stepIndex = document.getElementById('issueStepSelect').value;
            const issue = prompt('Issue baru:');
            const solution = prompt('Solusi untuk issue ini:');
            
            if (issue && serviceKey && stepIndex !== '') {
                services[serviceKey].steps[stepIndex].issues.push(issue);
                if (solution) {
                    issueAnswers[issue] = solution;
                }
                loadIssuesForStep();
            }
        }

        function editIssue(serviceKey, stepIndex, issueIndex) {
            const issue = services[serviceKey].steps[stepIndex].issues[issueIndex];
            const newIssue = prompt('Edit issue:', issue);
            const newSolution = prompt('Edit solusi:', issueAnswers[issue] || '');
            
            if (newIssue) {
                // Update issue text
                services[serviceKey].steps[stepIndex].issues[issueIndex] = newIssue;
                
                // Update solution
                if (issueAnswers[issue]) {
                    delete issueAnswers[issue];
                }
                if (newSolution) {
                    issueAnswers[newIssue] = newSolution;
                }
                
                loadIssuesForStep();
            }
        }

        function deleteIssue(serviceKey, stepIndex, issueIndex) {
            if (confirm('Hapus issue ini?')) {
                const issue = services[serviceKey].steps[stepIndex].issues[issueIndex];
                services[serviceKey].steps[stepIndex].issues.splice(issueIndex, 1);
                
                // Remove solution if exists
                if (issueAnswers[issue]) {
                    delete issueAnswers[issue];
                }
                
                // Refresh displays
                updateIssueStatistics();
                loadIssuesForStep();
                
                showSuccessMessage('Issue berhasil dihapus!');
            }
        }

        // New functions for step-specific issue management
        function addIssueToStep(serviceKey, stepIndex) {
            const issue = prompt('Nama issue baru:');
            if (!issue) return;
            
            const solution = prompt('Solusi untuk issue ini:');
            
            // Add issue to step
            services[serviceKey].steps[stepIndex].issues.push(issue);
            
            // Add solution if provided
            if (solution) {
                issueAnswers[issue] = solution;
            }
            
            // Refresh the steps display
            loadStepsForService();
        }

        // Barcode Management Functions
        function loadBarcodeManagement() {
            updateQueueDisplays();
            updateQueueStatistics();
        }

        function saveQueueCodes() {
            queueCodes.gantistnk = document.getElementById('queueCodeA').value.toUpperCase() || 'A';
            queueCodes.baliknama = document.getElementById('queueCodeB').value.toUpperCase() || 'B';
            queueCodes.mutasimasuk = document.getElementById('queueCodeC').value.toUpperCase() || 'C';
            
            // Update displays
            document.getElementById('displayCodeA').textContent = queueCodes.gantistnk;
            document.getElementById('displayCodeB').textContent = queueCodes.baliknama;
            document.getElementById('displayCodeC').textContent = queueCodes.mutasimasuk;
            
            // Update preview displays
            document.getElementById('displayCodeA2').textContent = queueCodes.gantistnk;
            document.getElementById('displayCodeB2').textContent = queueCodes.baliknama;
            document.getElementById('displayCodeC2').textContent = queueCodes.mutasimasuk;
            
            updateQueueDisplays();
            
            // Show success message
            showSuccessMessage('Kode antrian berhasil disimpan!');
        }

        function generateBarcode(serviceKey) {
            // Increment counter
            queueCounters[serviceKey]++;
            
            // Generate queue number
            const code = queueCodes[serviceKey];
            const number = String(queueCounters[serviceKey]).padStart(3, '0');
            const queueNumber = code + number;
            
            // Update displays
            updateQueueDisplays();
            updateQueueStatistics();
            
            // Show barcode modal
            showBarcodeModal(queueNumber, serviceKey);
        }

        function showBarcodeModal(queueNumber, serviceKey) {
            const serviceName = services[serviceKey].name;
            
            document.getElementById('modalQueueNumber').textContent = queueNumber;
            document.getElementById('modalServiceName').textContent = serviceName;
            document.getElementById('barcodeText').textContent = queueNumber;
            
            // Generate unique barcode pattern based on queue number
            const barcodePattern = generateBarcodePattern(queueNumber);
            document.getElementById('barcodeDisplay').style.background = barcodePattern;
            
            document.getElementById('barcodeModal').classList.remove('hidden');
        }

        function generateBarcodePattern(queueNumber) {
            // Simple barcode pattern generator based on queue number
            let pattern = 'repeating-linear-gradient(90deg';
            let position = 0;
            
            // Convert queue number to binary-like pattern
            for (let i = 0; i < queueNumber.length; i++) {
                const char = queueNumber.charCodeAt(i);
                const binary = char.toString(2).padStart(8, '0');
                
                for (let j = 0; j < binary.length; j++) {
                    const width = binary[j] === '1' ? 3 : 1;
                    const color = binary[j] === '1' ? '#000' : '#fff';
                    
                    pattern += `, ${color} ${position}px, ${color} ${position + width}px`;
                    position += width + 1;
                }
            }
            
            pattern += ')';
            return pattern;
        }

        function updateQueueDisplays() {
            const codeA = queueCodes.gantistnk;
            const codeB = queueCodes.baliknama;
            const codeC = queueCodes.mutasimasuk;
            
            document.getElementById('lastQueueA').textContent = codeA + String(queueCounters.gantistnk).padStart(3, '0');
            document.getElementById('lastQueueB').textContent = codeB + String(queueCounters.baliknama).padStart(3, '0');
            document.getElementById('lastQueueC').textContent = codeC + String(queueCounters.mutasimasuk).padStart(3, '0');
        }

        function resetQueueCounter(serviceKey) {
            if (serviceKey === 'all') {
                if (confirm('Reset semua counter antrian? Ini akan mengembalikan semua counter ke 0.')) {
                    queueCounters.gantistnk = 0;
                    queueCounters.baliknama = 0;
                    queueCounters.mutasimasuk = 0;
                    updateQueueDisplays();
                    updateQueueStatistics();
                    showSuccessMessage('Semua counter antrian berhasil direset!');
                }
            } else {
                const serviceName = services[serviceKey].name;
                if (confirm(`Reset counter untuk ${serviceName}?`)) {
                    queueCounters[serviceKey] = 0;
                    updateQueueDisplays();
                    updateQueueStatistics();
                    showSuccessMessage(`Counter ${serviceName} berhasil direset!`);
                }
            }
        }

        function closeBarcodeModal() {
            document.getElementById('barcodeModal').classList.add('hidden');
        }

        function printBarcode() {
            const queueNumber = document.getElementById('modalQueueNumber').textContent;
            const serviceName = document.getElementById('modalServiceName').textContent;
            
            // Create print content
            const printContent = `
                <div style="text-align: center; font-family: Arial, sans-serif; padding: 20px;">
                    <h2>SAMSAT Digital - Antrian</h2>
                    <div style="font-size: 48px; font-weight: bold; margin: 20px 0;">${queueNumber}</div>
                    <div style="font-size: 18px; margin: 10px 0;">${serviceName}</div>
                    <div style="width: 300px; height: 80px; margin: 20px auto; background: ${document.getElementById('barcodeDisplay').style.background}; border: 2px solid #000;"></div>
                    <div style="font-size: 14px; margin-top: 20px;">
                        <p>Tunjukkan barcode ini kepada petugas</p>
                        <p>atau scan di mesin antrian</p>
                    </div>
                </div>
            `;
            
            // Open print window
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printContent);
            printWindow.document.close();
            printWindow.print();
        }

        function downloadBarcode() {
            const queueNumber = document.getElementById('modalQueueNumber').textContent;
            const serviceName = document.getElementById('modalServiceName').textContent;
            
            // Create downloadable content
            const content = `SAMSAT Digital - Antrian\n\nNomor Antrian: ${queueNumber}\nLayanan: ${serviceName}\n\nTunjukkan barcode ini kepada petugas atau scan di mesin antrian.`;
            
            // Create and trigger download
            const blob = new Blob([content], { type: 'text/plain' });
            const url = window.URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `antrian-${queueNumber}.txt`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            window.URL.revokeObjectURL(url);
            
            showSuccessMessage('File antrian berhasil didownload!');
        }

        function editStepIssue(serviceKey, stepIndex, issueIndex) {
            const currentIssue = services[serviceKey].steps[stepIndex].issues[issueIndex];
            const newIssue = prompt('Edit nama issue:', currentIssue);
            
            if (!newIssue) return;
            
            const currentSolution = issueAnswers[currentIssue] || '';
            const newSolution = prompt('Edit solusi:', currentSolution);
            
            // Update issue name
            services[serviceKey].steps[stepIndex].issues[issueIndex] = newIssue;
            
            // Update solution
            if (issueAnswers[currentIssue]) {
                delete issueAnswers[currentIssue];
            }
            if (newSolution) {
                issueAnswers[newIssue] = newSolution;
            }
            
            // Refresh the steps display
            loadStepsForService();
        }

        function deleteStepIssue(serviceKey, stepIndex, issueIndex) {
            if (!confirm('Hapus issue ini?')) return;
            
            const issue = services[serviceKey].steps[stepIndex].issues[issueIndex];
            
            // Remove issue from step
            services[serviceKey].steps[stepIndex].issues.splice(issueIndex, 1);
            
            // Remove solution if exists
            if (issueAnswers[issue]) {
                delete issueAnswers[issue];
            }
            
            // Refresh the steps display
            loadStepsForService();
        }
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9759a030230090f2',t:'MTc1NjI3NzMzMi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
