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
    persentase: 100,
    kas_bulan_ini: 0,
    kas_hari_ini: 0,
    units: []
  };

  // Loket & Riwayat state
  let loketSubTab = 'tagihan';
  let tagihanQ = '';
  let tagihanStatus = 'belum_lunas';
  let tagihans = [];
  let pembayarans = [];
  let bayarModal = null;
  let bayarNominal = 0;
  let bayarMetode = 'tunai';
  let bayarCatatan = '';
  let bayarLoading = false;
  let kwitansiModal = null;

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

  const bulanList = [
    { id: 1, nama: 'Januari' }, { id: 2, nama: 'Februari' }, { id: 3, nama: 'Maret' },
    { id: 4, nama: 'April' }, { id: 5, nama: 'Mei' }, { id: 6, nama: 'Juni' },
    { id: 7, nama: 'Juli' }, { id: 8, nama: 'Agustus' }, { id: 9, nama: 'September' },
    { id: 10, nama: 'Oktober' }, { id: 11, nama: 'November' }, { id: 12, nama: 'Desember' }
  ];

  function notify(text, type = 'success') {
    toast = { show: true, text, type };
    setTimeout(() => { toast = { ...toast, show: false }; }, 3500);
  }

  function rp(val) {
    return 'Rp ' + Math.round(Number(val || 0)).toLocaleString('id-ID');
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
      const [u, k, j] = await Promise.all([
        apiFetch('/api/units'),
        apiFetch('/api/kelas'),
        apiFetch('/api/jenis-pembayarans')
      ]);
      units = u || [];
      kelasList = k || [];
      jenisList = j || [];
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
      tagihans = await apiFetch(`/api/tagihans?q=${encodeURIComponent(tagihanQ)}&status=${tagihanStatus}`);
    } catch (e) {
      notify(e.message, 'error');
    }
  }

  async function loadPembayarans() {
    try {
      pembayarans = await apiFetch('/api/pembayarans');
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

  function switchTab(tab) {
    activeTab = tab;
    if (tab === 'dashboard') loadDashboard();
    if (tab === 'loket') { loadTagihans(); loadPembayarans(); }
    if (tab === 'siswa') { loadMasters(); loadSiswas(); }
    if (tab === 'kelas') loadMasters();
    if (tab === 'tagihan') loadMasters();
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

  const navItems = [
    { id: 'dashboard', label: 'Ringkasan', icon: 'M3 13h8V3H3v10zm0 8h8v-6H3v6zm10 0h8V11h-8v10zm0-18v6h8V3h-8z' },
    { id: 'loket', label: 'Loket Bayar', icon: 'M20 4H4c-1.11 0-1.99.89-1.99 2L2 18c0 1.11.89 2 2 2h16c1.11 0 2-.89 2-2V6c0-1.11-.89-2-2-2zm0 14H4v-6h16v6zm0-10H4V6h16v2z' },
    { id: 'siswa', label: 'Data Siswa', icon: 'M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z' },
    { id: 'kelas', label: 'Kelas & Unit', icon: 'M5 13.18v4L12 21l7-3.82v-4L12 17l-7-3.82zM12 3L1 9l11 6 9-4.91V17h2V9L12 3z' },
    { id: 'tagihan', label: 'Master Tagihan', icon: 'M14 2H6c-1.1 0-1.99.9-1.99 2L4 20c0 1.1.89 2 1.99 2H18c1.1 0 2-.9 2-2V8l-6-6zm2 16H8v-2h8v2zm0-4H8v-2h8v2zm-3-5V3.5L18.5 9H13z' }
  ];
</script>

<svelte:head>
  <title>SISFO Keuangan — YPI Miftahul Khoirot</title>
</svelte:head>

{#if toast.show}
  <div class="fixed top-4 right-4 z-50 px-4 py-3 rounded-xl shadow-lg text-sm font-medium text-white transition-all {toast.type === 'error' ? 'bg-rose-600' : 'bg-emerald-600'}">
    {toast.text}
  </div>
{/if}

{#if !token}
  <!-- LOGIN SCREEN -->
  <div class="min-h-screen bg-gradient-to-br from-emerald-950 via-emerald-900 to-teal-900 flex items-center justify-center p-4">
    <div class="w-full max-w-md bg-white rounded-3xl shadow-2xl overflow-hidden">
      <div class="bg-emerald-600 px-8 py-7 text-white">
        <div class="flex items-center gap-3 mb-2">
          <div class="w-11 h-11 rounded-2xl bg-white/20 backdrop-blur flex items-center justify-center font-extrabold text-lg">MK</div>
          <div>
            <h1 class="text-xl font-bold tracking-tight">SISFO Keuangan</h1>
            <p class="text-emerald-100 text-xs">YPI Miftahul Khoirot Branjang</p>
          </div>
        </div>
        <p class="text-xs text-emerald-100/90 mt-3">Sistem Informasi Administrasi & Pembayaran Pendidikan Terpadu (RA • MI • MTs • MA)</p>
      </div>

      <form on:submit={handleLogin} class="p-8 space-y-5">
        {#if loginError}
          <div class="p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-xs font-medium">
            {loginError}
          </div>
        {/if}

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Email Petugas / Bendahara</label>
          <input type="email" bind:value={email} required placeholder="admin@miftahulkhoirot.sch.id"
            class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500" />
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 uppercase tracking-wider mb-1.5">Kata Sandi</label>
          <div class="relative">
            <input type={showPass ? 'text' : 'password'} bind:value={password} required placeholder="••••••••"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 text-sm pr-12 focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500" />
            <button type="button" on:click={() => showPass = !showPass}
              class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-semibold text-slate-400 hover:text-emerald-600">
              {showPass ? 'Tutup' : 'Lihat'}
            </button>
          </div>
        </div>

        <button type="submit" disabled={loginLoading}
          class="w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-lg shadow-emerald-600/25 transition disabled:opacity-50">
          {loginLoading ? 'Memverifikasi...' : 'Masuk ke Sistem'}
        </button>
      </form>
    </div>
  </div>
{:else}
  <!-- MAIN APP LAYOUT -->
  <div class="min-h-screen bg-slate-50 text-slate-800 flex flex-col md:flex-row pb-20 md:pb-0">
    <!-- DESKTOP SIDEBAR -->
    <aside class="hidden md:flex md:w-64 md:flex-col md:fixed md:inset-y-0 bg-emerald-950 text-white z-30">
      <div class="px-6 py-6 border-b border-emerald-900/80 flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-500 text-white font-extrabold flex items-center justify-center shadow">MK</div>
        <div>
          <div class="font-bold text-base leading-tight">SISFO Keuangan</div>
          <div class="text-[11px] text-emerald-300">Miftahul Khoirot</div>
        </div>
      </div>

      <nav class="flex-1 px-3 py-5 space-y-1.5">
        {#each navItems as item}
          <button on:click={() => switchTab(item.id)}
            class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-sm font-medium transition {activeTab === item.id ? 'bg-emerald-600 text-white shadow-md shadow-emerald-950/40' : 'text-emerald-100/80 hover:bg-emerald-900/70 hover:text-white'}">
            <svg class="w-5 h-5 shrink-0" fill="currentColor" viewBox="0 0 24 24"><path d={item.icon}/></svg>
            <span>{item.label}</span>
          </button>
        {/each}
      </nav>

      <div class="p-4 border-t border-emerald-900/80 bg-emerald-900/30">
        <div class="text-xs font-semibold text-white truncate">{user?.name}</div>
        <div class="text-[11px] text-emerald-300 uppercase tracking-wider mt-0.5">{(user?.roles || ['Admin']).join(', ')}</div>
        <button on:click={logout} class="mt-3 w-full py-2 rounded-lg bg-rose-500/20 hover:bg-rose-600 text-rose-200 hover:text-white text-xs font-semibold transition">
          Keluar Akun
        </button>
      </div>
    </aside>

    <!-- MAIN CONTENT AREA -->
    <div class="flex-1 md:pl-64 flex flex-col min-w-0">
      <!-- TOP BAR -->
      <header class="sticky top-0 z-20 bg-white/90 backdrop-blur border-b border-slate-200/80 px-4 md:px-8 py-3.5 flex items-center justify-between gap-4">
        <div class="flex items-center gap-2.5 md:hidden">
          <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white font-bold text-xs flex items-center justify-center">MK</div>
          <div>
            <div class="font-bold text-sm leading-none">SISFO Keuangan</div>
            <div class="text-[10px] text-slate-500 mt-0.5">{user?.name}</div>
          </div>
        </div>

        <div class="hidden md:block">
          <h2 class="text-lg font-bold text-slate-800">{navItems.find(n => n.id === activeTab)?.label}</h2>
        </div>

        <div class="flex items-center gap-2.5">
          <span class="hidden sm:inline-flex items-center gap-1.5 text-xs font-medium text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-full">
            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
            Live • {lastSync}
          </span>
          <button on:click={logout} class="md:hidden px-3 py-1.5 rounded-lg border border-slate-200 text-xs font-semibold text-rose-600">
            Keluar
          </button>
        </div>
      </header>

      <main class="p-4 md:p-8 max-w-7xl w-full mx-auto space-y-6">
        <!-- TAB 1: DASHBOARD -->
        {#if activeTab === 'dashboard'}
          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
            <div>
              <div class="flex items-center gap-2.5">
                <h3 class="text-lg font-bold text-slate-900">Ikhtisar Keuangan Real-Time</h3>
                <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800">{dash.periode}</span>
              </div>
              <p class="text-xs text-slate-500 mt-1">Rekapitulasi tagihan, kas masuk, dan kolektibilitas seluruh unit pendidikan yayasan</p>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <select bind:value={bulan} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-slate-50">
                {#each bulanList as b}<option value={b.id}>{b.nama}</option>{/each}
              </select>
              <select bind:value={tahun} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-slate-50">
                {#each [2025, 2026, 2027] as t}<option value={t}>{t}</option>{/each}
              </select>
              <select bind:value={unitFilter} on:change={loadDashboard} class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-semibold bg-slate-50">
                <option value={0}>Semua Unit</option>
                {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
              </select>
              <button on:click={() => { autoSync = !autoSync; }}
                class="px-3.5 py-2 rounded-xl text-xs font-semibold transition {autoSync ? 'bg-emerald-600 text-white' : 'bg-slate-200 text-slate-700'}">
                Auto-Sync {autoSync ? 'ON' : 'OFF'}
              </button>
            </div>
          </div>

          <!-- KPI CARDS -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Target Tagihan Bersih</div>
              <div class="text-2xl font-extrabold text-slate-900 mt-2 tabular-nums">{rp(dash.target)}</div>
              <div class="text-xs text-slate-500 mt-2">{dash.siswa_aktif} siswa aktif terdata</div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm">
              <div class="flex items-center justify-between">
                <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Realisasi Periode</div>
                <span class="text-xs font-bold text-emerald-600">{dash.persentase}%</span>
              </div>
              <div class="text-2xl font-extrabold text-emerald-600 mt-2 tabular-nums">{rp(dash.realisasi)}</div>
              <div class="w-full h-2 bg-slate-100 rounded-full mt-3 overflow-hidden">
                <div class="h-full bg-emerald-500 rounded-full transition-all duration-500" style="width: {Math.min(100, dash.persentase)}%"></div>
              </div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Kas Masuk Aktual</div>
              <div class="text-2xl font-extrabold text-sky-600 mt-2 tabular-nums">{rp(dash.kas_bulan_ini)}</div>
              <div class="text-xs text-slate-500 mt-2">Hari ini: <strong class="text-slate-700">{rp(dash.kas_hari_ini)}</strong></div>
            </div>

            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm">
              <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Sisa Piutang / Tunggakan</div>
              <div class="text-2xl font-extrabold text-amber-600 mt-2 tabular-nums">{rp(dash.sisa)}</div>
              <div class="text-xs text-slate-500 mt-2">{dash.sisa <= 0 ? 'Periode ini lunas 100%' : 'Menunggu pelunasan wali murid'}</div>
            </div>
          </div>

          <!-- PER UNIT PROGRESS -->
          <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm">
            <h4 class="text-base font-bold text-slate-900 mb-4">Kolektibilitas per Unit Sekolah</h4>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              {#each dash.units || [] as u}
                <div class="p-4 rounded-2xl border border-slate-200/80 bg-slate-50/50 hover:border-emerald-300 transition">
                  <div class="flex items-start justify-between gap-2">
                    <div>
                      <div class="font-bold text-sm text-slate-900">{u.nama}</div>
                      <div class="text-xs text-slate-500 mt-0.5">{u.siswa} siswa aktif • Target {rp(u.target)}</div>
                    </div>
                    <span class="text-base font-extrabold text-emerald-600">{u.persen}%</span>
                  </div>
                  <div class="w-full h-2 bg-slate-200 rounded-full my-3 overflow-hidden">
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

        <!-- TAB 2: LOKET PEMBAYARAN & KWITANSI -->
        {:else if activeTab === 'loket'}
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div class="inline-flex rounded-xl bg-slate-200/70 p-1">
              <button on:click={() => { loketSubTab = 'tagihan'; loadTagihans(); }}
                class="px-4 py-2 rounded-lg text-xs font-bold transition {loketSubTab === 'tagihan' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600'}">
                Daftar Tagihan Siswa
              </button>
              <button on:click={() => { loketSubTab = 'riwayat'; loadPembayarans(); }}
                class="px-4 py-2 rounded-lg text-xs font-bold transition {loketSubTab === 'riwayat' ? 'bg-white text-emerald-700 shadow-sm' : 'text-slate-600'}">
                Riwayat Transaksi & Kwitansi
              </button>
            </div>
          </div>

          {#if loketSubTab === 'tagihan'}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm space-y-4">
              <div class="flex flex-col sm:flex-row gap-3">
                <input type="text" bind:value={tagihanQ} on:input={loadTagihans} placeholder="Cari nama siswa atau NIS..."
                  class="flex-1 px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <select bind:value={tagihanStatus} on:change={loadTagihans} class="px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50 font-medium">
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
                      <th class="py-3 px-3 text-right">Target</th>
                      <th class="py-3 px-3 text-right">Sisa</th>
                      <th class="py-3 px-3 text-center">Status</th>
                      <th class="py-3 px-3 text-right">Aksi</th>
                    </tr>
                  </thead>
                  <tbody class="divide-y divide-slate-100">
                    {#each tagihans as t}
                      <tr class="hover:bg-slate-50">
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
                          <div class="text-xs text-slate-500">{t.periode}</div>
                        </td>
                        <td class="py-3 px-3 text-right tabular-nums text-slate-600">{rp(t.target)}</td>
                        <td class="py-3 px-3 text-right tabular-nums font-bold text-slate-900">{rp(t.sisa)}</td>
                        <td class="py-3 px-3 text-center">
                          <span class="px-2.5 py-1 rounded-full text-[11px] font-bold {t.status === 'lunas' ? 'bg-emerald-100 text-emerald-700' : t.status === 'cicilan' ? 'bg-amber-100 text-amber-700' : 'bg-rose-100 text-rose-700'}">
                            {t.status === 'lunas' ? 'LUNAS' : t.status === 'cicilan' ? 'CICILAN' : 'BELUM LUNAS'}
                          </span>
                        </td>
                        <td class="py-3 px-3 text-right">
                          {#if t.status !== 'lunas'}
                            <button on:click={() => openBayar(t)} class="px-3.5 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-sm">
                              Bayar
                            </button>
                          {:else}
                            <span class="text-xs text-emerald-600 font-semibold">✓ Selesai</span>
                          {/if}
                        </td>
                      </tr>
                    {:else}
                      <tr><td colspan="7" class="py-10 text-center text-slate-400 text-sm">Tidak ada data tagihan ditemukan. Gunakan menu <strong>Master Tagihan</strong> untuk membuat tagihan massal.</td></tr>
                    {/each}
                  </tbody>
                </table>
              </div>
            </div>
          {:else}
            <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm overflow-x-auto">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-slate-200 text-[11px] uppercase tracking-wider text-slate-400">
                    <th class="py-3 px-3">No. Kwitansi</th>
                    <th class="py-3 px-3">Waktu</th>
                    <th class="py-3 px-3">Siswa</th>
                    <th class="py-3 px-3">Pembayaran</th>
                    <th class="py-3 px-3 text-right">Nominal</th>
                    <th class="py-3 px-3">Kasir</th>
                    <th class="py-3 px-3 text-right">Struk</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  {#each pembayarans as p}
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-3 font-mono text-xs font-bold text-emerald-700">{p.nomor_kwitansi}</td>
                      <td class="py-3 px-3 text-xs text-slate-500">{p.tanggal}</td>
                      <td class="py-3 px-3">
                        <div class="font-bold text-slate-900">{p.nama}</div>
                        <div class="text-xs text-slate-500">{p.unit} • {p.kelas}</div>
                      </td>
                      <td class="py-3 px-3 text-xs">{p.jenis} ({p.periode})</td>
                      <td class="py-3 px-3 text-right font-bold text-emerald-700 tabular-nums">{rp(p.jumlah_bayar)}</td>
                      <td class="py-3 px-3 text-xs text-slate-600">{p.diterima_oleh}</td>
                      <td class="py-3 px-3 text-right">
                        <button on:click={() => kwitansiModal = { nomor: p.nomor_kwitansi, nama: p.nama, nis: p.nis, unit: p.unit, kelas: p.kelas, jenis: p.jenis, periode: p.periode, jumlah: p.jumlah_bayar, metode: p.metode, petugas: p.diterima_oleh, tanggal: p.tanggal }}
                          class="px-3 py-1 rounded-lg border border-slate-200 hover:border-emerald-500 text-xs font-semibold text-slate-700">
                          Cetak
                        </button>
                      </td>
                    </tr>
                  {:else}
                    <tr><td colspan="7" class="py-10 text-center text-slate-400">Belum ada riwayat pembayaran.</td></tr>
                  {/each}
                </tbody>
              </table>
            </div>
          {/if}

        <!-- TAB 3: DATA SISWA -->
        {:else if activeTab === 'siswa'}
          <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm space-y-4">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-3">
              <div class="flex flex-wrap items-center gap-2 flex-1">
                <input type="text" bind:value={siswaQ} on:input={loadSiswas} placeholder="Cari nama, NIS, atau NISN..."
                  class="w-full sm:w-64 px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500" />
                <select bind:value={siswaUnit} on:change={() => { siswaKelas = 0; loadSiswas(); }} class="px-3 py-2.5 rounded-xl border border-slate-200 text-xs font-semibold bg-slate-50">
                  <option value={0}>Semua Unit</option>
                  {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                </select>
                <select bind:value={siswaKelas} on:change={loadSiswas} class="px-3 py-2.5 rounded-xl border border-slate-200 text-xs font-semibold bg-slate-50">
                  <option value={0}>Semua Kelas</option>
                  {#each kelasList.filter(k => siswaUnit === 0 || Number(k.unit_sekolah_id) === Number(siswaUnit)) as k}
                    <option value={k.id}>{k.unit} - {k.nama_kelas}</option>
                  {/each}
                </select>
              </div>
              <button on:click={() => openSiswaModal()} class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-sm">
                + Tambah Siswa
              </button>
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
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-3 font-mono text-xs">
                        <div class="font-bold text-slate-800">{s.nis}</div>
                        {#if s.nisn}<div class="text-slate-400">{s.nisn}</div>{/if}
                      </td>
                      <td class="py-3 px-3 font-bold text-slate-900">{s.nama}</td>
                      <td class="py-3 px-3 text-xs font-semibold">{s.jenis_kelamin}</td>
                      <td class="py-3 px-3 text-xs">
                        <div class="font-semibold text-emerald-700">{s.unit}</div>
                        <div class="text-slate-600">{s.kelas}</div>
                      </td>
                      <td class="py-3 px-3 text-xs">
                        <div>{s.nama_wali || '-'}</div>
                        <div class="text-slate-400">{s.no_hp || ''}</div>
                      </td>
                      <td class="py-3 px-3 text-center">
                        <span class="px-2.5 py-0.5 rounded-full text-[11px] font-bold uppercase {s.status === 'aktif' ? 'bg-emerald-100 text-emerald-700' : 'bg-slate-200 text-slate-600'}">
                          {s.status}
                        </span>
                      </td>
                      <td class="py-3 px-3 text-right space-x-1">
                        <button on:click={() => openSiswaModal(s)} class="px-2.5 py-1 rounded-lg border border-slate-200 hover:border-emerald-500 text-xs font-semibold">Edit</button>
                        <button on:click={() => deleteSiswa(s)} class="px-2.5 py-1 rounded-lg border border-rose-200 text-rose-600 hover:bg-rose-50 text-xs font-semibold">Hapus</button>
                      </td>
                    </tr>
                  {:else}
                    <tr><td colspan="7" class="py-10 text-center text-slate-400">Tidak ada data siswa ditemukan.</td></tr>
                  {/each}
                </tbody>
              </table>
            </div>
          </div>

        <!-- TAB 4: DATA KELAS & UNIT -->
        {:else if activeTab === 'kelas'}
          <div class="flex items-center justify-between">
            <div>
              <h3 class="text-base font-bold text-slate-900">Daftar Rombongan Belajar & Unit Sekolah</h3>
              <p class="text-xs text-slate-500">Pengaturan kelas aktif untuk pembagian tagihan dan data siswa</p>
            </div>
            <button on:click={() => { kelasForm = { nama_kelas: '', wali_kelas: '', unit_sekolah_id: units[0]?.id || '' }; kelasModal = true; }}
              class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-sm">
              + Tambah Kelas
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            {#each kelasList as k}
              <div class="bg-white rounded-2xl border border-slate-200/80 p-5 shadow-sm flex flex-col justify-between">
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

        <!-- TAB 5: MASTER TAGIHAN & GENERATE MASSAL -->
        {:else if activeTab === 'tagihan'}
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- GENERATE MASSAL -->
            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm">
              <h3 class="text-base font-bold text-slate-900">Generate Tagihan Massal</h3>
              <p class="text-xs text-slate-500 mt-1 mb-5">Buat tagihan otomatis untuk seluruh siswa aktif pada unit/kelas tertentu (otomatis melewati siswa yang sudah memiliki tagihan periode sama).</p>

              <form on:submit={runGenerateTagihan} class="space-y-4">
                <div>
                  <label class="block text-xs font-bold text-slate-600 mb-1">Jenis Pembayaran</label>
                  <select bind:value={genForm.jenis_pembayaran_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50">
                    {#each jenisList as j}
                      <option value={j.id}>{j.nama} — {rp(j.nominal)} ({j.periode})</option>
                    {/each}
                  </select>
                </div>

                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah</label>
                    <select bind:value={genForm.unit_sekolah_id} on:change={() => genForm.kelas_id = 0} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50">
                      <option value={0}>Semua Unit</option>
                      {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Kelas (Opsional)</label>
                    <select bind:value={genForm.kelas_id} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50">
                      <option value={0}>Semua Kelas</option>
                      {#each filteredKelasForGenForm as k}<option value={k.id}>{k.unit} - {k.nama_kelas}</option>{/each}
                    </select>
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-3">
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Bulan Tagihan</label>
                    <select bind:value={genForm.bulan} class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50">
                      {#each bulanList as b}<option value={b.nama}>{b.nama}</option>{/each}
                    </select>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-600 mb-1">Tahun</label>
                    <input type="number" bind:value={genForm.tahun} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
                  </div>
                </div>

                <div>
                  <label class="block text-xs font-bold text-slate-600 mb-1">Nominal Khusus (Kosongkan jika pakai tarif default)</label>
                  <input type="number" bind:value={genForm.nominal_override} placeholder="Contoh: 75000"
                    class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm" />
                </div>

                <button type="submit" disabled={genLoading}
                  class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-md shadow-emerald-600/20 transition">
                  {genLoading ? 'Memproses...' : 'Generate Tagihan Sekarang'}
                </button>
              </form>
            </div>

            <!-- MASTER JENIS PEMBAYARAN -->
            <div class="bg-white rounded-2xl border border-slate-200/80 p-6 shadow-sm space-y-5">
              <div>
                <h3 class="text-base font-bold text-slate-900">Pos / Jenis Pembayaran</h3>
                <p class="text-xs text-slate-500 mt-1">Daftar tarif SPP, daftar ulang, seragam, atau iuran kegiatan</p>
              </div>

              <form on:submit={saveJenis} class="grid grid-cols-1 sm:grid-cols-3 gap-2.5 bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">
                <input type="text" bind:value={jenisForm.nama} required placeholder="Nama (misal: SPP MTs)"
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
        {/if}
      </main>
    </div>

    <!-- MOBILE FIXED BOTTOM NAV -->
    <nav class="md:hidden fixed bottom-0 inset-x-0 bg-white border-t border-slate-200 grid grid-cols-5 z-30">
      {#each navItems as item}
        <button on:click={() => switchTab(item.id)}
          class="flex flex-col items-center justify-center py-2.5 text-[10px] font-bold transition {activeTab === item.id ? 'text-emerald-600' : 'text-slate-400'}">
          <svg class="w-5 h-5 mb-0.5" fill="currentColor" viewBox="0 0 24 24"><path d={item.icon}/></svg>
          <span>{item.label.split(' ')[0]}</span>
        </button>
      {/each}
    </nav>
  </div>
{/if}

<!-- MODAL BAYAR -->
{#if bayarModal}
  <div class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-start justify-between">
        <div>
          <h3 class="text-lg font-bold text-slate-900">Input Pembayaran</h3>
          <p class="text-xs text-slate-500">{bayarModal.nama} ({bayarModal.nis}) • {bayarModal.kelas}</p>
        </div>
        <button on:click={() => bayarModal = null} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <div class="p-3.5 rounded-2xl bg-emerald-50 border border-emerald-200 text-xs space-y-1">
        <div class="font-bold text-emerald-900">{bayarModal.jenis} — {bayarModal.periode}</div>
        <div class="text-emerald-700">Sisa Tagihan: <strong>{rp(bayarModal.sisa)}</strong></div>
      </div>

      <form on:submit={submitBayar} class="space-y-4">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Jumlah Bayar (Rp)</label>
          <input type="number" bind:value={bayarNominal} min="1" max={bayarModal.sisa} required
            class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-base font-bold text-slate-900" />
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Metode Pembayaran</label>
          <select bind:value={bayarMetode} class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm bg-slate-50">
            <option value="tunai">Tunai (Loket)</option>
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
          <button type="submit" disabled={bayarLoading} class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold shadow">
            {bayarLoading ? 'Menyimpan...' : 'Simpan & Cetak Struk'}
          </button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL KWITANSI -->
{#if kwitansiModal}
  <div class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4">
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
  <div class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl space-y-4 my-8">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-slate-900">{siswaForm.id ? 'Edit Data Siswa' : 'Tambah Siswa Baru'}</h3>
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
            <select bind:value={siswaForm.jenis_kelamin} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-slate-50">
              <option value="L">Laki-laki</option>
              <option value="P">Perempuan</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah</label>
            <select bind:value={siswaForm.unit_sekolah_id} on:change={() => siswaForm.kelas_id = ''} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-slate-50">
              <option value="">- Pilih Unit -</option>
              {#each units as u}<option value={u.id}>{u.nama}</option>{/each}
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-600 mb-1">Kelas</label>
            <select bind:value={siswaForm.kelas_id} class="w-full px-3 py-2 rounded-xl border border-slate-200 bg-slate-50">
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
            <select bind:value={siswaForm.status} class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50">
              <option value="aktif">Aktif</option>
              <option value="lulus">Lulus</option>
              <option value="pindah">Pindah</option>
              <option value="nonaktif">Nonaktif</option>
            </select>
          </div>
        {/if}

        <div class="flex gap-2 pt-3">
          <button type="button" on:click={() => siswaModal = false} class="flex-1 py-2.5 rounded-xl border border-slate-200 text-xs font-bold">Batal</button>
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold shadow">Simpan Siswa</button>
        </div>
      </form>
    </div>
  </div>
{/if}

<!-- MODAL TAMBAH KELAS -->
{#if kelasModal}
  <div class="fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="text-lg font-bold text-slate-900">Tambah Kelas Baru</h3>
        <button on:click={() => kelasModal = false} class="text-slate-400 hover:text-slate-700 font-bold">✕</button>
      </div>

      <form on:submit={saveKelas} class="space-y-3 text-sm">
        <div>
          <label class="block text-xs font-bold text-slate-600 mb-1">Unit Sekolah *</label>
          <select bind:value={kelasForm.unit_sekolah_id} required class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50">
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
          <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-600 text-white text-xs font-bold shadow">Simpan Kelas</button>
        </div>
      </form>
    </div>
  </div>
{/if}