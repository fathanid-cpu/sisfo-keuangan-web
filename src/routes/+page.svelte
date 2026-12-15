<script>
  import { onMount, onDestroy } from 'svelte';

  const API_URL = import.meta.env.VITE_API_URL || 'https://api-sisfo.miftahulkhoirot.sch.id';

  let token = '';
  let user = null;
  let email = '';
  let password = '';
  let showPass = false;
  let loginLoading = false;
  let loginError = '';

  let activeTab = 'dashboard';
  let toast = { show: false, text: '', type: 'success' };
  let autoSync = true;
  let syncTimer = null;
  let lastSync = '-';

  // Master data
  let units = [];
  let kelasList = [];
  let jenisList = [];
  let tahunAjarans = [];
  let usersList = [];

  // Dashboard state
  const now = new Date();
  let bulan = now.getMonth() + 1;
  let tahun = now.getFullYear();
  let unitFilter = 0;
  let dash = {
    periode: '',
    siswa_aktif: 0,
    target: 0,
    realisasi: 0,
    sisa: 0,
    total_tunggakan_all: 0,
    persentase: 100,
    kas_bulan_ini: 0,
    kas_hari_ini: 0,
    keluar_bulan_ini: 0,
    surplus_bulan_ini: 0,
    units: []
  };

  // Loket & Riwayat state
  let loketSubTab = 'tagihan';
  let tagihanQ = '';
  let tagihanStatus = 'belum_lunas';
  let tagihanUnit = 0;
  let tagihans = [];
  let pembayarans = [];
  let bayarModal = null;
  let bayarNominal = 0;
  let bayarMetode = 'tunai';
  let bayarCatatan = '';
  let bayarLoading = false;
  let kwitansiModal = null;

  // Void Modal
  let voidModal = null;
  let voidAlasan = '';
  let voidLogs = [];

  // Diskon/Keringanan Modal
  let diskonModal = null;
  let diskonNominal = 0;
  let diskonKet = '';

  // Akuntansi / Pembukuan state
  let akSubTab = 'bku'; // bku | keluar | surplus | void
  let akUnit = 0;
  let akBulan = 0;
  let akTahun = now.getFullYear();
  let akData = {
    saldo_tunai: 0,
    saldo_bank: 0,
    total_kas: 0,
    total_piutang: 0,
    total_aset_lancar: 0,
    total_pendapatan_periode: 0,
    total_beban_periode: 0,
    surplus_defisit: 0,
    pendapatan_pos: [],
    beban_kategori: [],
    buku_kas: []
  };
  let pengeluarans = [];
  let keluarForm = {
    unit_sekolah_id: '',
    kategori: 'Gaji & Honor GTK',
    uraian: '',
    jumlah: '',
    metode: 'tunai',
    tanggal: now.toISOString().slice(0, 10)
  };

  // Siswa state
  let siswaQ = '';
  let siswaUnit = 0;
  let siswaKelas = 0;
  let siswas = [];
  let siswaModal = false;
  let siswaForm = {
    id: 0, nis: '', nisn: '', nama: '', jenis_kelamin: 'L',
    unit_sekolah_id: '', kelas_id: '', nama_wali: '', no_hp: '', alamat: '', status: 'aktif'
  };

  // Mutasi / Kenaikan Kelas
  let mutasiModal = false;
  let mutasiForm = { dari_kelas_id: '', ke_kelas_id: '', mode: 'naik' };

  // Kelas state
  let kelasModal = false;
  let kelasForm = { nama_kelas: '', wali_kelas: '', unit_sekolah_id: '' };

  // Tagihan & Jenis state
  let jenisForm = { nama: '', nominal: '', periode: 'bulanan' };
  let genForm = {
    jenis_pembayaran_id: '',
    unit_sekolah_id: 0,
    kelas_id: 0,
    bulan: ['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'][now.getMonth()],
    tahun: now.getFullYear(),
    nominal_override: ''
  };
  let genLoading = false;

  // Laporan state
  let lapUnit = 0;
  let lapJenis = 'pemasukan';

  // Pengaturan Tahun Ajaran
  let taNama = '';
  let taAktif = true;

  const bulanList = [
    { id: 1, nama: 'Januari' }, { id: 2, nama: 'Februari' }, { id: 3, nama: 'Maret' },
    { id: 4, nama: 'April' }, { id: 5, nama: 'Mei' }, { id: 6, nama: 'Juni' },
    { id: 7, nama: 'Juli' }, { id: 8, nama: 'Agustus' }, { id: 9, nama: 'September' },
    { id: 10, nama: 'Oktober' }, { id: 11, nama: 'November' }, { id: 12, nama: 'Desember' }
  ];

  const kategoriKeluarList = [
    'Gaji & Honor GTK',
    'Listrik, Air & Internet',
    'ATK & Perlengkapan Kantor',
    'Kegiatan & Kesiswaan',
    'Sarpras & Pemeliharaan',
    'Konsumsi & Rapat',
    'Subsidi & Sosial',
    'Operasional Umum'
  ];

  function notify(text, type = 'success') {
    toast = { show: true, text, type };
    setTimeout(() => { toast = { ...toast, show: false }; }, 3500);
  }

  function rp(val) {
    const num = Math.round(Number(val || 0));
    return (num < 0 ? '-Rp ' : 'Rp ') + Math.abs(num).toLocaleString('id-ID');
  }

  async function apiFetch(path, options = {}) {
    const res = await fetch(`${API_URL}${path}`, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        ...(token ? { Authorization: `Bearer ${token}` } : {}),
        ...(options.headers || {})
      }
    });
    const data = await res.json().catch(() => ({}));
    if (res.status === 401 && path !== '/api/auth/login') {
      logout();
      throw new Error('Sesi berakhir, silakan login ulang');
    }
    if (!res.ok) throw new Error(data.error || 'Terjadi kesalahan server');
    return data;
  }

  async function handleLogin(e) {
    e.preventDefault();
    loginLoading = true;
    loginError = '';
    try {
      const data = await apiFetch('/api/auth/login', {
        method: 'POST',
        body: JSON.stringify({ email, password })
      });
      token = data.token;
      user = data.user;
      localStorage.setItem('sisfo_token', token);
      localStorage.setItem('sisfo_user', JSON.stringify(user));
      await initAll();
    } catch (err) {
      loginError = err.message;
    } finally {
      loginLoading = false;
    }
  }

  function logout() {
    token = '';
    user = null;
    localStorage.removeItem('sisfo_token');
    localStorage.removeItem('sisfo_user');
    if (syncTimer) clearInterval(syncTimer);
  }

  async function initAll() {
    await Promise.all([loadMasters(), loadDashboard()]);
    startSync();
  }

  function startSync() {
    if (syncTimer) clearInterval(syncTimer);
    syncTimer = setInterval(() => {
      if (autoSync && token && activeTab === 'dashboard') loadDashboard();
    }, 15000);
  }

  async function loadMasters() {
    try {
      const [u, k, j, ta] = await Promise.all([
        apiFetch('/api/units'),
        apiFetch('/api/kelas'),
        apiFetch('/api/jenis-pembayarans'),
        apiFetch('/api/tahun-ajarans')
      ]);
      units = u || [];
      kelasList = k || [];
      jenisList = j || [];
      tahunAjarans = ta || [];
      if (jenisList.length && !genForm.jenis_pembayaran_id) {
        genForm.jenis_pembayaran_id = jenisList[0].id;
      }
    } catch (e) {
      console.error(e);
    }
  }

  async function loadDashboard() {
    try {
      dash = await apiFetch(`/api/dashboard?bulan=${bulan}&tahun=${tahun}&unit_id=${unitFilter}`);
      lastSync = new Date().toLocaleTimeString('id-ID', { hour12: false });
    } catch (e) {
      console.error(e);
    }
  }

  async function loadTagihans() {
    try {
      tagihans = await apiFetch(`/api/tagihans?q=${encodeURIComponent(tagihanQ)}&status=${tagihanStatus}&unit_id=${tagihanUnit}`);
    } catch (e) {
      notify(e.message, 'error');
    }
  }

  async function loadPembayarans() {
    try {
      pembayarans = await apiFetch(`/api/pembayarans?unit_id=${lapUnit}`);
    } catch (e) {
      notify(e.message, 'error');
    }
  }

  async function loadAkuntansi() {
    try {
      const [ringkasan, keluar, voids] = await Promise.all([
        apiFetch(`/api/akuntansi/ringkasan?unit_id=${akUnit}&bulan=${akBulan}&tahun=${akTahun}`),
        apiFetch(`/api/pengeluarans?unit_id=${akUnit}`),
        apiFetch('/api/void-logs')
      ]);
      akData = ringkasan;
      pengeluarans = keluar || [];
      voidLogs = voids || [];
    } catch (e) {
      notify(e.message, 'error');
    }
  }

  async function loadSiswas() {
    try {
      siswas = await apiFetch(`/api/siswas?q=${encodeURIComponent(siswaQ)}&unit_id=${siswaUnit}&kelas_id=${siswaKelas}`);
    } catch (e) {
      notify(e.message, 'error');
    }
  }

  async function loadUsers() {
    try {
      usersList = await apiFetch('/api/users');
    } catch (e) {
      console.error(e);
    }
  }

  function switchTab(tab) {
    activeTab = tab;
    if (tab === 'dashboard') loadDashboard();
    if (tab === 'loket') { loadTagihans(); loadPembayarans(); }
    if (tab === 'akuntansi') loadAkuntansi();
    if (tab === 'siswa') { loadMasters(); loadSiswas(); }
    if (tab === 'kelas') loadMasters();
    if (tab === 'tagihan') loadMasters();
    if (tab === 'laporan') { loadPembayarans(); loadTagihans(); }
    if (tab === 'pengaturan') { loadMasters(); loadUsers(); }
  }

  function openBayar(t) {
    bayarModal = t;
    bayarNominal = t.sisa;
    bayarMetode = 'tunai';
    bayarCatatan = '';
  }

  async function submitBayar(e) {
    e.preventDefault();
    if (!bayarModal) return;
    bayarLoading = true;
    try {
      const res = await apiFetch('/api/pembayarans', {
        method: 'POST',
        body: JSON.stringify({
          tagihan_id: bayarModal.id,
          jumlah_bayar: Number(bayarNominal),
          metode: bayarMetode,
          catatan: bayarCatatan
        })
      });
      kwitansiModal = {
        nomor: res.nomor_kwitansi,
        nama: bayarModal.nama,
        nis: bayarModal.nis,
        unit: bayarModal.unit,
        kelas: bayarModal.kelas,
        jenis: bayarModal.jenis,
        periode: bayarModal.periode,
        jumlah: Number(bayarNominal),
        metode: bayarMetode,
        petugas: user?.name || 'Admin',
        tanggal: new Date().toLocaleString('id-ID')
      };
      bayarModal = null;
      notify('Pembayaran berhasil dicatat');
      await Promise.all([loadTagihans(), loadPembayarans(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    } finally {
      bayarLoading = false;
    }
  }

  async function submitVoid(e) {
    e.preventDefault();
    if (!voidModal) return;
    try {
      const res = await apiFetch(`/api/pembayarans/${voidModal.id}/void`, {
        method: 'POST',
        body: JSON.stringify({ alasan: voidAlasan })
      });
      voidModal = null;
      voidAlasan = '';
      notify(res.message);
      await Promise.all([loadPembayarans(), loadTagihans(), loadDashboard(), loadAkuntansi()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function submitKeluar(e) {
    e.preventDefault();
    try {
      const res = await apiFetch('/api/pengeluarans', {
        method: 'POST',
        body: JSON.stringify({
          unit_sekolah_id: keluarForm.unit_sekolah_id ? Number(keluarForm.unit_sekolah_id) : null,
          kategori: keluarForm.kategori,
          uraian: keluarForm.uraian,
          jumlah: Number(keluarForm.jumlah),
          metode: keluarForm.metode,
          tanggal: keluarForm.tanggal
        })
      });
      keluarForm = { ...keluarForm, uraian: '', jumlah: '' };
      notify(`Kas keluar dicatat (${res.nomor_bukti})`);
      await Promise.all([loadAkuntansi(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function deleteKeluar(pg) {
    if (!confirm(`Hapus bukti pengeluaran ${pg.nomor_bukti}?`)) return;
    try {
      await apiFetch(`/api/pengeluarans/${pg.id}`, { method: 'DELETE' });
      notify('Catatan pengeluaran dihapus');
      await Promise.all([loadAkuntansi(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  function openDiskon(t) {
    diskonModal = t;
    diskonNominal = t.diskon || 0;
    diskonKet = t.keterangan || '';
  }

  async function submitDiskon(e) {
    e.preventDefault();
    if (!diskonModal) return;
    try {
      await apiFetch(`/api/tagihans/${diskonModal.id}/diskon`, {
        method: 'PUT',
        body: JSON.stringify({ diskon: Number(diskonNominal), keterangan: diskonKet })
      });
      diskonModal = null;
      notify('Keringanan / diskon berhasil diterapkan');
      await Promise.all([loadTagihans(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function deleteTagihan(t) {
    if (!confirm(`Hapus tagihan ${t.jenis} milik ${t.nama}?`)) return;
    try {
      await apiFetch(`/api/tagihans/${t.id}`, { method: 'DELETE' });
      notify('Tagihan dihapus');
      await Promise.all([loadTagihans(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  function openSiswaModal(s = null) {
    if (s) {
      siswaForm = {
        id: s.id, nis: s.nis, nisn: s.nisn || '', nama: s.nama,
        jenis_kelamin: s.jenis_kelamin || 'L',
        unit_sekolah_id: s.unit_sekolah_id || '',
        kelas_id: s.kelas_id || '',
        nama_wali: s.nama_wali || '', no_hp: s.no_hp || '', alamat: s.alamat || '',
        status: s.status || 'aktif'
      };
    } else {
      siswaForm = {
        id: 0, nis: '', nisn: '', nama: '', jenis_kelamin: 'L',
        unit_sekolah_id: units[0]?.id || '', kelas_id: '',
        nama_wali: '', no_hp: '', alamat: '', status: 'aktif'
      };
    }
    siswaModal = true;
  }

  async function saveSiswa(e) {
    e.preventDefault();
    try {
      const payload = {
        ...siswaForm,
        unit_sekolah_id: siswaForm.unit_sekolah_id ? Number(siswaForm.unit_sekolah_id) : null,
        kelas_id: siswaForm.kelas_id ? Number(siswaForm.kelas_id) : null
      };
      if (siswaForm.id) {
        await apiFetch(`/api/siswas/${siswaForm.id}`, { method: 'PUT', body: JSON.stringify(payload) });
        notify('Data siswa diperbarui');
      } else {
        await apiFetch('/api/siswas', { method: 'POST', body: JSON.stringify(payload) });
        notify('Siswa baru ditambahkan');
      }
      siswaModal = false;
      await Promise.all([loadSiswas(), loadMasters(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function deleteSiswa(s) {
    if (!confirm(`Hapus data siswa "${s.nama}" (${s.nis})?`)) return;
    try {
      await apiFetch(`/api/siswas/${s.id}`, { method: 'DELETE' });
      notify('Siswa dihapus');
      await Promise.all([loadSiswas(), loadMasters(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function submitMutasi(e) {
    e.preventDefault();
    try {
      const res = await apiFetch('/api/siswas/mutasi-kelas', {
        method: 'POST',
        body: JSON.stringify({
          dari_kelas_id: Number(mutasiForm.dari_kelas_id),
          ke_kelas_id: Number(mutasiForm.ke_kelas_id || 0),
          mode: mutasiForm.mode
        })
      });
      mutasiModal = false;
      notify(res.message);
      await Promise.all([loadSiswas(), loadMasters(), loadDashboard()]);
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function saveKelas(e) {
    e.preventDefault();
    try {
      await apiFetch('/api/kelas', {
        method: 'POST',
        body: JSON.stringify({
          nama_kelas: kelasForm.nama_kelas,
          wali_kelas: kelasForm.wali_kelas,
          unit_sekolah_id: kelasForm.unit_sekolah_id ? Number(kelasForm.unit_sekolah_id) : null
        })
      });
      kelasModal = false;
      kelasForm = { nama_kelas: '', wali_kelas: '', unit_sekolah_id: '' };
      notify('Kelas baru berhasil dibuat');
      await loadMasters();
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function deleteKelas(k) {
    if (!confirm(`Hapus kelas "${k.nama_kelas}"?`)) return;
    try {
      await apiFetch(`/api/kelas/${k.id}`, { method: 'DELETE' });
      notify('Kelas dihapus');
      await loadMasters();
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function saveJenis(e) {
    e.preventDefault();
    try {
      await apiFetch('/api/jenis-pembayarans', {
        method: 'POST',
        body: JSON.stringify({
          nama: jenisForm.nama,
          nominal: Number(jenisForm.nominal),
          periode: jenisForm.periode
        })
      });
      jenisForm = { nama: '', nominal: '', periode: 'bulanan' };
      notify('Pos pembayaran berhasil ditambahkan');
      await loadMasters();
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function runGenerateTagihan(e) {
    e.preventDefault();
    genLoading = true;
    try {
      const res = await apiFetch('/api/tagihans/generate', {
        method: 'POST',
        body: JSON.stringify({
          jenis_pembayaran_id: Number(genForm.jenis_pembayaran_id),
          unit_sekolah_id: Number(genForm.unit_sekolah_id || 0),
          kelas_id: Number(genForm.kelas_id || 0),
          bulan: genForm.bulan,
          tahun: Number(genForm.tahun),
          nominal_override: Number(genForm.nominal_override || 0)
        })
      });
      notify(res.message);
      await loadDashboard();
    } catch (err) {
      notify(err.message, 'error');
    } finally {
      genLoading = false;
    }
  }

  async function saveTahunAjaran(e) {
    e.preventDefault();
    try {
      await apiFetch('/api/tahun-ajarans', {
        method: 'POST',
        body: JSON.stringify({ nama: taNama, aktif: taAktif })
      });
      taNama = '';
      notify('Tahun ajaran ditambahkan');
      await loadMasters();
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  async function setTahunAktif(id) {
    try {
      await apiFetch(`/api/tahun-ajarans/${id}/aktifkan`, { method: 'PUT' });
      notify('Tahun ajaran aktif diperbarui');
      await loadMasters();
    } catch (err) {
      notify(err.message, 'error');
    }
  }

  function downloadFile(csv, filename) {
    const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8;' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = filename;
    a.click();
    URL.revokeObjectURL(url);
  }

  function exportBKU() {
    let csv = 'Tanggal,Nomor Bukti,Unit,Uraian Transaksi,Akun/Metode,Debit (Masuk),Kredit (Keluar),Saldo Berjalan,Petugas\n';
    (akData.buku_kas || []).forEach(b => {
      csv += `"${b.tanggal}","${b.nomor_bukti}","${b.unit}","${b.uraian}","${b.metode}",${b.debit},${b.kredit},${b.saldo},"${b.petugas}"\n`;
    });
    downloadFile(csv, `Buku-Kas-Umum-${new Date().toISOString().slice(0,10)}.csv`);
  }

  function exportCSV() {
    let csv = '';
    let filename = '';
    if (lapJenis === 'pemasukan') {
      csv = 'No Kwitansi,Tanggal,NIS,Nama Siswa,Unit,Kelas,Jenis Pembayaran,Periode,Nominal,Metode,Petugas\n';
      pembayarans.forEach(p => {
        csv += `"${p.nomor_kwitansi}","${p.tanggal}","${p.nis}","${p.nama}","${p.unit}","${p.kelas}","${p.jenis}","${p.periode}",${p.jumlah_bayar},"${p.metode}","${p.diterima_oleh}"\n`;
      });
      filename = `Laporan-Kas-Masuk-${new Date().toISOString().slice(0,10)}.csv`;
    } else {
      csv = 'NIS,Nama Siswa,Unit,Kelas,Jenis Tagihan,Periode,Tagihan Akhir,Terbayar,Sisa Tunggakan,Status\n';
      tagihans.filter(t => t.status !== 'lunas').forEach(t => {
        csv += `"${t.nis}","${t.nama}","${t.unit}","${t.kelas}","${t.jenis}","${t.periode}",${t.target},${t.terbayar},${t.sisa},"${t.status}"\n`;
      });
      filename = `Laporan-Tunggakan-${new Date().toISOString().slice(0,10)}.csv`;
    }
    downloadFile(csv, filename);
  }

  onMount(async () => {
    const savedToken = localStorage.getItem('sisfo_token');
    const savedUser = localStorage.getItem('sisfo_user');
    if (savedToken && savedUser) {
      token = savedToken;
      user = JSON.parse(savedUser);
      await initAll();
    }
  });

  onDestroy(() => {
    if (syncTimer) clearInterval(syncTimer);
  });

  $: filteredKelasForSiswaForm = siswaForm.unit_sekolah_id
    ? kelasList.filter(k => Number(k.unit_sekolah_id) === Number(siswaForm.unit_sekolah_id))
    : kelasList;

  $: filteredKelasForGenForm = Number(genForm.unit_sekolah_id) > 0
    ? kelasList.filter(k => Number(k.unit_sekolah_id) === Number(genForm.unit_sekolah_id))
    : kelasList;

  $: activeTA = tahunAjarans.find(t => t.aktif)?.nama || '2026/2027';

  const navItems = [
    { id: 'dashboard', label: 'Ringkasan', short: 'Home', icon: 'M3 13h8V3H3v10zm0 8h8v-6H3v6zm10 0h8V11h-8v10zm0-18v6h8V3h-8z' },
    { id: 'loket', label: 'Loket & Kasir', short: 'Loket', icon: 'M20 4H4c-1.11 0-1.99.89-1.99 2L2 18c0 1.11.89 2 2 2h16c1.11 0 2-.89 2-2V6c0-1.11-.89-2-2-2zm0 14H4v-6h16v6zm0-10H4V6h16v2z' },
    { id: 'akuntansi', label: 'Kas & Pembukuan', short: 'Kas/BKU', icon: 'M11.8 10.9c-2.27-.59-3-1.2-3-2.15 0-1.09 1.01-1.85 2.7-1.85 1.78 0 2.44.85 2.5 2.1h2.21c-.07-1.72-1.12-3.3-3.21-3.81V3h-3v2.16c-1.94.42-3.5 1.68-3.5 3.61 0 2.31 1.91 3.46 4.7 4.13 2.5.6 3 1.48 3 2.41 0 .69-.49 1.79-2.7 1.79-2.06 0-2.87-.92-2.98-2.1h-2.2c.12 2.19 1.76 3.42 3.68 3.83V21h3v-2.15c1.95-.37 3.5-1.5 3.5-3.55 0-2.84-2.43-3.81-4.7-4.4z' },
    { id: 'siswa', label: 'Data Siswa', short: 'Siswa', icon: 'M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z' },
    { id: 'kelas', label: 'Kelas & Unit', short: 'Kelas', icon: 'M5 13.18v4L12 21l7-3.82v-4L12 17l-7-3.82zM12 3L1 9l11 6 9-4.91V17h2V9L12 3z' },
    { id: 'tagihan', label: 'Master Tagihan', short: 'Tagihan', icon: 'M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z' },
    { id: 'laporan', label: 'Laporan & Ekspor', short: 'Laporan', icon: 'M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zM9 17H7v-7h2v7zm4 0h-2V7h2v10zm4 0h-2v-4h2v4z' },
    { id: 'pengaturan', label: 'Pengaturan', short: 'Akun', icon: 'M19.14 12.94c.04-.3.06-.61.06-.94 0-.32-.02-.64-.07-.94l2.03-1.58a.49.49 0 0 0 .12-.61l-1.92-3.32a.488.488 0 0 0-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54a.484.484 0 0 0-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58a.49.49 0 0 0-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z' }
  ];
</script>

<svelte:head>
  <title>SISFO Keuangan & Akuntansi — YPI Miftahul Khoirot</title>
</svelte:head>

{#if toast.show}
  <div class="fixed top-4 right-4 z-50 px-4 py-3 rounded-xl shadow-lg text-xs font-semibold text-white flex items-center gap-2 transition-all {toast.type === 'error' ? 'bg-rose-600' : 'bg-emerald-600'}">
    <span>{toast.type === 'error' ? '!' : '✓'}</span>
    <span>{toast.text}</span>
  </div>
{/if}

{#if !token}
  <!-- CLEAN MINIMAL LOGIN -->
  <div class="min-h-screen bg-slate-50 flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-white rounded-3xl border border-slate-200/80 shadow-xl shadow-slate-200/50 overflow-hidden">
      <div class="px-8 pt-8 pb-6 border-b border-slate-100">
        <div class="flex items-center gap-3.5">
          <div class="w-11 h-11 rounded-2xl bg-emerald-600 text-white flex items-center justify-center font-extrabold text-base shadow-md shadow-emerald-600/20">MK</div>
          <div>
            <h1 class="text-lg font-bold text-slate-900 tracking-tight">SISFO Keuangan</h1>
            <p class="text-xs text-slate-500">YPI Miftahul Khoirot Branjang</p>
          </div>
        </div>
        <div class="mt-4 inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 text-[11px] font-semibold">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
          Sistem Akuntansi & Pembayaran Terpadu
        </div>
      </div>

      <form on:submit={handleLogin} class="p-8 space-y-5">
        {#if loginError}
          <div class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-medium">
            {loginError}
          </div>
        {/if}

        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1.5">Email Petugas</label>
          <input type="email" bind:value={email} required placeholder="admin@miftahulkhoirot.sch.id"
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50/50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1.5">Kata Sandi</label>
          <div class="relative">
            <input type={showPass ? 'text' : 'password'} bind:value={password} required placeholder="••••••••"
              class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50/50 focus:bg-white pr-14 focus:outline-none focus:ring-2 focus:ring-emerald-500/30 focus:border-emerald-600 transition" />
            <button type="button" on:click={() => showPass = !showPass}
              class="absolute right-3.5 top-1/2 -translate-y-1/2 text-xs font-semibold text-slate-400 hover:text-emerald-600">
              {showPass ? 'Tutup' : 'Lihat'}
            </button>
          </div>
        </div>

        <button type="submit" disabled={loginLoading}
          class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-md shadow-emerald-600/20 transition disabled:opacity-50">
          {loginLoading ? 'Memverifikasi...' : 'Masuk ke Portal'}
        </button>
      </form>
    </div>
  </div>
{:else}
  <!-- CLEAN LIGHT + EMERALD GREEN SHELL -->
  <div class="min-h-screen bg-[#F8FAFC] text-slate-800 flex flex-col md:flex-row pb-20 md:pb-0">
    <!-- CLEAN WHITE SIDEBAR -->
    <aside class="hidden md:flex md:w-64 md:flex-col md:fixed md:inset-y-0 bg-white border-r border-slate-200/90 z-30">
      <div class="px-6 py-5 border-b border-slate-100 flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-emerald-600 text-white font-extrabold text-sm flex items-center justify-center shadow-sm shadow-emerald-600/20">MK</div>
        <div>
          <div class="font-bold text-sm text-slate-900 leading-tight">SISFO Keuangan</div>
          <div class="text-[11px] text-emerald-600 font-medium">TA {activeTA}</div>
        </div>
      </div>

      <nav class="flex-1 px-3 py-4 space-y-1 overflow-y-auto">
        {#each navItems as item}
          <button on:click={() => switchTab(item.id)}
            class="w-full flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-[13px] font-semibold transition {activeTab === item.id ? 'bg-emerald-50 text-emerald-700 border border-emerald-200/70' : 'text-slate-600 hover:bg-slate-50 hover:text-slate-900'}">
            <svg class="w-4 h-4 shrink-0 {activeTab === item.id ? 'text-emerald-600' : 'text-slate-400'}" fill="currentColor" viewBox="0 0 24 24"><path d={item.icon}/></svg>
            <span>{item.label}</span>
          </button>
        {/each}
      </nav>

      <div class="p-4 border-t border-slate-100">
        <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/60">
          <div class="text-xs font-bold text-slate-800 truncate">{user?.name}</div>
          <div class="text-[10px] font-semibold text-emerald-600 uppercase tracking-wider mt-0.5">{(user?.roles || ['Admin']).join(', ')}</div>
          <button on:click={logout} class="mt-2.5 w-full py-1.5 rounded-lg bg-white border border-slate-200 hover:border-rose-300 hover:text-rose-600 text-slate-600 text-xs font-semibold transition">
            Keluar
          </button>
        </div>
      </div>
    </aside>

    <!-- CONTENT WRAPPER -->
    <div class="flex-1 md:pl-64 flex flex-col min-w-0">
      <header class="sticky top-0 z-20 bg-white/95 backdrop-blur border-b border-slate-200/80 px-4 md:px-8 py-3.5 flex items-center justify-between gap-4">
        <div class="flex items-center gap-2.5 md:hidden">
          <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white font-bold text-xs flex items-center justify-center">MK</div>
          <div>
            <div class="font-bold text-sm text-slate-900 leading-none">SISFO Keuangan</div>
            <div class="text-[10px] text-emerald-600 font-medium mt-0.5">TA {activeTA}</div>
          </div>
        </div>

        <div class="hidden md:flex items-center gap-2">
          <h2 class="text-base font-bold text-slate-900">{navItems.find(n => n.id === activeTab)?.label}</h2>
        </div>

        <div class="flex items-center gap-2.5">
          <span class="inline-flex items-center gap-1.5 text-[11px] font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200/80 px-3 py-1 rounded-full">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
            Live • {lastSync}
          </span>
          <button on:click={logout} class="md:hidden px-2.5 py-1 rounded-lg border border-slate-200 text-xs font-semibold text-rose-600">
            Keluar
          </button>
        </div>
      </header>

      <main class="p-4 md:p-8 max-w-7xl w-full mx-auto space-y-6">
        <!-- 1. DASHBOARD RINGKASAN -->
        {#if activeTab === 'dashboard'}
          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
            <div>
              <div class="flex items-center gap-2.5">
                <h3 class="text-base font-bold text-slate-900">Ikhtisar Keuangan & Arus Kas</h3>
                <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">{dash.periode}</span>
              </div>
              <p class="text-xs text-slate-500 mt-1">Ringkasan pendapatan tagihan, kas keluar operasional, dan surplus/defisit periode berjalan</p>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <select bind:value={bulan} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white text-slate-700">
                {#each bulanList as b}<option value={b.id}>{b.nama}</option>{/each}
              </select>
              <select bind:value={tahun} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white text-slate-700">
                {#each [2025, 2026, 2027] as t}<option value={t}>{t}</option>{/each}
              </select>
              <select bind:value={unitFilter} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white text-slate-700">
                <option value={0}>Semua Unit</option>
                {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
              </select>
              <button on:click={() => { autoSync = !autoSync; }}
                class="px-3.5 py-2 rounded-xl text-xs font-semibold border transition {autoSync ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-600 border-slate-200'}">
                Auto-Sync {autoSync ? 'ON' : 'OFF'}
              </button>
            </div>
          </div>

          <!-- KPI CARDS -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Kas Masuk (Periode)</div>
              <div class="text-2xl font-extrabold text-emerald-600 mt-2 tabular-nums">{rp(dash.kas_bulan_ini)}</div>
              <div class="text-xs text-slate-500 mt-2">Hari ini: <strong class="text-slate-700">{rp(dash.kas_hari_ini)}</strong></div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Kas Keluar / Beban</div>
              <div class="text-2xl font-extrabold text-rose-600 mt-2 tabular-nums">{rp(dash.keluar_bulan_ini)}</div>
              <div class="text-xs text-slate-500 mt-2">Surplus/Defisit: <strong class="{dash.surplus_bulan_ini >= 0 ? 'text-emerald-700' : 'text-rose-600'}">{rp(dash.surplus_bulan_ini)}</strong></div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="flex items-center justify-between">
                <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Realisasi Tagihan</div>
                <span class="px-2 py-0.5 rounded-md text-xs font-bold bg-emerald-50 text-emerald-700">{dash.persentase}%</span>
              </div>
              <div class="text-2xl font-extrabold text-slate-900 mt-2 tabular-nums">{rp(dash.realisasi)}</div>
              <div class="w-full h-1.5 bg-slate-100 rounded-full mt-3 overflow-hidden">
                <div class="h-full bg-emerald-500 rounded-full transition-all duration-500" style="width: {Math.min(100, dash.persentase)}%"></div>
              </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Piutang Siswa (Tunggakan)</div>
              <div class="text-2xl font-extrabold text-amber-600 mt-2 tabular-nums">{rp(dash.total_tunggakan_all)}</div>
              <div class="text-xs text-slate-500 mt-2">{dash.siswa_aktif} siswa aktif terdata</div>
            </div>
          </div>

          <!-- PER UNIT PROGRESS -->
          <div class="bg-white rounded-2xl border border-slate-200/80 p-6">
            <h4 class="text-sm font-bold text-slate-900 mb-4">Kolektibilitas per Unit Pendidikan</h4>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              {#each dash.units || [] as u}
                <div class="p-4 rounded-2xl border border-slate-200/70 bg-slate-50/40 hover:border-emerald-300 transition">
                  <div class="flex items-start justify-between gap-2">
                    <div>
                      <div class="font-bold text-sm text-slate-900">{u.nama}</div>
                      <div class="text-xs text-slate-500 mt-0.5">{u.siswa} siswa aktif • Target {rp(u.target)}</div>
                    </div>
                    <span class="text-sm font-extrabold text-emerald-600">{u.persen}%</span>
                  </div>
                  <div class="w-full h-1.5 bg-slate-200/80 rounded-full my-3 overflow-hidden">
                    <div class="h-full bg-emerald-500 rounded-full" style="width: {Math.min(100, u.persen)}%"></div>
                  </div>
                  <div class="flex justify-between text-xs font-medium">
                    <span class="text-emerald-700">Masuk: {rp(u.masuk)}</span>
                    <span class="text-slate-500">Sisa: {rp(u.sisa)}</span>
                  </div>
                </div>
              {/each}
            </div>
          </div>

        <!-- 2. LOKET PEMBAYARAN -->
        {:else if activeTab === 'loket'}
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="inline-flex rounded-xl bg-white border border-slate-200 p-1">
              <button on:click={() => { loketSubTab = 'tagihan'; loadTagihans(); }}
                class="px-4 py-1.5 rounded-lg text-xs font-bold transition {loketSubTab === 'tagihan' ? 'bg-emerald-600 text-white' : 'text-slate-600 hover:text-slate-900'}">
                Tagihan Siswa
              </button>
              <button on:click={() => { loketSubTab = 'riwayat'; loadPembayarans(); }}
                class="px-4 py-1.5 rounded-lg text-xs font-bold transition {loketSubTab === 'riwayat' ? 'bg-emerald-600 text-white' : 'text-slate-600 hover:text-slate-900'}">
                Riwayat & Kwitansi
              </button>
            </div>
          </div>

          {#if loketSubTab === 'tagihan'}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 space-y-4">
              <div class="flex flex-col sm:flex-row gap-3">
                <input type="text" bind:value={tagihanQ} on:input={loadTagihans} placeholder="Cari nama siswa atau NIS..."
                  class="flex-1 px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:border-emerald-500" />
                <select bind:value={tagihanUnit} on:change={loadTagihans} class="px-3.5 py-2.5 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                  <option value={0}>Semua Unit</option>
                  {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                </select>
                <select bind:value={tagihanStatus} on:change={loadTagihans} class="px-3.5 py-2.5 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                  <option value="">Semua Status</option>
                  <option value="belum_lunas">Belum Lunas</option>
                  <option value="cicilan">Cicilan</option>
                  <option value="lunas">Lunas</option>
                </select>
              </div>

              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                      <th class="py-3 px-3">Siswa</th>
                      <th class="py-3 px-3">Unit / Kelas</th>
                      <th class="py-3 px-3">Jenis Tagihan</th>
                      <th class="py-3 px-3 text-right">Tagihan</th>
                      <th class="py-3 px-3 text-right">Sisa</th>
                      <th class="py-3 px-3 text-center">Status</th>
                      <th class="py-3 px-3 text-right">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    {#each tagihans as t}
                      <tr class="hover:bg-slate-50/80">
                        <td class="py-3 px-3">
                          <div class="font-bold text-slate-900">{t.nama}</div>
                          <div class="text-xs text-slate-500">NIS: {t.nis}</div>
                        </td>
                        <td class="py-3 px-3 text-xs">
                          <div class="font-semibold text-slate-700">{t.unit}</div>
                          <div class="text-slate-500">{t.kelas}</div>
                        </td>
                        <td class="py-3 px-3">
                          <div class="font-medium text-slate-800">{t.jenis}</div>
                          <div class="text-xs text-slate-500">{t.periode} {#if t.diskon > 0}<span class="text-emerald-600 font-semibold">(Potongan {rp(t.diskon)})</span>{/if}</div>
                        </td>
                        <td class="py-3 px-3 text-right tabular-nums text-slate-600">{rp(t.target)}</td>
                        <td class="py-3 px-3 text-right tabular-nums font-bold text-slate-900">{rp(t.sisa)}</td>
                        <td class="py-3 px-3 text-center">
                          <span class="px-2.5 py-1 rounded-full text-[10px] font-bold {t.status === 'lunas' ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : t.status === 'cicilan' ? 'bg-amber-50 text-amber-700 border border-amber-200' : 'bg-rose-50 text-rose-700 border border-rose-200'}">
                            {t.status === 'lunas' ? 'LUNAS' : t.status === 'cicilan' ? 'CICILAN' : 'BELUM LUNAS'}
                          </span>
                        </td>
                        <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
                          {#if t.status !== 'lunas'}
                            <button on:click={() => openDiskon(t)} class="px-2.5 py-1.5 rounded-lg border border-slate-200 hover:border-emerald-500 text-slate-600 text-xs font-semibold">
                              Diskon
                            </button>
                            <button on:click={() => openBayar(t)} class="px-3.5 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                              Bayar
                            </button>
                          {:else}
                            <span class="text-xs text-emerald-600 font-semibold">✓ Lunas</span>
                          {/if}
                          {#if t.terbayar === 0}
                            <button on:click={() => deleteTagihan(t)} title="Hapus Tagihan" class="px-2 py-1.5 rounded-lg text-rose-500 hover:bg-rose-50 text-xs font-bold">✕</button>
                          {/if}
                        </td>
                      </tr>
                    {:else}
                      <tr><td colspan="7" class="py-10 text-center text-slate-400 text-sm">Tidak ada tagihan ditemukan.</td></tr>
                    {/each}
                  </tbody>
                </table>
              </div>
            </div>
          {:else}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 overflow-x-auto">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-3 px-3">No. Kwitansi</th>
                    <th class="py-3 px-3">Waktu</th>
                    <th class="py-3 px-3">Siswa</th>
                    <th class="py-3 px-3">Pembayaran</th>
                    <th class="py-3 px-3 text-right">Nominal</th>
                    <th class="py-3 px-3">Metode</th>
                    <th class="py-3 px-3 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each pembayarans as p}
                    <tr class="hover:bg-slate-50/80">
                      <td class="py-3 px-3 font-mono text-xs font-bold text-emerald-700">{p.nomor_kwitansi}</td>
                      <td class="py-3 px-3 text-xs text-slate-500">{p.tanggal}</td>
                      <td class="py-3 px-3">
                        <div class="font-bold text-slate-900">{p.nama}</div>
                        <div class="text-xs text-slate-500">{p.unit} • {p.kelas}</div>
                      </td>
                      <td class="py-3 px-3 text-xs">{p.jenis} ({p.periode})</td>
                      <td class="py-3 px-3 text-right font-bold text-emerald-700 tabular-nums">{rp(p.jumlah_bayar)}</td>
                      <td class="py-3 px-3 text-xs uppercase text-slate-600">{p.metode}</td>
                      <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
                        <button on:click={() => kwitansiModal = { nomor: p.nomor_kwitansi, nama: p.nama, nis: p.nis, unit: p.unit, kelas: p.kelas, jenis: p.jenis, periode: p.periode, jumlah: p.jumlah_bayar, metode: p.metode, petugas: p.diterima_oleh, tanggal: p.tanggal }}
                          class="px-3 py-1 rounded-lg border border-slate-200 hover:border-emerald-500 text-xs font-semibold text-slate-700">
                          Cetak
                        </button>
                        <button on:click={() => { voidModal = p; voidAlasan = ''; }}
                          class="px-2.5 py-1 rounded-lg border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-semibold">
                          Void
                        </button>
                      </td>
                    </tr>
                  {:else}
                    <tr><td colspan="7" class="py-10 text-center text-slate-400">Belum ada riwayat transaksi.</td></tr>
                  {/each}
                </tbody>
              </table>
            </div>
          {/if}

        <!-- 3. KAS & PEMBUKUAN (AKUNTANSI YAYASAN) -->
        {:else if activeTab === 'akuntansi'}
          <!-- POSISI SALDO KAS & ASET LANCAR -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Saldo Kas Tunai (Loket)</div>
              <div class="text-2xl font-extrabold text-slate-900 mt-2 tabular-nums">{rp(akData.saldo_tunai)}</div>
              <div class="text-xs text-slate-500 mt-1.5">Fisik uang tunai di bendahara</div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Saldo Bank / Non-Tunai</div>
              <div class="text-2xl font-extrabold text-sky-700 mt-2 tabular-nums">{rp(akData.saldo_bank)}</div>
              <div class="text-xs text-slate-500 mt-1.5">Mutasi transfer & QRIS</div>
            </div>

            <div class="bg-white rounded-2xl border border-emerald-200 bg-emerald-50/30 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-emerald-700">Total Kas Likuid</div>
              <div class="text-2xl font-extrabold text-emerald-700 mt-2 tabular-nums">{rp(akData.total_kas)}</div>
              <div class="text-xs text-emerald-600 mt-1.5">Tunai + Rekening Bank</div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Total Aset Lancar + Piutang</div>
              <div class="text-2xl font-extrabold text-slate-900 mt-2 tabular-nums">{rp(akData.total_aset_lancar)}</div>
              <div class="text-xs text-amber-700 mt-1.5">Termasuk piutang: {rp(akData.total_piutang)}</div>
            </div>
          </div>

          <!-- FILTER & SUB-NAV AKUNTANSI -->
          <div class="bg-white rounded-2xl border border-slate-200/80 p-4 flex flex-col lg:flex-row lg:items-center justify-between gap-3">
            <div class="flex flex-wrap gap-1.5">
              <button on:click={() => akSubTab = 'bku'} class="px-3.5 py-2 rounded-xl text-xs font-bold transition {akSubTab === 'bku' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'}">
                Buku Kas Umum (BKU)
              </button>
              <button on:click={() => akSubTab = 'keluar'} class="px-3.5 py-2 rounded-xl text-xs font-bold transition {akSubTab === 'keluar' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'}">
                Pengeluaran Kas
              </button>
              <button on:click={() => akSubTab = 'surplus'} class="px-3.5 py-2 rounded-xl text-xs font-bold transition {akSubTab === 'surplus' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'}">
                Surplus / Defisit
              </button>
              <button on:click={() => akSubTab = 'void'} class="px-3.5 py-2 rounded-xl text-xs font-bold transition {akSubTab === 'void' ? 'bg-emerald-600 text-white' : 'bg-slate-100 text-slate-600'}">
                Audit Void ({voidLogs.length})
              </button>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <select bind:value={akUnit} on:change={loadAkuntansi} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                <option value={0}>Semua Unit / Yayasan</option>
                {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
              </select>
              <select bind:value={akBulan} on:change={loadAkuntansi} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                <option value={0}>Semua Bulan</option>
                {#each bulanList as b}<option value={b.id}>{b.nama}</option>{/each}
              </select>
              <select bind:value={akTahun} on:change={loadAkuntansi} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                {#each [2025, 2026, 2027] as t}<option value={t}>{t}</option>{/each}
              </select>
            </div>
          </div>

          {#if akSubTab === 'bku'}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 space-y-4">
              <div class="flex items-center justify-between">
                <div>
                  <h3 class="text-sm font-bold text-slate-900">Buku Kas Umum (Debit / Kredit / Saldo Berjalan)</h3>
                  <p class="text-xs text-slate-500">Mutasi kronologis penerimaan tagihan siswa dan pengeluaran operasional</p>
                </div>
                <button on:click={exportBKU} class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                  Ekspor BKU (.CSV)
                </button>
              </div>

              <div class="overflow-x-auto">
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                      <th class="py-3 px-3">Tanggal</th>
                      <th class="py-3 px-3">No. Bukti</th>
                      <th class="py-3 px-3">Unit</th>
                      <th class="py-3 px-3">Uraian Transaksi</th>
                      <th class="py-3 px-3">Akun</th>
                      <th class="py-3 px-3 text-right">Debit (Masuk)</th>
                      <th class="py-3 px-3 text-right">Kredit (Keluar)</th>
                      <th class="py-3 px-3 text-right">Saldo</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    {#each akData.buku_kas || [] as b}
                      <tr class="hover:bg-slate-50/80">
                        <td class="py-2.5 px-3 text-xs text-slate-500 whitespace-nowrap">{b.tanggal}</td>
                        <td class="py-2.5 px-3 font-mono text-xs font-bold {b.debit > 0 ? 'text-emerald-700' : 'text-rose-600'}">{b.nomor_bukti}</td>
                        <td class="py-2.5 px-3 text-xs text-slate-600">{b.unit}</td>
                        <td class="py-2.5 px-3 text-xs font-medium text-slate-800">{b.uraian}</td>
                        <td class="py-2.5 px-3 text-xs uppercase text-slate-500">{b.metode}</td>
                        <td class="py-2.5 px-3 text-right font-bold text-emerald-600 tabular-nums">{b.debit > 0 ? rp(b.debit) : '-'}</td>
                        <td class="py-2.5 px-3 text-right font-bold text-rose-600 tabular-nums">{b.kredit > 0 ? rp(b.kredit) : '-'}</td>
                        <td class="py-2.5 px-3 text-right font-extrabold text-slate-900 tabular-nums">{rp(b.saldo)}</td>
                      </tr>
                    {:else}
                      <tr><td colspan="8" class="py-10 text-center text-slate-400 text-sm">Belum ada mutasi kas pada periode ini.</td></tr>
                    {/each}
                  </tbody>
                </table>
              </div>
            </div>

          {:else if akSubTab === 'keluar'}
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
              <div class="bg-white rounded-2xl border border-slate-200/80 p-6">
                <h3 class="text-base font-bold text-slate-900">Catat Kas Keluar</h3>
                <p class="text-xs text-slate-500 mt-1 mb-4">Pengeluaran operasional sekolah / honorarium GTK</p>

                <form on:submit={submitKeluar} class="space-y-3.5 text-sm">
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Unit Beban</label>
                    <select bind:value={keluarForm.unit_sekolah_id} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
                      <option value="">Yayasan Pusat (Umum)</option>
                      {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Pos / Kategori Beban</label>
                    <select bind:value={keluarForm.kategori} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
                      {#each kategoriKeluarList as k}<option value={k}>{k}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Uraian Pengeluaran *</label>
                    <input type="text" bind:value={keluarForm.uraian} required placeholder="Contoh: Pembayaran WiFi & Listrik Bulan Ini"
                      class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200" />
                  </div>
                  <div class="grid grid-cols-2 gap-3">
                    <div>
                      <label class="block text-xs font-bold text-slate-600 mb-1">Nominal (Rp) *</label>
                      <input type="number" bind:value={keluarForm.jumlah} min="1" required placeholder="250000"
                        class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 font-bold" />
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-600 mb-1">Sumber Kas</label>
                      <select bind:value={keluarForm.metode} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
                        <option value="tunai">Kas Tunai</option>
                        <option value="transfer">Transfer Bank</option>
                      </select>
                    </div>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Tanggal Transaksi</label>
                    <input type="date" bind:value={keluarForm.tanggal} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200" />
                  </div>
                  <button type="submit" class="w-full py-3 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs shadow-sm">
                    Simpan Bukti Kas Keluar
                  </button>
                </form>
              </div>

              <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200/80 p-5 overflow-x-auto">
                <h3 class="text-sm font-bold text-slate-900 mb-4">Daftar Bukti Kas Keluar</h3>
                <table class="w-full text-left border-collapse text-sm">
                  <thead>
                    <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                      <th class="py-2.5 px-3">No. Bukti</th>
                      <th class="py-2.5 px-3">Tanggal</th>
                      <th class="py-2.5 px-3">Kategori & Uraian</th>
                      <th class="py-2.5 px-3 text-right">Jumlah</th>
                      <th class="py-2.5 px-3 text-right">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    {#each pengeluarans as pg}
                      <tr class="hover:bg-slate-50/80">
                        <td class="py-2.5 px-3 font-mono text-xs font-bold text-rose-600">{pg.nomor_bukti}</td>
                        <td class="py-2.5 px-3 text-xs text-slate-500">{pg.tanggal}</td>
                        <td class="py-2.5 px-3">
                          <div class="text-xs font-bold text-slate-800">{pg.kategori} <span class="font-normal text-emerald-700">({pg.unit})</span></div>
                          <div class="text-xs text-slate-500">{pg.uraian}</div>
                        </td>
                        <td class="py-2.5 px-3 text-right font-bold text-rose-600 tabular-nums">{rp(pg.jumlah)}</td>
                        <td class="py-2.5 px-3 text-right">
                          <button on:click={() => deleteKeluar(pg)} class="text-xs text-rose-500 hover:underline font-semibold">Hapus</button>
                        </td>
                      </tr>
                    {:else}
                      <tr><td colspan="5" class="py-10 text-center text-slate-400 text-xs">Belum ada catatan pengeluaran kas.</td></tr>
                    {/each}
                  </tbody>
                </table>
              </div>
            </div>

          {:else if akSubTab === 'surplus'}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 space-y-6">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-4">
                <div>
                  <h3 class="text-base font-bold text-slate-900">Laporan Aktivitas (Surplus / Defisit Yayasan)</h3>
                  <p class="text-xs text-slate-500">Perbandingan realisasi pendapatan pendidikan terhadap beban operasional</p>
                </div>
                <div class="px-4 py-2 rounded-xl font-extrabold text-sm {akData.surplus_defisit >= 0 ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-rose-50 text-rose-700 border border-rose-200'}">
                  {akData.surplus_defisit >= 0 ? 'SURPLUS: ' : 'DEFISIT: '} {rp(akData.surplus_defisit)}
                </div>
              </div>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="border border-slate-200/80 rounded-2xl p-4">
                  <div class="text-xs font-bold uppercase tracking-wider text-emerald-700 mb-3">A. Pendapatan (Kas Masuk)</div>
                  <div class="divide-y divide-slate-100 text-sm">
                    {#each akData.pendapatan_pos || [] as p}
                      <div class="py-2.5 flex justify-between">
                        <span class="text-slate-700">{p.pos}</span>
                        <strong class="tabular-nums text-slate-900">{rp(p.jumlah)}</strong>
                      </div>
                    {:else}
                      <div class="py-4 text-xs text-slate-400">Belum ada pendapatan pada filter ini.</div>
                    {/each}
                    <div class="pt-3 flex justify-between font-extrabold text-emerald-700">
                      <span>Total Pendapatan</span>
                      <span class="tabular-nums">{rp(akData.total_pendapatan_periode)}</span>
                    </div>
                  </div>
                </div>

                <div class="border border-slate-200/80 rounded-2xl p-4">
                  <div class="text-xs font-bold uppercase tracking-wider text-rose-700 mb-3">B. Beban & Pengeluaran</div>
                  <div class="divide-y divide-slate-100 text-sm">
                    {#each akData.beban_kategori || [] as b}
                      <div class="py-2.5 flex justify-between">
                        <span class="text-slate-700">{b.kategori}</span>
                        <strong class="tabular-nums text-slate-900">{rp(b.jumlah)}</strong>
                      </div>
                    {:else}
                      <div class="py-4 text-xs text-slate-400">Belum ada pengeluaran pada filter ini.</div>
                    {/each}
                    <div class="pt-3 flex justify-between font-extrabold text-rose-700">
                      <span>Total Beban</span>
                      <span class="tabular-nums">{rp(akData.total_beban_periode)}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          {:else if akSubTab === 'void'}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 overflow-x-auto">
              <h3 class="text-sm font-bold text-slate-900 mb-3">Jejak Audit Pembatalan Kwitansi (Void Trail)</h3>
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-2.5 px-3">Waktu Void</th>
                    <th class="py-2.5 px-3">No. Kwitansi</th>
                    <th class="py-2.5 px-3">Siswa & Pos</th>
                    <th class="py-2.5 px-3 text-right">Nominal</th>
                    <th class="py-2.5 px-3">Alasan Pembatalan</th>
                    <th class="py-2.5 px-3">Oleh</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each voidLogs as v}
                    <tr>
                      <td class="py-2.5 px-3 text-xs text-slate-500">{v.tanggal}</td>
                      <td class="py-2.5 px-3 font-mono text-xs font-bold text-rose-600">{v.nomor_kwitansi}</td>
                      <td class="py-2.5 px-3 text-xs"><strong>{v.siswa_nama}</strong> ({v.jenis_tagihan})</td>
                      <td class="py-2.5 px-3 text-right font-bold tabular-nums">{rp(v.jumlah)}</td>
                      <td class="py-2.5 px-3 text-xs text-slate-700">{v.alasan}</td>
                      <td class="py-2.5 px-3 text-xs text-slate-500">{v.dibatalkan_oleh}</td>
                    </tr>
                  {:else}
                    <tr><td colspan="6" class="py-8 text-center text-xs text-slate-400">Belum ada riwayat pembatalan kwitansi.</td></tr>
                  {/each}
                </tbody>
              </table>
            </div>
          {/if}

        <!-- 4. DATA SISWA -->
        {:else if activeTab === 'siswa'}
          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 space-y-4">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
              <div class="flex flex-wrap items-center gap-2 flex-1">
                <input type="text" bind:value={siswaQ} on:input={loadSiswas} placeholder="Cari nama, NIS, atau NISN..."
                  class="w-full sm:w-60 px-4 py-2 rounded-xl border border-slate-200 text-sm focus:outline-none focus:border-emerald-500" />
                <select bind:value={siswaUnit} on:change={() => { siswaKelas = 0; loadSiswas(); }} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                  <option value={0}>Semua Unit</option>
                  {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                </select>
                <select bind:value={siswaKelas} on:change={loadSiswas} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                  <option value={0}>Semua Kelas</option>
                  {#each kelasList.filter(k => siswaUnit === 0 || Number(k.unit_sekolah_id) === Number(siswaUnit)) as k}
                    <option value={k.id}>{k.unit} - {k.nama_kelas}</option>
                  {/each}
                </select>
              </div>
              <div class="flex items-center gap-2">
                <button on:click={() => { mutasiForm = { dari_kelas_id: kelasList[0]?.id || '', ke_kelas_id: '', mode: 'naik' }; mutasiModal = true; }}
                  class="px-3.5 py-2 rounded-xl border border-emerald-200 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 text-xs font-bold">
                  Kenaikan Kelas
                </button>
                <button on:click={() => openSiswaModal()} class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
                  + Tambah Siswa
                </button>
              </div>
            </div>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-3 px-3">NIS / NISN</th>
                    <th class="py-3 px-3">Nama Lengkap</th>
                    <th class="py-3 px-3">L/P</th>
                    <th class="py-3 px-3">Unit & Kelas</th>
                    <th class="py-3 px-3">Wali / No. HP</th>
                    <th class="py-3 px-3 text-center">Status</th>
                    <th class="py-3 px-3 text-right">Aksi</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each siswas as s}
                    <tr class="hover:bg-slate-50/80">
                      <td class="py-3 px-3 font-mono text-xs">
                        <div class="font-bold text-slate-800">{s.nis}</div>
                        {#if s.nisn}<div class="text-slate-400">{s.nisn}</div>{/if}
                      </td>
                      <td class="py-3 px-3 font-bold text-slate-900">{s.nama}</td>
                      <td class="py-3 px-3 text-xs font-semibold text-slate-600">{s.jenis_kelamin}</td>
                      <td class="py-3 px-3 text-xs">
                        <div class="font-semibold text-emerald-700">{s.unit}</div>
                        <div class="text-slate-600">{s.kelas}</div>
                      </td>
                      <td class="py-3 px-3 text-xs">
                        <div>{s.nama_wali || '-'}</div>
                        <div class="text-slate-400">{s.no_hp || ''}</div>
                      </td>
                      <td class="py-3 px-3 text-center">
                        <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase {s.status === 'aktif' ? 'bg-emerald-50 text-emerald-700 border border-emerald-200' : 'bg-slate-100 text-slate-600'}">
                          {s.status}
                        </span>
                      </td>
                      <td class="py-3 px-3 text-right space-x-1 whitespace-nowrap">
                        <button on:click={() => openSiswaModal(s)} class="px-2.5 py-1 rounded-lg border border-slate-200 hover:border-emerald-500 text-xs font-semibold">Edit</button>
                        <button on:click={() => deleteSiswa(s)} class="px-2.5 py-1 rounded-lg border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-semibold">Hapus</button>
                      </td>
                    </tr>
                  {:else}
                    <tr><td colspan="7" class="py-10 text-center text-slate-400">Tidak ada data siswa.</td></tr>
                  {/each}
                </tbody>
              </table>
            </div>
          </div>

        <!-- 5. DATA KELAS -->
        {:else if activeTab === 'kelas'}
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-base font-bold text-slate-900">Rombongan Belajar & Wali Kelas</h3>
              <p class="text-xs text-slate-500">Daftar kelas aktif pada setiap unit sekolah</p>
            </div>
            <button on:click={() => { kelasForm = { nama_kelas: '', wali_kelas: '', unit_sekolah_id: units[0]?.id || '' }; kelasModal = true; }}
              class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
              + Tambah Kelas
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            {#each kelasList as k}
              <div class="bg-white rounded-2xl border border-slate-200/80 p-5 flex flex-col justify-between hover:border-emerald-300 transition">
                <div>
                  <div class="flex items-center justify-between">
                    <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">{k.unit}</span>
                    <span class="text-xs font-bold text-slate-500">{k.jumlah_siswa} Siswa</span>
                  </div>
                  <div class="text-lg font-extrabold text-slate-900 mt-3">{k.nama_kelas}</div>
                  <div class="text-xs text-slate-500 mt-1">Wali Kelas: <strong class="text-slate-700">{k.wali_kelas || 'Belum diatur'}</strong></div>
                </div>
                <div class="mt-4 pt-3 border-t border-slate-100 flex justify-end">
                  <button on:click={() => deleteKelas(k)} class="text-xs font-semibold text-rose-600 hover:underline">Hapus Kelas</button>
                </div>
              </div>
            {:else}
              <div class="col-span-full bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400 text-sm">Belum ada data kelas.</div>
            {/each}
          </div>

        <!-- 6. MASTER TAGIHAN -->
        {:else if activeTab === 'tagihan'}
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-6">
              <h3 class="text-base font-bold text-slate-900">Generate Tagihan Massal</h3>
              <p class="text-xs text-slate-500 mt-1 mb-5">Terbitkan tagihan untuk siswa aktif per unit/kelas (aman dari duplikasi periode sama).</p>

              <form on:submit={runGenerateTagihan} class="space-y-4">
                <div>
                  <label class="block text-xs font-bold text-slate-600 mb-1">Jenis Pembayaran</label>
                  <select bind:value={genForm.jenis_pembayaran_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white">
                    {#each jenisList as j}
                      <option value={j.id}>{j.nama} — {rp(j.nominal)} ({j.periode})</option>
                    {/each}
                  </select>
                </div>

                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah</label>
                    <select bind:value={genForm.unit_sekolah_id} on:change={() => genForm.kelas_id = 0} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white">
                      <option value={0}>Semua Unit</option>
                      {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Kelas (Opsional)</label>
                    <select bind:value={genForm.kelas_id} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white">
                      <option value={0}>Semua Kelas</option>
                      {#each filteredKelasForGenForm as k}<option value={k.id}>{k.unit} - {k.nama_kelas}</option>{/each}
                    </select>
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Bulan</label>
                    <select bind:value={genForm.bulan} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-white">
                      {#each bulanList as b}<option value={b.nama}>{b.nama}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Tahun</label>
                    <input type="number" bind:value={genForm.tahun} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-600 mb-1">Nominal Khusus (Opsional)</label>
                  <input type="number" bind:value={genForm.nominal_override} placeholder="Kosongkan jika pakai tarif default"
                    class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
                </div>

                <button type="submit" disabled={genLoading}
                  class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm transition">
                  {genLoading ? 'Memproses...' : 'Generate Tagihan Sekarang'}
                </button>
              </form>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 space-y-5">
              <div>
                <h3 class="text-base font-bold text-slate-900">Pos / Jenis Pembayaran</h3>
                <p class="text-xs text-slate-500 mt-1">Master tarif SPP, daftar ulang, seragam, atau ujian</p>
              </div>

              <form on:submit={saveJenis} class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">
                <input type="text" bind:value={jenisForm.nama} required placeholder="Nama pos..."
                  class="px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white" />
                <input type="number" bind:value={jenisForm.nominal} required placeholder="Nominal (Rp)"
                  class="px-3 py-2 rounded-xl border border-slate-200 text-xs bg-white" />
                <div class="flex gap-2">
                  <select bind:value={jenisForm.periode} class="flex-1 px-2.5 py-2 rounded-xl border border-slate-200 text-xs bg-white">
                    <option value="bulanan">Bulanan</option>
                    <option value="tahunan">Tahunan</option>
                    <option value="sekali">Sekali</option>
                  </select>
                  <button type="submit" class="px-3.5 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold">+</button>
                </div>
              </form>

              <div class="divide-y divide-slate-100">
                {#each jenisList as j}
                  <div class="py-3 flex items-center justify-between">
                    <div>
                      <div class="font-bold text-sm text-slate-900">{j.nama}</div>
                      <div class="text-[11px] uppercase tracking-wider text-slate-400">{j.periode}</div>
                    </div>
                    <div class="font-extrabold text-sm text-emerald-700 tabular-nums">{rp(j.nominal)}</div>
                  </div>
                {:else}
                  <div class="py-8 text-center text-xs text-slate-400">Belum ada pos pembayaran.</div>
                {/each}
              </div>
            </div>
          </div>

        <!-- 7. LAPORAN & EKSPOR EXCEL -->
        {:else if activeTab === 'laporan'}
          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div class="flex flex-wrap items-center gap-2">
              <div class="inline-flex rounded-xl bg-slate-100 p-1">
                <button on:click={() => { lapJenis = 'pemasukan'; loadPembayarans(); }}
                  class="px-3.5 py-1.5 rounded-lg text-xs font-bold transition {lapJenis === 'pemasukan' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600'}">
                  Jurnal Kas Masuk
                </button>
                <button on:click={() => { lapJenis = 'tunggakan'; tagihanStatus = ''; tagihanUnit = lapUnit; loadTagihans(); }}
                  class="px-3.5 py-1.5 rounded-lg text-xs font-bold transition {lapJenis === 'tunggakan' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600'}">
                  Rekap Tunggakan Siswa
                </button>
              </div>
              <select bind:value={lapUnit} on:change={() => { loadPembayarans(); tagihanUnit = lapUnit; loadTagihans(); }}
                class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-white">
                <option value={0}>Semua Unit</option>
                {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
              </select>
            </div>

            <button on:click={exportCSV} class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold self-start sm:self-auto">
              Unduh Excel (.CSV)
            </button>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 overflow-x-auto">
            {#if lapJenis === 'pemasukan'}
              <div class="mb-4 flex items-center justify-between">
                <h4 class="text-sm font-bold text-slate-900">Jurnal Transaksi Kas Masuk ({pembayarans.length} transaksi)</h4>
                <div class="text-xs font-bold text-emerald-700">Total: {rp(pembayarans.reduce((a, b) => a + Number(b.jumlah_bayar || 0), 0))}</div>
              </div>
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-2.5 px-3">Kwitansi</th>
                    <th class="py-2.5 px-3">Tanggal</th>
                    <th class="py-2.5 px-3">Siswa</th>
                    <th class="py-2.5 px-3">Pos Pembayaran</th>
                    <th class="py-2.5 px-3 text-right">Jumlah</th>
                    <th class="py-2.5 px-3">Kasir</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each pembayarans as p}
                    <tr>
                      <td class="py-2.5 px-3 font-mono text-xs text-emerald-700">{p.nomor_kwitansi}</td>
                      <td class="py-2.5 px-3 text-xs text-slate-500">{p.tanggal}</td>
                      <td class="py-2.5 px-3 text-xs font-bold">{p.nama} <span class="font-normal text-slate-400">({p.unit})</span></td>
                      <td class="py-2.5 px-3 text-xs">{p.jenis} • {p.periode}</td>
                      <td class="py-2.5 px-3 text-right font-bold tabular-nums">{rp(p.jumlah_bayar)}</td>
                      <td class="py-2.5 px-3 text-xs text-slate-500">{p.diterima_oleh}</td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            {:else}
              {@const belumLunas = tagihans.filter(t => t.status !== 'lunas')}
              <div class="mb-4 flex items-center justify-between">
                <h4 class="text-sm font-bold text-slate-900">Daftar Piutang / Tunggakan ({belumLunas.length} item)</h4>
                <div class="text-xs font-bold text-amber-700">Total Tunggakan: {rp(belumLunas.reduce((a, b) => a + Number(b.sisa || 0), 0))}</div>
              </div>
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-2.5 px-3">NIS</th>
                    <th class="py-2.5 px-3">Nama Siswa</th>
                    <th class="py-2.5 px-3">Unit / Kelas</th>
                    <th class="py-2.5 px-3">Tagihan</th>
                    <th class="py-2.5 px-3 text-right">Sisa Tunggakan</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each belumLunas as t}
                    <tr>
                      <td class="py-2.5 px-3 font-mono text-xs">{t.nis}</td>
                      <td class="py-2.5 px-3 text-xs font-bold">{t.nama}</td>
                      <td class="py-2.5 px-3 text-xs">{t.unit} • {t.kelas}</td>
                      <td class="py-2.5 px-3 text-xs">{t.jenis} ({t.periode})</td>
                      <td class="py-2.5 px-3 text-right font-bold text-amber-700 tabular-nums">{rp(t.sisa)}</td>
                    </tr>
                  {/each}
                </tbody>
              </table>
            {/if}
          </div>

        <!-- 8. PENGATURAN TAHUN AJARAN & AKUN -->
        {:else if activeTab === 'pengaturan'}
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 space-y-4">
              <div>
                <h3 class="text-base font-bold text-slate-900">Tahun Ajaran</h3>
                <p class="text-xs text-slate-500">Atur tahun pelajaran aktif untuk generate tagihan baru</p>
              </div>

              <form on:submit={saveTahunAjaran} class="flex gap-2">
                <input type="text" bind:value={taNama} required placeholder="Contoh: 2026/2027"
                  class="flex-1 px-3.5 py-2 rounded-xl border border-slate-200 text-sm" />
                <button type="submit" class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold">+ Tambah</button>
              </form>

              <div class="divide-y divide-slate-100">
                {#each tahunAjarans as ta}
                  <div class="py-3 flex items-center justify-between">
                    <div class="font-bold text-sm text-slate-800">{ta.nama}</div>
                    {#if ta.aktif}
                      <span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">Aktif</span>
                    {:else}
                      <button on:click={() => setTahunAktif(ta.id)} class="px-3 py-1 rounded-lg border border-slate-200 hover:border-emerald-500 text-xs font-semibold">
                        Jadikan Aktif
                      </button>
                    {/if}
                  </div>
                {/each}
              </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 space-y-4">
              <div>
                <h3 class="text-base font-bold text-slate-900">Petugas & Bendahara Unit</h3>
                <p class="text-xs text-slate-500">Daftar akun pengelola sistem keuangan yayasan</p>
              </div>

              <div class="divide-y divide-slate-100">
                {#each usersList as u}
                  <div class="py-3 flex items-center justify-between gap-2">
                    <div>
                      <div class="font-bold text-sm text-slate-900">{u.name}</div>
                      <div class="text-xs text-slate-500">{u.email} • {u.unit}</div>
                    </div>
                    <span class="px-2.5 py-0.5 rounded-full text-[10px] font-bold uppercase bg-slate-100 text-slate-700">{u.role}</span>
                  </div>
                {/each}
              </div>
            </div>
          </div>
        {/if}
      </main>
    </div>

    <!-- CLEAN MOBILE BOTTOM NAV -->
    <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 flex justify-around z-30">
      {#each navItems.slice(0, 6) as item}
        <button on:click={() => switchTab(item.id)}
          class="flex-1 flex flex-col items-center justify-center py-2 text-[10px] font-bold transition {activeTab === item.id ? 'text-emerald-600' : 'text-slate-400'}">
          <svg class="w-4 h-4 mb-0.5" fill="currentColor" viewBox="0 0 24 24"><path d={item.icon}/></svg>
          <span>{item.short}</span>
        </button>
      {/each}
    </nav>
  </div>
{/if}

<!-- MODAL BAYAR -->
{#if bayarModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-start justify-between">
        <div>
          <h3 class="text-base font-bold text-slate-900">Input Pembayaran</h3>
          <p class="text-xs text-slate-500">{bayarModal.nama} ({bayarModal.nis}) • {bayarModal.kelas}</p>
        </div>
        <button on:click={() => bayarModal = null} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <div class="p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200/80 text-xs space-y-1">
        <div class="font-bold text-emerald-900">{bayarModal.jenis} — {bayarModal.periode}</div>
        <div class="text-emerald-700">Sisa Tagihan: <strong>{rp(bayarModal.sisa)}</strong></div>
      </div>

      <form on:submit={submitBayar} class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Jumlah Bayar (Rp)</label>
          <input type="number" bind:value={bayarNominal} min="1" max={bayarModal.sisa} required
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-base font-bold text-slate-900 focus:border-emerald-500 focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Akun Kas / Metode</label>
          <select bind:value={bayarMetode} class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-white">
            <option value="tunai">Kas Tunai (Loket)</option>
            <option value="transfer">Transfer Bank</option>
            <option value="qris">QRIS</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Catatan (Opsional)</label>
          <input type="text" bind:value={bayarCatatan} placeholder="Keterangan tambahan..."
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm" />
        </div>
        <div class="flex gap-2 pt-2">
          <button type="button" on:click={() => bayarModal = null} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" disabled={bayarLoading} class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">
            {bayarLoading ? 'Menyimpan...' : 'Simpan & Cetak'}
          </button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL VOID KWITANSI -->
{#if voidModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-start justify-between">
        <div>
          <h3 class="text-base font-bold text-rose-700">Pembatalan Kwitansi (Void Akuntansi)</h3>
          <p class="text-xs text-slate-500">{voidModal.nomor_kwitansi} • {voidModal.nama}</p>
        </div>
        <button on:click={() => voidModal = null} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <div class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-xs text-rose-800">
        Pembatalan ini akan mengurangi kas sebesar <strong>{rp(voidModal.jumlah_bayar)}</strong> dan mengembalikan status tagihan siswa menjadi belum lunas.
      </div>

      <form on:submit={submitVoid} class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Alasan Pembatalan (Wajib untuk Audit) *</label>
          <input type="text" bind:value={voidAlasan} required placeholder="Contoh: Salah pilih nama siswa / salah nominal"
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm" />
        </div>
        <div class="flex gap-2 pt-2">
          <button type="button" on:click={() => voidModal = null} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-rose-600 text-white text-xs font-bold">Konfirmasi Void</button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL DISKON / KERINGANAN -->
{#if diskonModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-start justify-between">
        <div>
          <h3 class="text-base font-bold text-slate-900">Keringanan / Potongan Tagihan</h3>
          <p class="text-xs text-slate-500">{diskonModal.nama} • {diskonModal.jenis} ({diskonModal.periode})</p>
        </div>
        <button on:click={() => diskonModal = null} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <form on:submit={submitDiskon} class="space-y-4">
        <div class="text-xs text-slate-600">Tarif Awal Tagihan: <strong>{rp(diskonModal.awal)}</strong></div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Nominal Potongan / Beasiswa (Rp)</label>
          <input type="number" bind:value={diskonNominal} min="0" max={diskonModal.awal} required
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm font-bold" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Alasan / Keterangan</label>
          <input type="text" bind:value={diskonKet} placeholder="Misal: Keringanan Yatim / Prestasi"
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm" />
        </div>
        <div class="flex gap-2 pt-2">
          <button type="button" on:click={() => diskonModal = null} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">Terapkan Potongan</button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL KWITANSI -->
{#if kwitansiModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-sm w-full p-6 shadow-2xl space-y-4">
      <div class="text-center border-b border-dashed border-slate-300 pb-4">
        <div class="font-extrabold text-base text-slate-900">YPI MIFTAHUL KHOIROT</div>
        <div class="text-[11px] text-slate-500">Bukti Pembayaran Pendidikan Resmi</div>
        <div class="mt-2 font-mono text-xs font-bold text-emerald-700 bg-emerald-50 inline-block px-3 py-1 rounded-full">{kwitansiModal.nomor}</div>
      </div>

      <div class="text-xs space-y-2 text-slate-700">
        <div class="flex justify-between"><span>Tanggal</span><strong class="text-slate-900">{kwitansiModal.tanggal}</strong></div>
        <div class="flex justify-between"><span>Nama Siswa</span><strong class="text-slate-900">{kwitansiModal.nama}</strong></div>
        <div class="flex justify-between"><span>NIS / Kelas</span><span>{kwitansiModal.nis} • {kwitansiModal.kelas}</span></div>
        <div class="flex justify-between"><span>Unit</span><span>{kwitansiModal.unit}</span></div>
        <div class="flex justify-between"><span>Pembayaran</span><strong>{kwitansiModal.jenis} ({kwitansiModal.periode})</strong></div>
        <div class="flex justify-between"><span>Metode</span><span class="uppercase">{kwitansiModal.metode}</span></div>
        <div class="flex justify-between pt-2 border-t border-dashed border-slate-300 text-sm">
          <span class="font-bold">Total Dibayar</span>
          <strong class="text-emerald-700 font-extrabold">{rp(kwitansiModal.jumlah)}</strong>
        </div>
        <div class="flex justify-between text-[11px] text-slate-400 pt-1">
          <span>Petugas Loket</span><span>{kwitansiModal.petugas}</span>
        </div>
      </div>

      <div class="flex gap-2 pt-2">
        <button on:click={() => kwitansiModal = null} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Tutup</button>
        <button on:click={() => window.print()} class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">Cetak Struk</button>
      </div>
    </div>
  </div>
{/if}

<!-- MODAL TAMBAH/EDIT SISWA -->
{#if siswaModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-lg w-full p-6 shadow-2xl space-y-4 my-8">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">{siswaForm.id ? 'Edit Data Siswa' : 'Tambah Siswa Baru'}</h3>
        <button on:click={() => siswaModal = false} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <form on:submit={saveSiswa} class="space-y-3 text-sm">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">NIS *</label>
            <input type="text" bind:value={siswaForm.nis} required class="w-full px-3.5 py-2 rounded-xl border border-slate-200" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">NISN</label>
            <input type="text" bind:value={siswaForm.nisn} class="w-full px-3.5 py-2 rounded-xl border border-slate-200" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Nama Lengkap Siswa *</label>
          <input type="text" bind:value={siswaForm.nama} required class="w-full px-3.5 py-2 rounded-xl border border-slate-200" />
        </div>

        <div class="grid grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Gender</label>
            <select bind:value={siswaForm.jenis_kelamin} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="L">Laki-laki</option>
              <option value="P">Perempuan</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah</label>
            <select bind:value={siswaForm.unit_sekolah_id} on:change={() => siswaForm.kelas_id = ''} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="">- Pilih Unit -</option>
              {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Kelas</label>
            <select bind:value={siswaForm.kelas_id} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="">- Pilih Kelas -</option>
              {#each filteredKelasForSiswaForm as k}<option value={k.id}>{k.nama_kelas}</option>{/each}
            </select>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Nama Wali Murid</label>
            <input type="text" bind:value={siswaForm.nama_wali} class="w-full px-3.5 py-2 rounded-xl border border-slate-200" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">No. HP / WhatsApp</label>
            <input type="text" bind:value={siswaForm.no_hp} class="w-full px-3.5 py-2 rounded-xl border border-slate-200" />
          </div>
        </div>

        {#if siswaForm.id}
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Status Siswa</label>
            <select bind:value={siswaForm.status} class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-white">
              <option value="aktif">Aktif</option>
              <option value="lulus">Lulus</option>
              <option value="pindah">Pindah</option>
              <option value="nonaktif">Nonaktif</option>
            </select>
          </div>
        {/if}

        <div class="flex gap-2 pt-3">
          <button type="button" on:click={() => siswaModal = false} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">Simpan Siswa</button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL KENAIKAN KELAS / MUTASI -->
{#if mutasiModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Kenaikan Kelas / Kelulusan Massal</h3>
        <button on:click={() => mutasiModal = false} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <form on:submit={submitMutasi} class="space-y-3 text-sm">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Kelas Asal *</label>
          <select bind:value={mutasiForm.dari_kelas_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
            {#each kelasList as k}<option value={k.id}>{k.unit} - {k.nama_kelas} ({k.jumlah_siswa} siswa)</option>{/each}
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Jenis Proses</label>
          <select bind:value={mutasiForm.mode} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
            <option value="naik">Pindah / Naik ke Kelas Tujuan</option>
            <option value="lulus">Luluskan Seluruh Siswa Kelas Ini</option>
          </select>
        </div>

        {#if mutasiForm.mode === 'naik'}
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Kelas Tujuan *</label>
            <select bind:value={mutasiForm.ke_kelas_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
              <option value="">- Pilih Kelas Tujuan -</option>
              {#each kelasList as k}<option value={k.id}>{k.unit} - {k.nama_kelas}</option>{/each}
            </select>
          </div>
        {/if}

        <div class="flex gap-2 pt-3">
          <button type="button" on:click={() => mutasiModal = false} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">Proses Mutasi</button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL TAMBAH KELAS -->
{#if kelasModal}
  <div class="fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl border border-slate-200 max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-base font-bold text-slate-900">Tambah Kelas Baru</h3>
        <button on:click={() => kelasModal = false} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <form on:submit={saveKelas} class="space-y-3 text-sm">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah *</label>
          <select bind:value={kelasForm.unit_sekolah_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-white">
            {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Nama Kelas *</label>
          <input type="text" bind:value={kelasForm.nama_kelas} required placeholder="Contoh: VII-A atau X IPA 1"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Wali Kelas</label>
          <input type="text" bind:value={kelasForm.wali_kelas} placeholder="Nama wali kelas..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200" />
        </div>
        <div class="flex gap-2 pt-3">
          <button type="button" on:click={() => kelasModal = false} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold">Simpan Kelas</button>
        </div>
      </form>
    </div>
  </div>
{/if}