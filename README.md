<!doctype html>
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Persediaan Barang</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="/_sdk/data_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Plus Jakarta Sans', sans-serif; }
    .toast { animation: slideIn 0.3s ease, fadeOut 0.3s ease 2.5s forwards; }
    @keyframes slideIn { from { transform: translateY(-20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
    @keyframes fadeOut { to { opacity: 0; transform: translateY(-10px); } }
    .row-enter { animation: rowIn 0.3s ease; }
    @keyframes rowIn { from { opacity: 0; transform: translateX(-10px); } to { opacity: 1; transform: translateX(0); } }
  </style>
  <style>body { box-sizing: border-box; }</style>
 </head>
 <body class="h-full">
  <div id="app" class="h-full w-full overflow-auto" style="background-color: #0f172a; color: #e2e8f0;">
   <!-- Toast -->
   <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2"></div>
   <div class="max-w-4xl mx-auto p-4 sm:p-6 lg:p-8">
    <!-- Header -->
    <div class="mb-8">
     <div class="flex items-center gap-3 mb-2">
      <div class="w-10 h-10 rounded-lg flex items-center justify-center" style="background-color: #22d3ee;">
       <i data-lucide="package" style="width:22px;height:22px;color:#0f172a;"></i>
      </div>
      <h1 id="app-title" class="text-2xl sm:text-3xl font-bold" style="color: #f1f5f9;">Persediaan Barang</h1>
     </div>
     <p class="text-sm" style="color: #94a3b8;">Kelola stok barang Anda. Stok berkurang saat barang diambil.</p>
    </div><!-- Add Form -->
    <div class="rounded-xl p-5 mb-6" style="background-color: #1e293b; border: 1px solid #334155;">
     <h2 class="font-semibold mb-4 text-sm uppercase tracking-wider" style="color: #22d3ee;">Tambah Barang Baru</h2>
     <form id="add-form" class="flex flex-col sm:flex-row gap-3">
      <input id="inp-nama" type="text" placeholder="Nama Barang" required class="flex-1 px-4 py-2.5 rounded-lg text-sm outline-none focus:ring-2" style="background-color: #0f172a; border: 1px solid #334155; color: #e2e8f0; --tw-ring-color: #22d3ee;"> <input id="inp-satuan" type="text" placeholder="Satuan (pcs, kg, dll)" required class="w-full sm:w-36 px-4 py-2.5 rounded-lg text-sm outline-none focus:ring-2" style="background-color: #0f172a; border: 1px solid #334155; color: #e2e8f0; --tw-ring-color: #22d3ee;"> <input id="inp-stok" type="number" min="0" placeholder="Stok" required class="w-full sm:w-28 px-4 py-2.5 rounded-lg text-sm outline-none focus:ring-2" style="background-color: #0f172a; border: 1px solid #334155; color: #e2e8f0; --tw-ring-color: #22d3ee;"> <button type="submit" id="btn-add" class="px-5 py-2.5 rounded-lg font-semibold text-sm flex items-center justify-center gap-2 transition-all hover:brightness-110 active:scale-95" style="background-color: #22d3ee; color: #0f172a;"> <i data-lucide="plus" style="width:16px;height:16px;"></i> Tambah </button>
     </form>
    </div><!-- Table --> <!-- Tabs Navigation -->
    <div class="flex gap-2 mb-6 border-b" style="border-color: #334155;"><button id="tab-barang" class="px-4 py-3 font-semibold text-sm transition" style="color: #22d3ee; border-bottom: 2px solid #22d3ee;">Daftar Barang</button> <button id="tab-riwayat" class="px-4 py-3 font-semibold text-sm transition" style="color: #64748b; border-bottom: 2px solid transparent;">Riwayat Transaksi</button>
    </div><!-- Barang Tab -->
    <div id="tab-barang-content"><!-- Search Bar -->
     <div class="mb-4 flex gap-2">
      <div class="flex-1 relative"><i data-lucide="search" style="width:18px;height:18px;position:absolute;left:12px;top:50%;transform:translateY(-50%);color:#64748b;"></i> <input id="search-input" type="text" placeholder="Cari nama barang..." class="w-full pl-10 pr-4 py-2.5 rounded-lg text-sm outline-none focus:ring-2" style="background-color: #1e293b; border: 1px solid #334155; color: #e2e8f0; --tw-ring-color: #22d3ee;">
      </div><button id="btn-export" class="px-4 py-2.5 rounded-lg font-semibold text-sm flex items-center gap-2 transition hover:brightness-110" style="background-color: #22d3ee; color: #0f172a;"> <i data-lucide="download" style="width:16px;height:16px;"></i> Export </button>
     </div>
     <div class="rounded-xl overflow-hidden" style="background-color: #1e293b; border: 1px solid #334155;">
      <div class="overflow-x-auto">
       <table class="w-full text-sm">
        <thead>
         <tr style="background-color: #334155;">
          <th class="px-4 py-3 text-left font-semibold w-16" style="color: #94a3b8;">No</th>
          <th class="px-4 py-3 text-left font-semibold" style="color: #94a3b8;">Nama Barang</th>
          <th class="px-4 py-3 text-left font-semibold w-28" style="color: #94a3b8;">Satuan</th>
          <th class="px-4 py-3 text-center font-semibold w-32" style="color: #94a3b8;">Stok</th>
          <th class="px-4 py-3 text-center font-semibold w-40" style="color: #94a3b8;">Ambil</th>
          <th class="px-4 py-3 text-center font-semibold w-20" style="color: #94a3b8;">Hapus</th>
         </tr>
        </thead>
        <tbody id="table-body"></tbody>
       </table>
      </div><!-- Empty State -->
      <div id="empty-state" class="py-16 text-center hidden">
       <i data-lucide="inbox" style="width:48px;height:48px;color:#334155;margin:0 auto 12px;display:block;"></i>
       <p style="color: #64748b;" class="font-medium">Belum ada barang</p>
       <p style="color: #475569;" class="text-xs mt-1">Tambahkan barang pertama Anda di atas</p>
      </div>
     </div><!-- Summary -->
     <div id="summary" class="mt-4 text-right text-xs font-medium" style="color: #64748b;"></div>
    </div><!-- Riwayat Tab -->
    <div id="tab-riwayat-content" class="hidden">
     <div class="rounded-xl overflow-hidden" style="background-color: #1e293b; border: 1px solid #334155;">
      <div class="overflow-x-auto">
       <table class="w-full text-sm">
        <thead>
         <tr style="background-color: #334155;">
          <th class="px-4 py-3 text-left font-semibold" style="color: #94a3b8;">No</th>
          <th class="px-4 py-3 text-left font-semibold" style="color: #94a3b8;">Tanggal &amp; Jam</th>
          <th class="px-4 py-3 text-left font-semibold" style="color: #94a3b8;">Nama Barang</th>
          <th class="px-4 py-3 text-left font-semibold w-24" style="color: #94a3b8;">Satuan</th>
          <th class="px-4 py-3 text-center font-semibold w-32" style="color: #94a3b8;">Jumlah Diambil</th>
         </tr>
        </thead>
        <tbody id="riwayat-body"></tbody>
       </table>
      </div>
      <div id="riwayat-empty" class="py-16 text-center hidden">
       <i data-lucide="history" style="width:48px;height:48px;color:#334155;margin:0 auto 12px;display:block;"></i>
       <p style="color: #64748b;" class="font-medium">Belum ada riwayat</p>
       <p style="color: #475569;" class="text-xs mt-1">Ambil barang untuk mencatat transaksi</p>
      </div>
     </div>
    </div>
   </div><!-- Take Modal -->
   <div id="take-modal" class="fixed inset-0 z-40 hidden items-center justify-center p-4" style="background: rgba(0,0,0,0.6); display:none;">
    <div class="rounded-xl p-6 w-full max-w-sm" style="background-color: #1e293b; border: 1px solid #334155;">
     <h3 class="font-bold text-lg mb-1" style="color: #f1f5f9;">Kelola Stok</h3>
     <p id="take-item-name" class="text-sm mb-4" style="color: #94a3b8;"></p><!-- Action Tabs -->
     <div class="flex gap-2 mb-4 p-1 rounded-lg" style="background-color: #0f172a;">
      <button id="action-ambil" class="flex-1 py-2 rounded-md font-semibold text-xs transition" style="background-color: #22d3ee; color: #0f172a;">Ambil</button> <button id="action-tambah" class="flex-1 py-2 rounded-md font-semibold text-xs transition" style="background-color: transparent; color: #64748b;">Tambah</button>
     </div><label class="text-xs font-semibold mb-1 block" style="color: #94a3b8;" for="inp-take-qty">Jumlah</label> <input id="inp-take-qty" type="number" min="1" class="w-full px-4 py-2.5 rounded-lg text-sm outline-none focus:ring-2 mb-4" style="background-color: #0f172a; border: 1px solid #334155; color: #e2e8f0; --tw-ring-color: #22d3ee;">
     <div class="flex gap-3">
      <button id="btn-take-cancel" class="flex-1 py-2.5 rounded-lg font-semibold text-sm transition hover:brightness-110" style="background-color: #334155; color: #e2e8f0;">Batal</button> <button id="btn-take-confirm" class="flex-1 py-2.5 rounded-lg font-semibold text-sm transition hover:brightness-110" style="background-color: #22d3ee; color: #0f172a;">Ambil</button>
     </div>
     <p id="take-error" class="text-xs mt-2 hidden" style="color: #f87171;"></p>
    </div>
   </div><!-- Delete Confirm Modal -->
   <div id="delete-modal" class="fixed inset-0 z-40 hidden items-center justify-center p-4" style="background: rgba(0,0,0,0.6);">
    <div class="rounded-xl p-6 w-full max-w-sm" style="background-color: #1e293b; border: 1px solid #334155;">
     <h3 class="font-bold text-lg mb-1" style="color: #f1f5f9;">Hapus Barang?</h3>
     <p id="delete-item-name" class="text-sm mb-4" style="color: #94a3b8;"></p>
     <div class="flex gap-3">
      <button id="btn-del-cancel" class="flex-1 py-2.5 rounded-lg font-semibold text-sm transition hover:brightness-110" style="background-color: #334155; color: #e2e8f0;">Batal</button> <button id="btn-del-confirm" class="flex-1 py-2.5 rounded-lg font-semibold text-sm transition hover:brightness-110" style="background-color: #f87171; color: #0f172a;">Hapus</button>
     </div>
    </div>
   </div>
  </div>
  <script>
  // ---- State ----
  let items = [];
  let transactions = [];
  let takeTarget = null;
  let deleteTarget = null;
  let filteredItems = [];
  let currentAction = 'ambil';

  const defaultConfig = {
    app_title: 'Persediaan Barang',
    background_color: '#0f172a',
    surface_color: '#1e293b',
    text_color: '#e2e8f0',
    primary_action: '#22d3ee',
    secondary_action: '#334155',
    font_family: 'Plus Jakarta Sans',
    font_size: 14
  };

  // ---- Toast ----
  function showToast(msg, type = 'success') {
    const c = document.getElementById('toast-container');
    const t = document.createElement('div');
    t.className = 'toast px-4 py-3 rounded-lg text-sm font-medium shadow-lg';
    t.style.background = type === 'success' ? '#22d3ee' : '#f87171';
    t.style.color = '#0f172a';
    t.textContent = msg;
    c.appendChild(t);
    setTimeout(() => t.remove(), 3000);
  }

  // ---- Render Table ----
  function renderTable() {
    const tbody = document.getElementById('table-body');
    const empty = document.getElementById('empty-state');
    const summary = document.getElementById('summary');
    const displayItems = filteredItems.length > 0 ? filteredItems : items;

    if (displayItems.length === 0) {
      tbody.innerHTML = '';
      empty.style.display = 'block';
      empty.classList.remove('hidden');
      summary.textContent = '';
      return;
    }

    empty.style.display = 'none';
    empty.classList.add('hidden');

    const existingRows = new Map([...tbody.querySelectorAll('tr[data-id]')].map(r => [r.dataset.id, r]));
    const fragment = document.createDocumentFragment();

    displayItems.forEach((item, i) => {
      const id = item.__backendId;
      let row = existingRows.get(id);
      if (row) {
        row.querySelector('.cell-no').textContent = i + 1;
        row.querySelector('.cell-nama').textContent = item.nama_barang;
        row.querySelector('.cell-satuan').textContent = item.satuan;
        const stokEl = row.querySelector('.cell-stok');
        stokEl.textContent = item.stok;
        stokEl.style.color = item.stok <= 0 ? '#f87171' : item.stok <= 5 ? '#fbbf24' : '#22d3ee';
        const takeBtn = row.querySelector('.btn-take');
        takeBtn.disabled = item.stok <= 0;
        takeBtn.style.opacity = item.stok <= 0 ? '0.4' : '1';
        existingRows.delete(id);
        fragment.appendChild(row);
      } else {
        row = document.createElement('tr');
        row.dataset.id = id;
        row.className = 'row-enter';
        row.style.borderBottom = '1px solid #334155';
        const stokColor = item.stok <= 0 ? '#f87171' : item.stok <= 5 ? '#fbbf24' : '#22d3ee';
        row.innerHTML = `
          <td class="px-4 py-3 cell-no" style="color:#94a3b8;">${i + 1}</td>
          <td class="px-4 py-3 cell-nama font-medium">${esc(item.nama_barang)}</td>
          <td class="px-4 py-3 cell-satuan" style="color:#94a3b8;">${esc(item.satuan)}</td>
          <td class="px-4 py-3 text-center cell-stok font-bold" style="color:${stokColor};">${item.stok}</td>
          <td class="px-4 py-3 text-center">
            <button class="btn-take px-3 py-1.5 rounded-lg text-xs font-semibold transition hover:brightness-110 active:scale-95"
              style="background-color:#22d3ee;color:#0f172a;opacity:${item.stok <= 0 ? '0.4' : '1'};" ${item.stok <= 0 ? 'disabled' : ''}>
              <span class="flex items-center gap-1 justify-center"><i data-lucide="minus-circle" style="width:14px;height:14px;"></i> Ambil</span>
            </button>
          </td>
          <td class="px-4 py-3 text-center">
            <button class="btn-del p-1.5 rounded-lg transition hover:brightness-125" style="color:#f87171;">
              <i data-lucide="trash-2" style="width:16px;height:16px;"></i>
            </button>
          </td>`;
        row.querySelector('.btn-take').addEventListener('click', () => openTakeModal(item));
        row.querySelector('.btn-del').addEventListener('click', () => openDeleteModal(item));
        fragment.appendChild(row);
      }
    });

    existingRows.forEach(r => r.remove());
    tbody.innerHTML = '';
    tbody.appendChild(fragment);
    lucide.createIcons();

    const total = displayItems.reduce((s, it) => s + (it.stok || 0), 0);
    summary.textContent = `Total: ${displayItems.length} barang • ${total} unit`;
  }

  function renderRiwayat() {
    const tbody = document.getElementById('riwayat-body');
    const empty = document.getElementById('riwayat-empty');
    const sortedTx = [...transactions].reverse();

    if (sortedTx.length === 0) {
      tbody.innerHTML = '';
      empty.style.display = 'block';
      empty.classList.remove('hidden');
      return;
    }

    empty.style.display = 'none';
    empty.classList.add('hidden');

    const existingRows = new Map([...tbody.querySelectorAll('tr[data-tx-id]')].map(r => [r.dataset.txId, r]));
    const fragment = document.createDocumentFragment();

    sortedTx.forEach((tx, i) => {
      const txId = tx.__backendId;
      let row = existingRows.get(txId);
      if (row) {
        row.querySelector('.tx-no').textContent = i + 1;
        row.querySelector('.tx-date').textContent = formatDateTime(tx.created_at);
        row.querySelector('.tx-nama').textContent = tx.nama_barang;
        row.querySelector('.tx-satuan').textContent = tx.satuan;
        row.querySelector('.tx-qty').textContent = tx.jumlah_diambil;
        existingRows.delete(txId);
        fragment.appendChild(row);
      } else {
        row = document.createElement('tr');
        row.dataset.txId = txId;
        row.className = 'row-enter';
        row.style.borderBottom = '1px solid #334155';
        row.innerHTML = `
          <td class="px-4 py-3 tx-no" style="color:#94a3b8;">1</td>
          <td class="px-4 py-3 tx-date text-xs" style="color:#94a3b8;"></td>
          <td class="px-4 py-3 tx-nama font-medium">${esc(tx.nama_barang)}</td>
          <td class="px-4 py-3 tx-satuan" style="color:#94a3b8;">${esc(tx.satuan)}</td>
          <td class="px-4 py-3 text-center tx-qty font-semibold" style="color:#22d3ee;">${tx.jumlah_diambil}</td>`;
        row.querySelector('.tx-date').textContent = formatDateTime(tx.created_at);
        row.querySelector('.tx-no').textContent = i + 1;
        fragment.appendChild(row);
      }
    });

    existingRows.forEach(r => r.remove());
    tbody.innerHTML = '';
    tbody.appendChild(fragment);
    lucide.createIcons();
  }

  function formatDateTime(iso) {
    const d = new Date(iso);
    const dd = String(d.getDate()).padStart(2, '0');
    const mm = String(d.getMonth() + 1).padStart(2, '0');
    const yyyy = d.getFullYear();
    const hh = String(d.getHours()).padStart(2, '0');
    const min = String(d.getMinutes()).padStart(2, '0');
    return `${dd}/${mm}/${yyyy} ${hh}:${min}`;
  }

  function esc(s) { const d = document.createElement('div'); d.textContent = s; return d.innerHTML; }

  // ---- Take Modal ----
  function openTakeModal(item) {
    takeTarget = item;
    currentAction = 'ambil';
    document.getElementById('take-item-name').textContent = `${item.nama_barang} — Stok: ${item.stok} ${item.satuan}`;
    document.getElementById('inp-take-qty').value = 1;
    document.getElementById('inp-take-qty').max = item.stok;
    document.getElementById('take-error').classList.add('hidden');
    document.getElementById('action-ambil').style.backgroundColor = '#22d3ee';
    document.getElementById('action-ambil').style.color = '#0f172a';
    document.getElementById('action-tambah').style.backgroundColor = 'transparent';
    document.getElementById('action-tambah').style.color = '#64748b';
    document.getElementById('btn-take-confirm').textContent = 'Ambil';
    const m = document.getElementById('take-modal');
    m.style.display = 'flex';
    m.classList.remove('hidden');
  }

  function closeTakeModal() {
    takeTarget = null;
    const m = document.getElementById('take-modal');
    m.style.display = 'none';
    m.classList.add('hidden');
  }

  async function confirmTake() {
    if (!takeTarget) return;
    const qty = parseInt(document.getElementById('inp-take-qty').value);
    const err = document.getElementById('take-error');
    if (!qty || qty <= 0) { err.textContent = 'Jumlah harus lebih dari 0'; err.classList.remove('hidden'); return; }
    
    const btn = document.getElementById('btn-take-confirm');
    btn.disabled = true; btn.textContent = '...';
    
    let newStok;
    if (currentAction === 'ambil') {
      if (qty > takeTarget.stok) { err.textContent = `Stok hanya tersedia ${takeTarget.stok}`; err.classList.remove('hidden'); btn.disabled = false; btn.textContent = 'Ambil'; return; }
      newStok = takeTarget.stok - qty;
    } else {
      newStok = takeTarget.stok + qty;
    }
    
    const updated = { 
      ...takeTarget, 
      stok: newStok
    };
    const result = await window.dataSdk.update(updated);
    
    if (result.isOk) {
      if (currentAction === 'ambil') {
        const tx = { 
          nama_barang: takeTarget.nama_barang, 
          satuan: takeTarget.satuan, 
          jumlah_diambil: qty, 
          jenis_record: 'transaksi', 
          created_at: new Date().toISOString(),
          stok: 0
        };
        await window.dataSdk.create(tx);
        showToast(`${qty} ${takeTarget.satuan} ${takeTarget.nama_barang} diambil`);
      } else {
        showToast(`${qty} ${takeTarget.satuan} ${takeTarget.nama_barang} ditambahkan`);
      }
      closeTakeModal();
    } else {
      err.textContent = currentAction === 'ambil' ? 'Gagal mengambil barang' : 'Gagal menambah barang'; 
      err.classList.remove('hidden');
      btn.disabled = false; 
      btn.textContent = currentAction === 'ambil' ? 'Ambil' : 'Tambah';
    }
  }

  // ---- Delete Modal ----
  function openDeleteModal(item) {
    deleteTarget = item;
    document.getElementById('delete-item-name').textContent = `Hapus "${item.nama_barang}" dari daftar?`;
    const m = document.getElementById('delete-modal');
    m.style.display = 'flex'; 
    m.classList.remove('hidden');
  }

  function closeDeleteModal() {
    deleteTarget = null;
    const m = document.getElementById('delete-modal');
    m.style.display = 'none'; 
    m.classList.add('hidden');
  }

  async function confirmDelete() {
    if (!deleteTarget) return;
    const btn = document.getElementById('btn-del-confirm');
    btn.disabled = true; 
    btn.textContent = '...';
    const result = await window.dataSdk.delete(deleteTarget);
    btn.disabled = false; 
    btn.textContent = 'Hapus';
    if (result.isOk) { 
      showToast(`${deleteTarget.nama_barang} dihapus`); 
      closeDeleteModal(); 
    } else { 
      showToast('Gagal menghapus', 'error'); 
      closeDeleteModal(); 
    }
  }

  // ---- Event Listeners ----
  document.getElementById('add-form').addEventListener('submit', async (e) => {
    e.preventDefault();
    if (items.length >= 999) { showToast('Batas maksimum 999 barang tercapai', 'error'); return; }
    const nama = document.getElementById('inp-nama').value.trim();
    const satuan = document.getElementById('inp-satuan').value.trim();
    const stok = parseInt(document.getElementById('inp-stok').value) || 0;
    if (!nama || !satuan) return;

    const btn = document.getElementById('btn-add');
    btn.disabled = true;
    const result = await window.dataSdk.create({ nama_barang: nama, satuan, stok, jenis_record: 'barang', created_at: new Date().toISOString() });
    btn.disabled = false;
    if (result.isOk) { 
      e.target.reset(); 
      showToast(`${nama} ditambahkan`); 
    } else { 
      showToast('Gagal menambahkan barang', 'error'); 
    }
  });

  document.getElementById('btn-take-cancel').addEventListener('click', closeTakeModal);
  document.getElementById('btn-take-confirm').addEventListener('click', confirmTake);
  document.getElementById('btn-del-cancel').addEventListener('click', closeDeleteModal);
  document.getElementById('btn-del-confirm').addEventListener('click', confirmDelete);

  document.getElementById('action-ambil').addEventListener('click', () => {
    currentAction = 'ambil';
    document.getElementById('action-ambil').style.backgroundColor = '#22d3ee';
    document.getElementById('action-ambil').style.color = '#0f172a';
    document.getElementById('action-tambah').style.backgroundColor = 'transparent';
    document.getElementById('action-tambah').style.color = '#64748b';
    document.getElementById('btn-take-confirm').textContent = 'Ambil';
    document.getElementById('take-error').classList.add('hidden');
  });

  document.getElementById('action-tambah').addEventListener('click', () => {
    currentAction = 'tambah';
    document.getElementById('action-tambah').style.backgroundColor = '#22d3ee';
    document.getElementById('action-tambah').style.color = '#0f172a';
    document.getElementById('action-ambil').style.backgroundColor = 'transparent';
    document.getElementById('action-ambil').style.color = '#64748b';
    document.getElementById('btn-take-confirm').textContent = 'Tambah';
    document.getElementById('take-error').classList.add('hidden');
  });

  document.getElementById('search-input').addEventListener('input', (e) => {
    const q = e.target.value.toLowerCase();
    if (q === '') {
      filteredItems = [];
    } else {
      filteredItems = items.filter(it => it.nama_barang.toLowerCase().includes(q));
    }
    renderTable();
  });

  document.getElementById('tab-barang').addEventListener('click', () => {
    document.getElementById('tab-barang-content').classList.remove('hidden');
    document.getElementById('tab-riwayat-content').classList.add('hidden');
    document.getElementById('tab-barang').style.color = '#22d3ee';
    document.getElementById('tab-barang').style.borderBottomColor = '#22d3ee';
    document.getElementById('tab-riwayat').style.color = '#64748b';
    document.getElementById('tab-riwayat').style.borderBottomColor = 'transparent';
  });

  document.getElementById('tab-riwayat').addEventListener('click', () => {
    document.getElementById('tab-riwayat-content').classList.remove('hidden');
    document.getElementById('tab-barang-content').classList.add('hidden');
    document.getElementById('tab-riwayat').style.color = '#22d3ee';
    document.getElementById('tab-riwayat').style.borderBottomColor = '#22d3ee';
    document.getElementById('tab-barang').style.color = '#64748b';
    document.getElementById('tab-barang').style.borderBottomColor = 'transparent';
    renderRiwayat();
  });

  document.getElementById('btn-export').addEventListener('click', () => {
    if (items.length === 0) {
      showToast('Tidak ada data untuk diekspor', 'error');
      return;
    }
    let csv = 'No,Nama Barang,Satuan,Stok\n';
    items.forEach((item, i) => {
      csv += `${i + 1},"${item.nama_barang.replace(/"/g, '""')}","${item.satuan}",${item.stok}\n`;
    });
    const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
    const link = document.createElement('a');
    link.href = URL.createObjectURL(blob);
    link.download = `persediaan_${new Date().toISOString().slice(0, 10)}.csv`;
    link.click();
    showToast('Data berhasil diekspor');
  });

  // ---- Data SDK ----
  const dataHandler = {
    onDataChanged(data) {
      const barangItems = data.filter(d => d.jenis_record !== 'transaksi').sort((a, b) => (a.created_at || '').localeCompare(b.created_at || ''));
      const txItems = data.filter(d => d.jenis_record === 'transaksi');
      items = barangItems;
      transactions = txItems;
      renderTable();
    }
  };

  // ---- Element SDK ----
  window.elementSdk.init({
    defaultConfig,
    async onConfigChange(config) {
      const c = (k) => config[k] || defaultConfig[k];
      document.getElementById('app').style.backgroundColor = c('background_color');
      document.getElementById('app').style.color = c('text_color');
      document.getElementById('app-title').textContent = c('app_title');
      document.getElementById('app-title').style.fontFamily = `${c('font_family')}, sans-serif`;

      document.querySelectorAll('.rounded-xl').forEach(el => {
        if (el.id !== 'app' && !el.closest('#take-modal') && !el.closest('#delete-modal')) {
          el.style.backgroundColor = c('surface_color');
        }
      });
    },
    mapToCapabilities(config) {
      const c = (k) => config[k] || defaultConfig[k];
      const mut = (key) => ({
        get: () => c(key),
        set: (v) => { config[key] = v; window.elementSdk.setConfig({ [key]: v }); }
      });
      return {
        recolorables: [mut('background_color'), mut('surface_color'), mut('text_color'), mut('primary_action'), mut('secondary_action')],
        borderables: [],
        fontEditable: mut('font_family'),
        fontSizeable: mut('font_size')
      };
    },
    mapToEditPanelValues(config) {
      return new Map([['app_title', config.app_title || defaultConfig.app_title]]);
    }
  });

  window.dataSdk.init(dataHandler);
  lucide.createIcons();
</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9e2d42a7c1dffdcc',t:'MTc3NDYwMjYxMC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
