import React, { useState, useEffect } from 'react';

const App = () => {
  // State untuk autentikasi
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [userType, setUserType] = useState('');
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [currentView, setCurrentView] = useState('login');
  const [selectedClinic, setSelectedClinic] = useState(null);
  const [editingClinic, setEditingClinic] = useState(null);
  const [showTwoFactor, setShowTwoFactor] = useState(false);
  const [twoFactorCode, setTwoFactorCode] = useState('');

  // Mock data klinik
  const [clinics, setClinics] = useState([
    { id: 1, name: 'Klinik Sehat Medika', address: 'Jl. Merdeka No. 123', phone: '021-1234567', email: 'sehatmedika@example.com', image: 'https://placehold.co/300x200' },
    { id: 2, name: 'Klinik Prima Care', address: 'Jl. Sudirman No. 45', phone: '021-2345678', email: 'primacare@example.com', image: 'https://placehold.co/300x200' },
    { id: 3, name: 'Klinik Harmoni', address: 'Jl. Thamrin No. 78', phone: '021-3456789', email: 'harmoni@example.com', image: 'https://placehold.co/300x200' },
    { id: 4, name: 'Klinik Bunda Sejahtera', address: 'Jl. Gatot Subroto No. 23', phone: '021-4567890', email: 'bundasejahtera@example.com', image: 'https://placehold.co/300x200' },
    { id: 5, name: 'Klinik Citra Medika', address: 'Jl. Diponegoro No. 56', phone: '021-5678901', email: 'citramedika@example.com', image: 'https://placehold.co/300x200' },
    { id: 6, name: 'Klinik Amanah Sehat', address: 'Jl. Imam Bonjol No. 89', phone: '021-6789012', email: 'amanahsehat@example.com', image: 'https://placehold.co/300x200' },
    { id: 7, name: 'Klinik Sejahtera Abadi', address: 'Jl. Pemuda No. 34', phone: '021-7890123', email: 'sejahteraabadi@example.com', image: 'https://placehold.co/300x200' },
    { id: 8, name: 'Klinik Harapan Baru', address: 'Jl. Ahmad Yani No. 67', phone: '021-8901234', email: 'harapanbaru@example.com', image: 'https://placehold.co/300x200' },
    { id: 9, name: 'Klinik Mitra Sehat', address: 'Jl. Hayam Wuruk No. 12', phone: '021-9012345', email: 'mitrasehat@example.com', image: 'https://placehold.co/300x200' },
    { id: 10, name: 'Klinik Sentosa Medika', address: 'Jl. Gajah Mada No. 45', phone: '021-0123456', email: 'sentosamedika@example.com', image: 'https://placehold.co/300x200' }
  ]);

  // Mock data laporan pendapatan
  const [incomeReports, setIncomeReports] = useState({
    1: [
      { month: 'Januari 2024', amount: 150000000 },
      { month: 'Februari 2024', amount: 155000000 },
      { month: 'Maret 2024', amount: 160000000 },
      { month: 'April 2024', amount: 158000000 },
      { month: 'Mei 2024', amount: 162000000 },
      { month: 'Juni 2024', amount: 165000000 }
    ],
    2: [
      { month: 'Januari 2024', amount: 145000000 },
      { month: 'Februari 2024', amount: 148000000 },
      { month: 'Maret 2024', amount: 152000000 },
      { month: 'April 2024', amount: 150000000 },
      { month: 'Mei 2024', amount: 155000000 },
      { month: 'Juni 2024', amount: 158000000 }
    ]
  });

  // Mock data realisasi pendapatan
  const [realizationData, setRealizationData] = useState({
    honor: {
      medis: 30000000,
      paramedis: 15000000,
      pengelola: 10000000
    },
    operational: {
      atk: 25000000,
      obat: 55000000
    },
    modal: [
      { id: 1, nama: 'Stetoskop', satuan: 'Unit', harga: 500000, jumlah: 5, total: 2500000, gambar: 'https://placehold.co/100x100' },
      { id: 2, nama: 'Termometer Digital', satuan: 'Unit', harga: 300000, jumlah: 10, total: 3000000, gambar: 'https://placehold.co/100x100' },
      { id: 3, nama: 'Tensimeter', satuan: 'Unit', harga: 800000, jumlah: 3, total: 2400000, gambar: 'https://placehold.co/100x100' }
    ]
  });

  // Mock data sisa anggaran per klinik
  const [budgetRemaining, setBudgetRemaining] = useState({
    1: {
      totalBudget: 165000000,
      totalSpent: 120000000,
      remaining: 45000000,
      byCategory: {
        honor: { allocated: 49500000, spent: 45000000, remaining: 4500000 },
        operational: { allocated: 82500000, spent: 80000000, remaining: 2500000 },
        modal: { allocated: 33000000, spent: 25000000, remaining: 8000000 }
      },
      monthlyRemaining: [
        { month: 'Januari', budget: 150000000, spent: 120000000, remaining: 30000000 },
        { month: 'Februari', budget: 155000000, spent: 130000000, remaining: 25000000 },
        { month: 'Maret', budget: 160000000, spent: 135000000, remaining: 25000000 },
        { month: 'April', budget: 158000000, spent: 132000000, remaining: 26000000 },
        { month: 'Mei', budget: 162000000, spent: 138000000, remaining: 24000000 },
        { month: 'Juni', budget: 165000000, spent: 140000000, remaining: 25000000 }
      ]
    },
    2: {
      totalBudget: 158000000,
      totalSpent: 115000000,
      remaining: 43000000,
      byCategory: {
        honor: { allocated: 47400000, spent: 42000000, remaining: 5400000 },
        operational: { allocated: 79000000, spent: 75000000, remaining: 4000000 },
        modal: { allocated: 31600000, spent: 28000000, remaining: 3600000 }
      },
      monthlyRemaining: [
        { month: 'Januari', budget: 145000000, spent: 115000000, remaining: 30000000 },
        { month: 'Februari', budget: 148000000, spent: 120000000, remaining: 28000000 },
        { month: 'Maret', budget: 152000000, spent: 125000000, remaining: 27000000 },
        { month: 'April', budget: 150000000, spent: 122000000, remaining: 28000000 },
        { month: 'Mei', budget: 155000000, spent: 128000000, remaining: 27000000 },
        { month: 'Juni', budget: 158000000, spent: 130000000, remaining: 28000000 }
      ]
    }
  });

  // Mock data rekap total
  const [totalRecap, setTotalRecap] = useState({
    totalIncome: 1500000000,
    totalRealization: 1200000000,
    remaining: 300000000
  });

  // Handle login
  const handleLogin = (e) => {
    e.preventDefault();
    if (username && password) {
      // Simulasi validasi login
      if ((username === 'admin' && password === 'admin123') || 
          (username === 'klinik' && password === 'klinik123')) {
        setUserType(username === 'admin' ? 'admin' : 'klinik');
        setShowTwoFactor(true);
      } else {
        alert('Username atau password salah');
      }
    }
  };

  // Handle 2FA
  const handleTwoFactor = (e) => {
    e.preventDefault();
    if (twoFactorCode === '123456') { // Simulasi kode 2FA
      setIsLoggedIn(true);
      setShowTwoFactor(false);
      setCurrentView('dashboard');
    } else {
      alert('Kode 2FA salah');
    }
  };

  // Handle logout
  const handleLogout = () => {
    setIsLoggedIn(false);
    setUserType('');
    setUsername('');
    setPassword('');
    setCurrentView('login');
    setSelectedClinic(null);
    setEditingClinic(null);
  };

  // Handle edit klinik
  const handleEditClinic = (clinic) => {
    setEditingClinic({ ...clinic });
  };

  // Handle save edit klinik
  const handleSaveClinic = () => {
    if (editingClinic) {
      setClinics(clinics.map(clinic => 
        clinic.id === editingClinic.id ? editingClinic : clinic
      ));
      setEditingClinic(null);
    }
  };

  // Handle upload gambar
  const handleImageUpload = (e) => {
    // Simulasi upload gambar
    const file = e.target.files[0];
    if (file && editingClinic) {
      // Di sini biasanya akan ada proses upload ke server
      // Untuk demo, kita hanya menampilkan placeholder
      setEditingClinic({
        ...editingClinic,
        image: URL.createObjectURL(file)
      });
    }
  };

  // Handle tambah item belanja modal
  const handleAddModalItem = () => {
    const newItem = {
      id: realizationData.modal.length + 1,
      nama: '',
      satuan: '',
      harga: 0,
      jumlah: 0,
      total: 0,
      gambar: 'https://placehold.co/100x100'
    };
    setRealizationData({
      ...realizationData,
      modal: [...realizationData.modal, newItem]
    });
  };

  // Handle edit item belanja modal
  const handleEditModalItem = (id, field, value) => {
    setRealizationData({
      ...realizationData,
      modal: realizationData.modal.map(item => 
        item.id === id ? { ...item, [field]: value, total: field === 'harga' || field === 'jumlah' ? value * (field === 'harga' ? item.jumlah : item.harga) : item.total } : item
      )
    });
  };

  // Handle export
  const handleExport = (format) => {
    alert(`Laporan berhasil di-export ke format ${format}`);
  };

  // Render login page
  if (!isLoggedIn) {
    return (
      <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center p-4">
        <div className="bg-white rounded-xl shadow-2xl p-8 w-full max-w-md">
          <div className="text-center mb-8">
            <h1 className="text-3xl font-bold text-gray-800 mb-2">Sistem Manajemen Klinik</h1>
            <p className="text-gray-600">Silakan login untuk melanjutkan</p>
          </div>
          
          {!showTwoFactor ? (
            <form onSubmit={handleLogin} className="space-y-6">
              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">Username</label>
                <input
                  type="text"
                  value={username}
                  onChange={(e) => setUsername(e.target.value)}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                  placeholder="Masukkan username"
                  required
                />
              </div>
              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">Password</label>
                <input
                  type="password"
                  value={password}
                  onChange={(e) => setPassword(e.target.value)}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                  placeholder="Masukkan password"
                  required
                />
              </div>
              <button
                type="submit"
                className="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-3 px-4 rounded-lg transition-colors duration-200"
              >
                Login
              </button>
            </form>
          ) : (
            <form onSubmit={handleTwoFactor} className="space-y-6">
              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">Kode 2FA</label>
                <input
                  type="text"
                  value={twoFactorCode}
                  onChange={(e) => setTwoFactorCode(e.target.value)}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all text-center text-lg"
                  placeholder="Masukkan kode 6 digit"
                  maxLength="6"
                  required
                />
              </div>
              <p className="text-sm text-gray-500 text-center">Kode telah dikirim ke email/telepon Anda</p>
              <button
                type="submit"
                className="w-full bg-green-600 hover:bg-green-700 text-white font-medium py-3 px-4 rounded-lg transition-colors duration-200"
              >
                Verifikasi
              </button>
              <button
                type="button"
                onClick={() => setShowTwoFactor(false)}
                className="w-full text-blue-600 hover:text-blue-700 font-medium py-2 transition-colors duration-200"
              >
                Kembali ke Login
              </button>
            </form>
          )}
        </div>
      </div>
    );
  }

  // Render dashboard
  if (currentView === 'dashboard') {
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <h1 className="text-2xl font-bold text-gray-900">Dashboard {userType === 'admin' ? 'Admin' : 'Klinik'}</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="mb-8">
            <h2 className="text-xl font-semibold text-gray-800 mb-4">Daftar Klinik</h2>
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              {clinics.map(clinic => (
                <div key={clinic.id} className="bg-white rounded-lg shadow-md overflow-hidden hover:shadow-lg transition-shadow duration-200">
                  <img src={clinic.image} alt={clinic.name} className="w-full h-48 object-cover" />
                  <div className="p-6">
                    <h3 className="text-lg font-medium text-gray-900 mb-2">{clinic.name}</h3>
                    <p className="text-gray-600 text-sm mb-1">Alamat: {clinic.address}</p>
                    <p className="text-gray-600 text-sm mb-1">Telepon: {clinic.phone}</p>
                    <p className="text-gray-600 text-sm mb-4">Email: {clinic.email}</p>
                    <div className="flex space-x-2">
                      <button
                        onClick={() => {
                          setSelectedClinic(clinic);
                          setCurrentView('clinic-detail');
                        }}
                        className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md text-sm transition-colors duration-200"
                      >
                        Lihat Detail
                      </button>
                      {userType === 'admin' && (
                        <button
                          onClick={() => handleEditClinic(clinic)}
                          className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md text-sm transition-colors duration-200"
                        >
                          Edit
                        </button>
                      )}
                    </div>
                  </div>
                </div>
              ))}
            </div>
          </div>

          {/* Menu Navigasi */}
          <div className="bg-white rounded-lg shadow-md p-6">
            <h3 className="text-lg font-medium text-gray-900 mb-4">Menu Navigasi</h3>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              <button
                onClick={() => setCurrentView('rekap-total')}
                className="bg-indigo-600 hover:bg-indigo-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Rekap Total Semua Klinik
              </button>
              <button
                onClick={() => handleExport('Excel')}
                className="bg-green-600 hover:bg-green-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Export Laporan (Excel)
              </button>
              <button
                onClick={() => handleExport('PowerPoint')}
                className="bg-purple-600 hover:bg-purple-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Export Laporan (PowerPoint)
              </button>
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Render detail klinik
  if (currentView === 'clinic-detail' && selectedClinic) {
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setCurrentView('dashboard')}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali ke Dashboard
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Detail Klinik: {selectedClinic.name}</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          {/* Menu Klinik */}
          <div className="mb-8 bg-white rounded-lg shadow-md p-6">
            <h2 className="text-xl font-semibold text-gray-800 mb-4">Menu Klinik</h2>
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
              <button
                onClick={() => setCurrentView('laporan-pendapatan')}
                className="bg-blue-600 hover:bg-blue-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Laporan Pendapatan Kapitasi BPJS
              </button>
              <button
                onClick={() => setCurrentView('realisasi-pendapatan')}
                className="bg-green-600 hover:bg-green-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Realisasi Pendapatan
              </button>
              <button
                onClick={() => setCurrentView('sisa-anggaran')}
                className="bg-orange-600 hover:bg-orange-700 text-white p-4 rounded-lg transition-colors duration-200 text-center"
              >
                Sisa Anggaran
              </button>
            </div>
          </div>

          {/* Informasi Klinik */}
          <div className="bg-white rounded-lg shadow-md p-6 mb-8">
            <h3 className="text-lg font-medium text-gray-900 mb-4">Informasi Klinik</h3>
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div>
                <img src={selectedClinic.image} alt={selectedClinic.name} className="w-full h-64 object-cover rounded-lg mb-4" />
                <div className="space-y-2">
                  <p><span className="font-medium">Nama:</span> {selectedClinic.name}</p>
                  <p><span className="font-medium">Alamat:</span> {selectedClinic.address}</p>
                  <p><span className="font-medium">Telepon:</span> {selectedClinic.phone}</p>
                  <p><span className="font-medium">Email:</span> {selectedClinic.email}</p>
                </div>
              </div>
              {userType === 'admin' && (
                <div>
                  <h4 className="font-medium text-gray-900 mb-4">Edit Informasi</h4>
                  <button
                    onClick={() => handleEditClinic(selectedClinic)}
                    className="bg-yellow-600 hover:bg-yellow-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                  >
                    Edit Profil Klinik
                  </button>
                </div>
              )}
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Render form edit klinik
  if (editingClinic) {
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setEditingClinic(null)}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Edit Profil Klinik</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="bg-white rounded-lg shadow-md p-8">
            <form onSubmit={(e) => { e.preventDefault(); handleSaveClinic(); }} className="space-y-6">
              <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">Nama Klinik</label>
                  <input
                    type="text"
                    value={editingClinic.name}
                    onChange={(e) => setEditingClinic({ ...editingClinic, name: e.target.value })}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    required
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">Alamat</label>
                  <input
                    type="text"
                    value={editingClinic.address}
                    onChange={(e) => setEditingClinic({ ...editingClinic, address: e.target.value })}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    required
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">Telepon</label>
                  <input
                    type="text"
                    value={editingClinic.phone}
                    onChange={(e) => setEditingClinic({ ...editingClinic, phone: e.target.value })}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    required
                  />
                </div>
                <div>
                  <label className="block text-sm font-medium text-gray-700 mb-2">Email</label>
                  <input
                    type="email"
                    value={editingClinic.email}
                    onChange={(e) => setEditingClinic({ ...editingClinic, email: e.target.value })}
                    className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                    required
                  />
                </div>
              </div>

              <div>
                <label className="block text-sm font-medium text-gray-700 mb-2">Upload Gambar</label>
                <input
                  type="file"
                  accept="image/*"
                  onChange={handleImageUpload}
                  className="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                />
                {editingClinic.image && (
                  <div className="mt-4">
                    <img src={editingClinic.image} alt="Preview" className="w-64 h-48 object-cover rounded-lg" />
                  </div>
                )}
              </div>

              <div className="flex space-x-4">
                <button
                  type="submit"
                  className="bg-green-600 hover:bg-green-700 text-white px-6 py-3 rounded-lg transition-colors duration-200"
                >
                  Simpan Perubahan
                </button>
                <button
                  type="button"
                  onClick={() => setEditingClinic(null)}
                  className="bg-gray-600 hover:bg-gray-700 text-white px-6 py-3 rounded-lg transition-colors duration-200"
                >
                  Batal
                </button>
              </div>
            </form>
          </div>
        </main>
      </div>
    );
  }

  // Render laporan pendapatan
  if (currentView === 'laporan-pendapatan' && selectedClinic) {
    const clinicReports = incomeReports[selectedClinic.id] || [];
    
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setCurrentView('clinic-detail')}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali ke Detail Klinik
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Laporan Pendapatan Kapitasi BPJS</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="bg-white rounded-lg shadow-md p-6">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Laporan Pendapatan - {selectedClinic.name}</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
                <button
                  onClick={() => handleExport('PowerPoint')}
                  className="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export PowerPoint
                </button>
              </div>
            </div>
            
            <div className="overflow-x-auto">
              <table className="min-w-full divide-y divide-gray-200">
                <thead className="bg-gray-50">
                  <tr>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Bulan</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jumlah Pendapatan (Rp)</th>
                  </tr>
                </thead>
                <tbody className="bg-white divide-y divide-gray-200">
                  {clinicReports.map((report, index) => (
                    <tr key={index} className="hover:bg-gray-50">
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{report.month}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {report.amount.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Render realisasi pendapatan
  if (currentView === 'realisasi-pendapatan' && selectedClinic) {
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setCurrentView('clinic-detail')}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali ke Detail Klinik
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Realisasi Pendapatan</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          {/* Honor/Jasa 30% */}
          <div className="bg-white rounded-lg shadow-md p-6 mb-8">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Honor/Jasa (30%)</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
              </div>
            </div>
            
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
              <div className="bg-blue-50 p-4 rounded-lg">
                <h3 className="font-medium text-blue-900 mb-2">Medis</h3>
                <p className="text-2xl font-bold text-blue-700">
                  {realizationData.honor.medis.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-green-50 p-4 rounded-lg">
                <h3 className="font-medium text-green-900 mb-2">Paramedis</h3>
                <p className="text-2xl font-bold text-green-700">
                  {realizationData.honor.paramedis.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-purple-50 p-4 rounded-lg">
                <h3 className="font-medium text-purple-900 mb-2">Pengelola</h3>
                <p className="text-2xl font-bold text-purple-700">
                  {realizationData.honor.pengelola.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
            </div>
          </div>

          {/* Operasional 50% */}
          <div className="bg-white rounded-lg shadow-md p-6 mb-8">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Operasional (50%)</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
              </div>
            </div>
            
            <div className="grid grid-cols-1 md:grid-cols-2 gap-6">
              <div className="bg-red-50 p-4 rounded-lg">
                <h3 className="font-medium text-red-900 mb-2">Belanja ATK</h3>
                <p className="text-2xl font-bold text-red-700">
                  {realizationData.operational.atk.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-orange-50 p-4 rounded-lg">
                <h3 className="font-medium text-orange-900 mb-2">Belanja Obat</h3>
                <p className="text-2xl font-bold text-orange-700">
                  {realizationData.operational.obat.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
            </div>
          </div>

          {/* Belanja Modal 20% */}
          <div className="bg-white rounded-lg shadow-md p-6">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Belanja Modal (20%)</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
                {userType === 'admin' && (
                  <button
                    onClick={handleAddModalItem}
                    className="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                  >
                    Tambah Item
                  </button>
                )}
              </div>
            </div>
            
            <div className="overflow-x-auto">
              <table className="min-w-full divide-y divide-gray-200">
                <thead className="bg-gray-50">
                  <tr>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">No</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Barang</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Satuan</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Harga</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Jumlah</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Gambar</th>
                    {userType === 'admin' && (
                      <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                    )}
                  </tr>
                </thead>
                <tbody className="bg-white divide-y divide-gray-200">
                  {realizationData.modal.map((item, index) => (
                    <tr key={item.id} className="hover:bg-gray-50">
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{index + 1}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {userType === 'admin' ? (
                          <input
                            type="text"
                            value={item.nama}
                            onChange={(e) => handleEditModalItem(item.id, 'nama', e.target.value)}
                            className="border border-gray-300 rounded px-2 py-1"
                          />
                        ) : (
                          item.nama
                        )}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {userType === 'admin' ? (
                          <input
                            type="text"
                            value={item.satuan}
                            onChange={(e) => handleEditModalItem(item.id, 'satuan', e.target.value)}
                            className="border border-gray-300 rounded px-2 py-1"
                          />
                        ) : (
                          item.satuan
                        )}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {userType === 'admin' ? (
                          <input
                            type="number"
                            value={item.harga}
                            onChange={(e) => handleEditModalItem(item.id, 'harga', parseInt(e.target.value) || 0)}
                            className="border border-gray-300 rounded px-2 py-1"
                          />
                        ) : (
                          item.harga.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })
                        )}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {userType === 'admin' ? (
                          <input
                            type="number"
                            value={item.jumlah}
                            onChange={(e) => handleEditModalItem(item.id, 'jumlah', parseInt(e.target.value) || 0)}
                            className="border border-gray-300 rounded px-2 py-1"
                          />
                        ) : (
                          item.jumlah
                        )}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900 font-medium">
                        {item.total.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <img src={item.gambar} alt={item.nama} className="w-16 h-16 object-cover rounded" />
                      </td>
                      {userType === 'admin' && (
                        <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                          <button className="text-red-600 hover:text-red-800">Hapus</button>
                        </td>
                      )}
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Render sisa anggaran
  if (currentView === 'sisa-anggaran' && selectedClinic) {
    const clinicBudget = budgetRemaining[selectedClinic.id] || {
      totalBudget: 0,
      totalSpent: 0,
      remaining: 0,
      byCategory: {
        honor: { allocated: 0, spent: 0, remaining: 0 },
        operational: { allocated: 0, spent: 0, remaining: 0 },
        modal: { allocated: 0, spent: 0, remaining: 0 }
      },
      monthlyRemaining: []
    };
    
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setCurrentView('clinic-detail')}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali ke Detail Klinik
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Sisa Anggaran</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          {/* Ringkasan Sisa Anggaran */}
          <div className="bg-white rounded-lg shadow-md p-6 mb-8">
            <h2 className="text-xl font-semibold text-gray-900 mb-6">Ringkasan Sisa Anggaran - {selectedClinic.name}</h2>
            
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
              <div className="bg-green-50 p-6 rounded-lg">
                <h3 className="font-medium text-green-900 mb-2">Total Anggaran</h3>
                <p className="text-3xl font-bold text-green-700">
                  {clinicBudget.totalBudget.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-blue-50 p-6 rounded-lg">
                <h3 className="font-medium text-blue-900 mb-2">Total Telah Digunakan</h3>
                <p className="text-3xl font-bold text-blue-700">
                  {clinicBudget.totalSpent.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-orange-50 p-6 rounded-lg">
                <h3 className="font-medium text-orange-900 mb-2">Sisa Anggaran</h3>
                <p className="text-3xl font-bold text-orange-700">
                  {clinicBudget.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
            </div>

            {/* Persentase Penggunaan */}
            <div className="mb-8">
              <h3 className="text-lg font-medium text-gray-900 mb-4">Persentase Penggunaan per Kategori</h3>
              <div className="space-y-4">
                <div>
                  <div className="flex justify-between mb-1">
                    <span className="text-sm font-medium text-gray-700">Honor/Jasa (30%)</span>
                    <span className="text-sm text-gray-600">
                      {Math.round((clinicBudget.byCategory.honor.spent / clinicBudget.byCategory.honor.allocated) * 100)}% digunakan
                    </span>
                  </div>
                  <div className="w-full bg-gray-200 rounded-full h-2.5">
                    <div 
                      className="bg-blue-600 h-2.5 rounded-full" 
                      style={{ width: `${Math.min((clinicBudget.byCategory.honor.spent / clinicBudget.byCategory.honor.allocated) * 100, 100)}%` }}
                    ></div>
                  </div>
                  <div className="flex justify-between text-xs text-gray-600 mt-1">
                    <span>Anggaran: {clinicBudget.byCategory.honor.allocated.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                    <span>Sisa: {clinicBudget.byCategory.honor.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                  </div>
                </div>
                
                <div>
                  <div className="flex justify-between mb-1">
                    <span className="text-sm font-medium text-gray-700">Operasional (50%)</span>
                    <span className="text-sm text-gray-600">
                      {Math.round((clinicBudget.byCategory.operational.spent / clinicBudget.byCategory.operational.allocated) * 100)}% digunakan
                    </span>
                  </div>
                  <div className="w-full bg-gray-200 rounded-full h-2.5">
                    <div 
                      className="bg-green-600 h-2.5 rounded-full" 
                      style={{ width: `${Math.min((clinicBudget.byCategory.operational.spent / clinicBudget.byCategory.operational.allocated) * 100, 100)}%` }}
                    ></div>
                  </div>
                  <div className="flex justify-between text-xs text-gray-600 mt-1">
                    <span>Anggaran: {clinicBudget.byCategory.operational.allocated.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                    <span>Sisa: {clinicBudget.byCategory.operational.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                  </div>
                </div>
                
                <div>
                  <div className="flex justify-between mb-1">
                    <span className="text-sm font-medium text-gray-700">Belanja Modal (20%)</span>
                    <span className="text-sm text-gray-600">
                      {Math.round((clinicBudget.byCategory.modal.spent / clinicBudget.byCategory.modal.allocated) * 100)}% digunakan
                    </span>
                  </div>
                  <div className="w-full bg-gray-200 rounded-full h-2.5">
                    <div 
                      className="bg-purple-600 h-2.5 rounded-full" 
                      style={{ width: `${Math.min((clinicBudget.byCategory.modal.spent / clinicBudget.byCategory.modal.allocated) * 100, 100)}%` }}
                    ></div>
                  </div>
                  <div className="flex justify-between text-xs text-gray-600 mt-1">
                    <span>Anggaran: {clinicBudget.byCategory.modal.allocated.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                    <span>Sisa: {clinicBudget.byCategory.modal.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>

          {/* Sisa Anggaran Bulanan */}
          <div className="bg-white rounded-lg shadow-md p-6">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Sisa Anggaran Bulanan</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
                <button
                  onClick={() => handleExport('PowerPoint')}
                  className="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export PowerPoint
                </button>
              </div>
            </div>
            
            <div className="overflow-x-auto">
              <table className="min-w-full divide-y divide-gray-200">
                <thead className="bg-gray-50">
                  <tr>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Bulan</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Anggaran</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Telah Digunakan</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Sisa Anggaran</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Persentase</th>
                  </tr>
                </thead>
                <tbody className="bg-white divide-y divide-gray-200">
                  {clinicBudget.monthlyRemaining.map((item, index) => (
                    <tr key={index} className="hover:bg-gray-50">
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{item.month}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {item.budget.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {item.spent.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-green-700">
                        {item.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <div className="flex items-center">
                          <div className="w-20 bg-gray-200 rounded-full h-2 mr-2">
                            <div 
                              className="bg-blue-600 h-2 rounded-full" 
                              style={{ width: `${Math.min((item.spent / item.budget) * 100, 100)}%` }}
                            ></div>
                          </div>
                          <span>{Math.round((item.spent / item.budget) * 100)}%</span>
                        </div>
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Render rekap total
  if (currentView === 'rekap-total') {
    return (
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-white shadow-sm border-b">
          <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div className="flex justify-between items-center py-4">
              <div className="flex items-center">
                <button
                  onClick={() => setCurrentView('dashboard')}
                  className="mr-4 text-blue-600 hover:text-blue-700 font-medium"
                >
                  ← Kembali ke Dashboard
                </button>
                <h1 className="text-2xl font-bold text-gray-900">Rekap Total Semua Klinik</h1>
              </div>
              <div className="flex items-center space-x-4">
                <span className="text-sm text-gray-600">Halo, {username}</span>
                <button
                  onClick={handleLogout}
                  className="bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg transition-colors duration-200"
                >
                  Logout
                </button>
              </div>
            </div>
          </div>
        </header>

        {/* Main Content */}
        <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
          <div className="bg-white rounded-lg shadow-md p-6">
            <div className="flex justify-between items-center mb-6">
              <h2 className="text-xl font-semibold text-gray-900">Rekap Total Semua Klinik</h2>
              <div className="flex space-x-2">
                <button
                  onClick={() => handleExport('Excel')}
                  className="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export Excel
                </button>
                <button
                  onClick={() => handleExport('PowerPoint')}
                  className="bg-purple-600 hover:bg-purple-700 text-white px-4 py-2 rounded-md transition-colors duration-200"
                >
                  Export PowerPoint
                </button>
              </div>
            </div>
            
            <div className="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
              <div className="bg-green-50 p-6 rounded-lg">
                <h3 className="font-medium text-green-900 mb-2">Total Pendapatan</h3>
                <p className="text-3xl font-bold text-green-700">
                  {totalRecap.totalIncome.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-blue-50 p-6 rounded-lg">
                <h3 className="font-medium text-blue-900 mb-2">Total Realisasi</h3>
                <p className="text-3xl font-bold text-blue-700">
                  {totalRecap.totalRealization.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
              <div className="bg-orange-50 p-6 rounded-lg">
                <h3 className="font-medium text-orange-900 mb-2">Sisa Pendapatan</h3>
                <p className="text-3xl font-bold text-orange-700">
                  {totalRecap.remaining.toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                </p>
              </div>
            </div>

            {/* Tabel Rekap per Klinik */}
            <h3 className="text-lg font-medium text-gray-900 mb-4">Rekap per Klinik</h3>
            <div className="overflow-x-auto">
              <table className="min-w-full divide-y divide-gray-200">
                <thead className="bg-gray-50">
                  <tr>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">No</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Nama Klinik</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Pendapatan</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Total Realisasi</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Sisa</th>
                    <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">Aksi</th>
                  </tr>
                </thead>
                <tbody className="bg-white divide-y divide-gray-200">
                  {clinics.map((clinic, index) => (
                    <tr key={clinic.id} className="hover:bg-gray-50">
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{index + 1}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">{clinic.name}</td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {(totalRecap.totalIncome / clinics.length).toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {(totalRecap.totalRealization / clinics.length).toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        {(totalRecap.remaining / clinics.length).toLocaleString('id-ID', { style: 'currency', currency: 'IDR' })}
                      </td>
                      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                        <button
                          onClick={() => {
                            setSelectedClinic(clinic);
                            setCurrentView('sisa-anggaran');
                          }}
                          className="bg-orange-600 hover:bg-orange-700 text-white px-3 py-1 rounded text-xs transition-colors duration-200"
                        >
                          Detail Sisa Anggaran
                        </button>
                      </td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        </main>
      </div>
    );
  }

  // Default fallback
  return (
    <div className="min-h-screen bg-gray-50 flex items-center justify-center">
      <div className="text-center">
        <h1 className="text-2xl font-bold text-gray-900 mb-4">Sistem Manajemen Klinik</h1>
        <p className="text-gray-600">Silakan login untuk mengakses sistem</p>
        <button
          onClick={() => {
            setIsLoggedIn(false);
            setCurrentView('login');
          }}
          className="mt-4 bg-blue-600 hover:bg-blue-700 text-white px-6 py-3 rounded-lg transition-colors duration-200"
        >
          Kembali ke Login
        </button>
      </div>
    </div>
  );
};

export default App;
