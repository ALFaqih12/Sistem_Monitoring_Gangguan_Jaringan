<template>
  <Head title="Report Gangguan" />
  <div class="page-container">
    <div class="page-header">
      <h2>Report Gangguan</h2>
    </div>

    <div v-if="$page.props.flash?.success" class="alert alert-success">{{ $page.props.flash.success }}</div>
    <div v-if="$page.props.flash?.error" class="alert alert-error">{{ $page.props.flash.error }}</div>

    <!-- Statistics Card -->
    <div class="stats-wrapper">
      <div class="stat-card">
        <div class="stat-value">{{ todayStats.total }}</div>
        <div class="stat-label">Total Hari Ini</div>
      </div>
      <div class="stat-card stat-success">
        <div class="stat-value">{{ todayStats.sent }}</div>
        <div class="stat-label">Terkirim</div>
      </div>
      <div class="stat-card stat-danger">
        <div class="stat-value">{{ todayStats.failed }}</div>
        <div class="stat-label">Gagal</div>
      </div>
    </div>

    <div class="filter-bar">
      <div class="filter-left">
        <input v-model="searchText" type="text" class="form-input search-input" placeholder="Cari Pelanggan" />
        <input v-model="dateFrom" type="date" class="form-input" />
        <input v-model="dateTo" type="date" class="form-input" />
        <select v-model="statusFilter" class="form-input">
          <option value="">Semua Status</option>
          <option value="sent">Terkirim</option>
          <option value="failed">Gagal Terkirim</option>
          <option value="-">Tidak Dikirim</option>
        </select>
        <button type="button" class="btn btn-secondary btn-sm" @click="applyFilters">Filter</button>
        <button type="button" class="btn btn-ghost btn-sm" @click="clearFilters">Clear</button>
      </div>
      <div class="filter-right">
        <button type="button" class="btn btn-secondary" @click="exportPdf">Export PDF</button>
        <button type="button" class="btn btn-success" @click="exportExcel">Export Excel</button>
        <button type="button" class="btn btn-danger" @click="clearReports">Bersihkan Report</button>
      </div>
    </div>

    <!-- Modal Konfirmasi Export PDF -->
    <div v-if="showExportModal" class="modal-overlay" @click.self="showExportModal = false">
      <div class="modal-box">
        <div class="modal-header">
          <h3>⚠️ Peringatan Export PDF</h3>
        </div>
        <div class="modal-body">
          <p>Data terlalu banyak untuk PDF (<strong>{{ totalRecords }} records</strong>).</p>
          <p>PDF akan dibatasi <strong>100 data pertama</strong> saja.</p>
          <p>Untuk mendapatkan semua data, gunakan <strong>Export Excel</strong>.</p>
        </div>
        <div class="modal-footer">
          <button type="button" class="btn btn-secondary" @click="confirmExportPdf">Lanjut Export PDF (100 pertama)</button>
          <button type="button" class="btn btn-success" @click="confirmExportExcel">Export Excel (Semua Data)</button>
          <button type="button" class="btn btn-ghost" @click="showExportModal = false">Batal</button>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="table-responsive">
        <table>
          <thead>
            <tr>
              <th>Waktu</th>
              <th>Pelanggan / IP</th>
              <th>Device</th>
              <th>Rule</th>
              <th>Metrics</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="report in (reports?.data ?? [])" :key="report.id">
              <td>{{ report.detected_at_formatted ?? '-' }}</td>
              <td>
                <div class="cell-strong">{{ report.device_name ?? report.device?.customer_name ?? '-' }}</div>
                <div class="cell-ip">{{ report.device_ip ?? report.device?.ip_address ?? '-' }}</div>
              </td>
              <td>{{ report.device_model ?? report.device?.device_model ?? '-' }}</td>
              <td>
                <div><span class="badge badge-code">{{ report.rule_code ?? report.rule?.code ?? '-' }}</span></div>
                <div><small class="text-muted">{{ report.rule_name ?? report.rule?.name ?? '-' }}</small></div>
              </td>
              <td>
                <div v-if="report.bandwidth_actual != null">BW: {{ report.bandwidth_actual }} Mbps</div>
                <div v-if="report.latency_actual != null">Lat: {{ report.latency_actual }} ms</div>
                <div v-if="report.packet_loss_actual != null">PL: {{ report.packet_loss_actual }}%</div>
              </td>
              <td>
                <span class="badge" :class="statusClass(report.status)">{{ statusLabel(report.status) }}</span>
              </td>
            </tr>
            <tr v-if="(reports?.data?.length ?? 0) === 0">
              <td colspan="6" class="empty-row">Belum ada report gangguan.</td>
            </tr>
          </tbody>
        </table>
      </div>

      <div v-if="reports?.last_page > 1" class="pagination-wrapper">
        <div class="pagination-info">Halaman {{ reports.current_page }} dari {{ reports.last_page }} — Total {{ reports.total }} report</div>
        <ul class="pagination">
          <!-- Previous button -->
          <li>
            <Link v-if="reports.current_page > 1" :href="buildPageUrl(reports.current_page - 1)" class="pagination-link">
              &laquo; Previous
            </Link>
            <span v-else class="pagination-disabled">&laquo; Previous</span>
          </li>
          
          <!-- Sliding page numbers (max 9 visible) -->
          <li v-for="page in visiblePages" :key="page">
            <Link 
              :href="buildPageUrl(page)"
              :class="{ active: page === reports.current_page }"
              class="pagination-link"
            >
              {{ page }}
            </Link>
          </li>
          
          <!-- Next button -->
          <li>
            <Link v-if="reports.current_page < reports.last_page" :href="buildPageUrl(reports.current_page + 1)" class="pagination-link">
              Next &raquo;
            </Link>
            <span v-else class="pagination-disabled">Next &raquo;</span>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';

const props = defineProps({
  reports: { type: Object, default: () => ({}) },
  search: { type: String, default: '' },
  dateFrom: { type: String, default: '' },
  dateTo: { type: String, default: '' },
  totalRecords: { type: Number, default: 0 },
});

const searchText = ref(props.search);
const dateFrom = ref(props.dateFrom);
const dateTo = ref(props.dateTo);
const statusFilter = ref('');
const todayStats = ref({ total: 0, sent: 0, failed: 0 });
const showExportModal = ref(false);

// Sliding window pagination - show max 9 page numbers
const WINDOW_SIZE = 9;

const visiblePages = computed(() => {
  if (!props.reports?.last_page) return [];
  
  const currentPage = props.reports.current_page;
  const totalPages = props.reports.last_page;
  
  // Calculate which window the current page belongs to
  const currentWindow = Math.floor((currentPage - 1) / WINDOW_SIZE);
  const startPage = currentWindow * WINDOW_SIZE + 1;
  const endPage = Math.min(startPage + WINDOW_SIZE - 1, totalPages);
  
  // Generate array of page numbers for this window
  const pages = [];
  for (let i = startPage; i <= endPage; i++) {
    pages.push(i);
  }
  
  return pages;
});

// Helper function to build pagination URL with filters
function buildPageUrl(page) {
  const params = new URLSearchParams({ page });
  if (searchText.value) params.set('search', searchText.value);
  if (dateFrom.value) params.set('date_from', dateFrom.value);
  if (dateTo.value) params.set('date_to', dateTo.value);
  if (statusFilter.value) params.set('status', statusFilter.value);
  return `/reports?${params.toString()}`;
}

function applyFilters() {
  router.get('/reports', { 
    search: searchText.value, 
    date_from: dateFrom.value, 
    date_to: dateTo.value,
    status: statusFilter.value
  });
}

function clearFilters() {
  searchText.value = '';
  dateFrom.value = '';
  dateTo.value = '';
  statusFilter.value = '';
  router.get('/reports');
}

function exportPdf() {
  // Check if data > 100, show modal
  if (props.totalRecords > 100) {
    showExportModal.value = true;
    return;
  }
  
  // Direct export if <= 100
  const params = {};
  if (searchText.value) params.search = searchText.value;
  if (dateFrom.value) params.date_from = dateFrom.value;
  if (dateTo.value) params.date_to = dateTo.value;
  if (statusFilter.value) params.status = statusFilter.value;
  
  const qs = new URLSearchParams(params);
  window.location.href = `/reports/export-pdf?${qs.toString()}`;
}

function confirmExportPdf() {
  // User confirmed, proceed with PDF (100 first)
  showExportModal.value = false;
  
  const params = {};
  if (searchText.value) params.search = searchText.value;
  if (dateFrom.value) params.date_from = dateFrom.value;
  if (dateTo.value) params.date_to = dateTo.value;
  if (statusFilter.value) params.status = statusFilter.value;
  
  const qs = new URLSearchParams(params);
  window.location.href = `/reports/export-pdf?${qs.toString()}`;
}

function confirmExportExcel() {
  // User chose Excel instead
  showExportModal.value = false;
  exportExcel();
}

function exportExcel() {
  const params = {};
  if (searchText.value) params.search = searchText.value;
  if (dateFrom.value) params.date_from = dateFrom.value;
  if (dateTo.value) params.date_to = dateTo.value;
  if (statusFilter.value) params.status = statusFilter.value;
  
  const qs = new URLSearchParams(params);
  window.location.href = `/reports/export-excel?${qs.toString()}`;
}

function clearReports() {
  if (!confirm('Semua data Report akan terhapus, Apakah anda yakin mau menghapusnya ?')) return;
  router.delete('/reports/clear-all');
}

function statusLabel(status) {
  if (status === 'sent' || status === 'Terkirim') return 'Terkirim';
  if (status === 'failed' || status === 'Gagal Terkirim') return 'Gagal Terkirim';
  return '-';
}

function statusClass(status) {
  if (status === 'sent' || status === 'Terkirim') return 'badge-success';
  if (status === 'failed' || status === 'Gagal Terkirim') return 'badge-danger';
  return 'badge-secondary';
}

// Fetch today stats on mount
onMounted(async () => {
  try {
    const res = await fetch('/api/reports/stats-today');
    if (res.ok) {
      const data = await res.json();
      todayStats.value = data;
    }
  } catch (e) {
    console.error('Failed to fetch stats:', e);
  }
});
</script>

<style scoped>
.page-header { margin-bottom: 24px; }
.page-header h2 { font-size: 24px; font-weight: 600; }
.stats-wrapper { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 16px; margin-bottom: 24px; }
.stat-card { background: var(--color-card); border: 1px solid var(--color-border); border-radius: var(--radius-sm); padding: 20px; text-align: center; box-shadow: var(--shadow); }
.stat-value { font-size: 32px; font-weight: 700; color: var(--color-primary); margin-bottom: 8px; }
.stat-label { font-size: 14px; color: var(--color-text-secondary); }
.stat-success .stat-value { color: var(--color-success); }
.stat-danger .stat-value { color: var(--color-danger); }
.filter-bar { display: flex; justify-content: space-between; align-items: center; gap: 16px; margin-bottom: 20px; flex-wrap: wrap; }
.filter-left { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.filter-right { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
.search-input { width: 280px; }
.filter-bar .form-input { width: 160px; }
.badge-code { background: var(--color-primary); color: #fff; border-color: var(--color-primary); font-size: 10px; padding: 2px 6px; }
.badge-success { background: var(--color-success-bg); color: var(--color-success); }
.badge-danger { background: var(--color-danger-bg); color: var(--color-danger); }
.badge-secondary { background: #f4f6f9; color: var(--color-text-muted); }

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}
.modal-box {
  background: var(--color-card);
  border-radius: var(--radius-sm);
  padding: 24px;
  max-width: 500px;
  width: 90%;
  box-shadow: 0 10px 40px rgba(0,0,0,0.3);
}
.modal-header h3 {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 16px;
  color: var(--color-danger);
}
.modal-body {
  margin-bottom: 24px;
  line-height: 1.6;
}
.modal-body p {
  margin-bottom: 12px;
}
.modal-footer {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.modal-footer .btn {
  flex: 1;
  min-width: 120px;
}
</style>
