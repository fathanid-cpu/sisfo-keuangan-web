<script>
  import { onMount, onDestroy } from 'svelte';

  const API_URL = import.meta.env.VITE_API_URL || 'https://api-sisfo.miftahulkhoirot.sch.id';

  let token = '';
  let user = null;
  let email = '';
  let password = '';
  let loginError = '';
  let loadingLogin = false;

  let tab = 'dashboard';
  let bulan = new Date().getMonth() + 1;
  let tahun = new Date().getFullYear();
  let unitId = 0;
  let liveMode = true;
  let lastUpdated = '';
  let loadingData = false;
  let timer = null;

  let stats = {
    periode: '-',
    siswa_aktif: 0,
    target: 0,
    realisasi: 0,
    sisa: 0,
    persentase: 0,
    kas_bulan_ini: 0,
    kas_hari_ini: 0,
    units: []
  };

  let searchQ = '';
  let statusFilter = 'belum_lunas';
  let tagihans = [];
  let loadingTagihan = false;
  let payModal = null;
  let payAmount = 0;
  let payMetode = 'tunai';
  let payCatatan = '';
  let payLoading = false;
  let receiptAlert = null;

  const bulanList = [
    [1, 'Januari'], [2, 'Februari'], [3, 'Maret'], [4, 'April'],
    [5, 'Mei'], [6, 'Juni'], [7, 'Juli'], [8, 'Agustus'],
    [9, 'September'], [10, 'Oktober'], [11, 'November'], [12, 'Desember']
  ];

  const rp = (n) => 'Rp ' + Number(n || 0).toLocaleString('id-ID');

  onMount(() => {
    const savedToken = localStorage.getItem('sisfo_token');
    const savedUser = localStorage.getItem('sisfo_user');
    if (savedToken && savedUser) {
      token = savedToken;
      user = JSON.parse(savedUser);
      fetchDashboard();
      startPolling();
    }
  });

  onDestroy(() => {
    if (timer) clearInterval(timer);
  });

  function startPolling() {
    if (timer) clearInterval(timer);
    timer = setInterval(() => {
      if (token && liveMode && tab === 'dashboard') {
        fetchDashboard(true);
      }
    }, 10000);
  }

  async function handleLogin(e) {
    e.preventDefault();
    loadingLogin = true;
    loginError = '';
    try {
      const res = await fetch(`${API_URL}/api/auth/login`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password })
      });
      const data = await res.json();
      if (!res.ok) {
        loginError = data.error || 'Login gagal';
      } else {
        token = data.token;
        user = data.user;
        localStorage.setItem('sisfo_token', token);
        localStorage.setItem('sisfo_user', JSON.stringify(user));
        await fetchDashboard();
        startPolling();
      }
    } catch (err) {
      loginError = 'Tidak dapat terhubung ke API Server';
    } finally {
      loadingLogin = false;
    }
  }

  function logout() {
    token = '';
    user = null;
    localStorage.removeItem('sisfo_token');
    localStorage.removeItem('sisfo_user');
    if (timer) clearInterval(timer);
  }

  async function fetchDashboard(silent = false) {
    if (!token) return;
    if (!silent) loadingData = true;
    try {
      const res = await fetch(`${API_URL}/api/dashboard?bulan=${bulan}&tahun=${tahun}&unit_id=${unitId}`, {
        headers: { Authorization: `Bearer ${token}` }
      });
      if (res.status === 401) return logout();
      const data = await res.json();
      stats = data;
      lastUpdated = new Date().toLocaleTimeString('id-ID');
    } finally {
      loadingData = false;
    }
  }

  async function fetchTagihans() {
    if (!token) return;
    loadingTagihan = true;
    try {
      const res = await fetch(`${API_URL}/api/tagihans?q=${encodeURIComponent(searchQ)}&status=${statusFilter}`, {
        headers: { Authorization: `Bearer ${token}` }
      });
      if (res.status === 401) return logout();
      tagihans = (await res.json()) || [];
    } finally {
      loadingTagihan = false;
    }
  }

  function openPayModal(item) {
    payModal = item;
    payAmount = item.sisa;
    payMetode = 'tunai';
    payCatatan = '';
  }

  async function submitPayment(e) {
    e.preventDefault();
    if (!payModal) return;
    payLoading = true;
    try {
      const res = await fetch(`${API_URL}/api/pembayarans`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${token}`
        },
        body: JSON.stringify({
          tagihan_id: payModal.id,
          jumlah_bayar: Number(payAmount),
          metode: payMetode,
          catatan: payCatatan
        })
      });
      const data = await res.json();
      if (!res.ok) {
        alert(data.error || 'Gagal memproses pembayaran');
      } else {
        receiptAlert = {
          kwitansi: data.nomor_kwitansi,
          siswa: payModal.nama,
          jumlah: payAmount,
          status: data.status_tagihan
        };
        payModal = null;
        await Promise.all([fetchTagihans(), fetchDashboard(true)]);
      }
    } finally {
      payLoading = false;
    }
  }
</script>

{#if !token}
  <div class="min-h-screen flex items-center justify-center p-4 bg-slate-50">
    <div class="w-full max-w-md bg-white border border-slate-200 rounded-2xl p-8 shadow-sm">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 text-xs font-semibold mb-4">
        <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
        SISFO Keuangan v2
      </div>
      <h1 class="text-2xl font-bold tracking-tight text-slate-900">Masuk ke Panel Keuangan</h1>
      <p class="text-sm text-slate-500 mt-1">Yayasan Pendidikan Miftahul Khoirot</p>

      {#if loginError}
        <div class="mt-4 p-3 rounded-xl bg-rose-50 border border-rose-200 text-rose-700 text-sm font-medium">
          {loginError}
        </div>
      {/if}

      <form on:submit={handleLogin} class="mt-6 space-y-4">
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 mb-1.5">Email Admin / Bendahara</label>
          <input type="email" bind:value={email} required placeholder="bendahara@miftahulkhoirot.sch.id"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:outline-none" />
        </div>
        <div>
          <label class="block text-xs font-semibold uppercase tracking-wider text-slate-600 mb-1.5">Password</label>
          <input type="password" bind:value={password} required placeholder="••••••••"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-emerald-600 focus:outline-none" />
        </div>
        <button type="submit" disabled={loadingLogin}
          class="w-full rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-2.5 text-sm transition disabled:opacity-50">
          {loadingLogin ? 'Memverifikasi...' : 'Masuk Dashboard'}
        </button>
      </form>
    </div>
  </div>
{:else}
  <div class="min-h-screen flex flex-col">
    <header class="sticky top-0 z-30 bg-white/90 backdrop-blur border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
        <div class="flex items-center gap-6">
          <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white font-bold flex items-center justify-center text-sm">MK</div>
            <div>
              <div class="font-bold text-sm leading-tight text-slate-900">SISFO Keuangan</div>
              <div class="text-[11px] text-slate-500">Miftahul Khoirot</div>
            </div>
          </div>

          <nav class="flex items-center gap-1 bg-slate-100 p-1 rounded-xl">
            <button on:click={() => { tab = 'dashboard'; fetchDashboard(); }}
              class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition {tab === 'dashboard' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-600 hover:text-slate-900'}">
              Quickcount Dashboard
            </button>
            <button on:click={() => { tab = 'loket'; fetchTagihans(); }}
              class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition {tab === 'loket' ? 'bg-white text-slate-900 shadow-sm' : 'text-slate-600 hover:text-slate-900'}">
              Loket Pembayaran
            </button>
          </nav>
        </div>

        <div class="flex items-center gap-3">
          <div class="hidden sm:flex items-center gap-2 text-xs text-slate-500">
            <span class="w-2 h-2 rounded-full {liveMode ? 'bg-emerald-500 animate-pulse' : 'bg-slate-300'}"></span>
            <span>{liveMode ? `Live • ${lastUpdated}` : 'Paused'}</span>
          </div>
          <span class="text-xs font-semibold text-slate-700 hidden md:inline">{user?.name}</span>
          <button on:click={logout} class="text-xs font-semibold text-rose-600 hover:bg-rose-50 px-3 py-1.5 rounded-lg border border-slate-200">
            Keluar
          </button>
        </div>
      </div>
    </header>

    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">
      {#if tab === 'dashboard'}
        <div class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 flex flex-wrap items-center justify-between gap-4 shadow-sm">
          <div>
            <div class="flex items-center gap-2">
              <h2 class="text-lg font-bold tracking-tight text-slate-900">Ikhtisar Keuangan Real-Time</h2>
              <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">
                {stats.periode}
              </span>
            </div>
            <p class="text-xs text-slate-500 mt-0.5">Perpindahan periode dan unit diproses instan tanpa memuat ulang halaman</p>
          </div>

          <div class="flex flex-wrap items-center gap-2 bg-slate-50 p-1.5 rounded-xl border border-slate-200">
            <select bind:value={bulan} on:change={() => fetchDashboard()} class="bg-white border border-slate-200 rounded-lg px-3 py-1.5 text-xs font-semibold">
              {#each bulanList as [val, label]}
                <option value={val}>{label}</option>
              {/each}
            </select>

            <select bind:value={tahun} on:change={() => fetchDashboard()} class="bg-white border border-slate-200 rounded-lg px-3 py-1.5 text-xs font-semibold">
              {#each [2027, 2026, 2025, 2024] as y}
                <option value={y}>{y}</option>
              {/each}
            </select>

            {#if !user?.unit_sekolah_id}
              <select bind:value={unitId} on:change={() => fetchDashboard()} class="bg-white border border-slate-200 rounded-lg px-3 py-1.5 text-xs font-semibold">
                <option value={0}>Semua Unit</option>
                <option value={1}>RA</option>
                <option value={2}>MI</option>
                <option value={3}>MTs</option>
                <option value={4}>MA</option>
              </select>
            {/if}

            <button on:click={() => { liveMode = !liveMode; }}
              class="px-3 py-1.5 rounded-lg text-xs font-semibold border {liveMode ? 'bg-emerald-600 text-white border-emerald-600' : 'bg-white text-slate-600 border-slate-200'}">
              {liveMode ? 'Auto-Sync ON' : 'Auto-Sync OFF'}
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Target Tagihan Bersih</div>
            <div class="text-2xl font-bold text-slate-900 mt-2 tabular-nums">{rp(stats.target)}</div>
            <div class="text-xs text-slate-500 mt-2">{stats.siswa_aktif} siswa aktif terdata</div>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
            <div class="flex items-center justify-between">
              <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Realisasi Periode</span>
              <span class="text-xs font-bold text-emerald-600 tabular-nums">{stats.persentase}%</span>
            </div>
            <div class="text-2xl font-bold text-emerald-600 mt-2 tabular-nums">{rp(stats.realisasi)}</div>
            <div class="w-full h-1.5 bg-slate-100 rounded-full overflow-hidden mt-3">
              <div class="h-full bg-emerald-500 transition-all duration-300" style="width: {Math.min(100, stats.persentase)}%"></div>
            </div>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Kas Masuk Aktual</div>
            <div class="text-2xl font-bold text-sky-600 mt-2 tabular-nums">{rp(stats.kas_bulan_ini)}</div>
            <div class="text-xs text-slate-500 mt-2 tabular-nums">Hari ini: <strong class="text-slate-700">{rp(stats.kas_hari_ini)}</strong></div>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
            <div class="text-xs font-bold uppercase tracking-wider text-slate-400">Sisa Piutang / Tunggakan</div>
            <div class="text-2xl font-bold mt-2 tabular-nums {stats.sisa > 0 ? 'text-rose-600' : 'text-emerald-600'}">{rp(stats.sisa)}</div>
            <div class="text-xs text-slate-500 mt-2">{stats.sisa > 0 ? 'Belum terbayar periode ini' : 'Periode ini lunas 100%'}</div>
          </div>
        </div>

        <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm">
          <div class="flex items-center justify-between mb-4">
            <h3 class="font-bold text-base text-slate-900">Kolektibilitas per Unit Sekolah</h3>
            {#if loadingData}
              <span class="text-xs text-emerald-600 font-semibold">Memperbarui...</span>
            {/if}
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            {#each stats.units || [] as u}
              <div class="border border-slate-200 rounded-xl p-4 hover:border-slate-300 transition">
                <div class="flex items-center justify-between">
                  <div>
                    <div class="font-bold text-sm text-slate-900">{u.nama}</div>
                    <div class="text-xs text-slate-500 tabular-nums mt-0.5">{u.siswa} siswa &bull; Target {rp(u.target)}</div>
                  </div>
                  <div class="text-lg font-bold text-emerald-600 tabular-nums">{u.persen}%</div>
                </div>
                <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden mt-3">
                  <div class="h-full bg-emerald-500 transition-all duration-300" style="width: {Math.min(100, u.persen)}%"></div>
                </div>
                <div class="flex justify-between text-xs mt-2.5 tabular-nums">
                  <span class="text-emerald-700 font-semibold">Masuk: {rp(u.masuk)}</span>
                  <span class="{u.sisa > 0 ? 'text-rose-600' : 'text-slate-400'} font-semibold">Sisa: {rp(u.sisa)}</span>
                </div>
              </div>
            {/each}
          </div>
        </div>
      {:else}
        {#if receiptAlert}
          <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4 flex items-center justify-between gap-4">
            <div class="text-sm text-emerald-900">
              Pembayaran <strong>{receiptAlert.siswa}</strong> sebesar <strong class="tabular-nums">{rp(receiptAlert.jumlah)}</strong> berhasil dicatat!
              No. Kwitansi: <code class="px-2 py-0.5 bg-white rounded border border-emerald-200 font-bold">{receiptAlert.kwitansi}</code>
            </div>
            <button on:click={() => (receiptAlert = null)} class="text-xs font-bold text-emerald-700 px-3 py-1 rounded-lg bg-white border border-emerald-200">
              Tutup
            </button>
          </div>
        {/if}

        <div class="bg-white border border-slate-200 rounded-2xl p-5 shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3">
            <div>
              <h2 class="text-lg font-bold text-slate-900">Loket Pembayaran Cepat</h2>
              <p class="text-xs text-slate-500">Cari nama atau NIS siswa untuk mencatat setoran SPP/tagihan secara instan</p>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <input type="text" bind:value={searchQ} on:input={fetchTagihans} placeholder="Ketik Nama / NIS siswa..."
                class="rounded-xl border border-slate-300 px-3.5 py-2 text-sm w-64 focus:border-emerald-600 focus:outline-none" />

              <select bind:value={statusFilter} on:change={fetchTagihans} class="rounded-xl border border-slate-300 px-3 py-2 text-sm font-semibold">
                <option value="belum_lunas">Belum Lunas</option>
                <option value="cicilan">Cicilan</option>
                <option value="lunas">Lunas</option>
                <option value="">Semua Status</option>
              </select>
            </div>
          </div>

          <div class="overflow-x-auto border border-slate-200 rounded-xl">
            <table class="w-full text-sm tabular-nums">
              <thead class="bg-slate-50 border-b border-slate-200 text-xs uppercase text-slate-500">
                <tr>
                  <th class="text-left py-3 px-4">Siswa</th>
                  <th class="text-left py-3 px-4">Unit / Kelas</th>
                  <th class="text-left py-3 px-4">Tagihan</th>
                  <th class="text-right py-3 px-4">Target</th>
                  <th class="text-right py-3 px-4">Sisa</th>
                  <th class="text-center py-3 px-4">Status</th>
                  <th class="text-right py-3 px-4">Aksi</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200">
                {#if loadingTagihan}
                  <tr><td colspan="7" class="py-8 text-center text-slate-400">Memuat data tagihan...</td></tr>
                {:else if tagihans.length === 0}
                  <tr><td colspan="7" class="py-8 text-center text-slate-400">Tidak ada tagihan yang cocok.</td></tr>
                {:else}
                  {#each tagihans as item}
                    <tr class="hover:bg-slate-50">
                      <td class="py-3 px-4">
                        <div class="font-bold text-slate-900">{item.nama}</div>
                        <div class="text-xs text-slate-500 font-mono">{item.nis}</div>
                      </td>
                      <td class="py-3 px-4">
                        <span class="px-2 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700">{item.unit}</span>
                        <span class="text-xs text-slate-500 ml-1">{item.kelas}</span>
                      </td>
                      <td class="py-3 px-4">
                        <div class="font-medium text-slate-800">{item.jenis}</div>
                        <div class="text-xs text-slate-500">{item.periode}</div>
                      </td>
                      <td class="py-3 px-4 text-right">{rp(item.target)}</td>
                      <td class="py-3 px-4 text-right font-bold {item.sisa > 0 ? 'text-rose-600' : 'text-slate-400'}">{rp(item.sisa)}</td>
                      <td class="py-3 px-4 text-center">
                        <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold
                          {item.status === 'lunas' ? 'bg-emerald-50 text-emerald-700' : item.status === 'cicilan' ? 'bg-amber-50 text-amber-700' : 'bg-rose-50 text-rose-700'}">
                          {item.status.replace('_', ' ')}
                        </span>
                      </td>
                      <td class="py-3 px-4 text-right">
                        {#if item.sisa > 0}
                          <button on:click={() => openPayModal(item)}
                            class="px-3 py-1.5 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold">
                            Bayar
                          </button>
                        {:else}
                          <span class="text-xs text-slate-400">Lunas</span>
                        {/if}
                      </td>
                    </tr>
                  {/each}
                {/if}
              </tbody>
            </table>
          </div>
        </div>
      {/if}
    </main>
  </div>

  {#if payModal}
    <div class="fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center p-4">
      <div class="bg-white border border-slate-200 rounded-2xl max-w-md w-full p-6 shadow-xl">
        <h3 class="text-lg font-bold text-slate-900">Input Pembayaran</h3>
        <p class="text-xs text-slate-500 mt-1">{payModal.nama} ({payModal.unit} - {payModal.kelas}) &bull; {payModal.jenis}</p>

        <form on:submit={submitPayment} class="mt-4 space-y-4">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Nominal Bayar (Sisa: {rp(payModal.sisa)})</label>
            <input type="number" step="1" min="1" max={payModal.sisa} bind:value={payAmount} required
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm font-bold tabular-nums focus:border-emerald-600 focus:outline-none" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Metode Pembayaran</label>
            <select bind:value={payMetode} class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm font-semibold">
              <option value="tunai">Tunai</option>
              <option value="transfer">Transfer Bank</option>
              <option value="qris">QRIS</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Catatan (Opsional)</label>
            <input type="text" bind:value={payCatatan} placeholder="Contoh: Setoran wali murid"
              class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm" />
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" on:click={() => (payModal = null)} class="px-4 py-2 rounded-xl border border-slate-200 text-xs font-semibold text-slate-600">
              Batal
            </button>
            <button type="submit" disabled={payLoading} class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold">
              {payLoading ? 'Menyimpan...' : 'Simpan & Terbitkan Kwitansi'}
            </button>
          </div>
        </form>
      </div>
    </div>
  {/if}
{/if}
