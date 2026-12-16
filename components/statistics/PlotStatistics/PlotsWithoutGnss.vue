<script setup>
// ──────────────────────────────────────────────────────────────────────────────
// 1️⃣ Component Meta-Information (JSDoc)
// ──────────────────────────────────────────────────────────────────────────────
/**
 * @component PlotsWithoutGnss
 * @description VitePress component for visualizing plot corners (Traktecken)
 * where GNSS measurement is missing using AG Grid.
 *
 * Data source:
 * - Supabase PostgreSQL RPC function: `public.stat_plots_without_gnss(user_id text)`
 *   executed via POST request, filtering by the selected organization/troop UUID.
 *
 * Columns returned by RPC:
 * - `landesinventurleitung` (text)    : Landesinventurleitung (LIL)
 * - `cluster_name`          (integer) : Traktnummer
 * - `plot_name`             (smallint): Eckennummer (1-4)
 * - `troop_name`            (text)    : Truppname
 * - `kt`                    (boolean) : Kontrolltrupp-Kennung (KT)
 * - `abgabedatum`           (timestamp): Abgabedatum des Trupps
 * - `waldstatus2027`        (integer) : Waldstatus für 2027
 * - `begehbarkeit2027`      (integer) : Begehbarkeit für 2027
 * - `gnss_einmessung_am`    (text)    : Datum der GNSS-Einmessung
 *
 * Features:
 * - Organization selection with single-org auto-selection
 * - Dynamic AG Grid Quartz theme (Light / Dark mode integration with VitePress)
 * - Dynamic row-height computation & automatic column width fitting
 * - AG Grid client-side sorting, text/number/date/boolean filtering & pagination
 * - CSV export of the loaded records
 */

// ──────────────────────────────────────────────────────────────────────────────
// 2️⃣ Imports – Vue Core, AG Grid, VitePress
// ──────────────────────────────────────────────────────────────────────────────
import { ref, onMounted, getCurrentInstance, computed, watch, inject, onUnmounted } from 'vue';
import { AllCommunityModule, ModuleRegistry, colorSchemeDark, colorSchemeLight, themeQuartz } from 'ag-grid-community';
import { AgGridVue } from "ag-grid-vue3";
import { useData } from 'vitepress';
import OrganizationSelect from '../OrganizationSelect.vue';
import ExportCsvButton from '../ExportCsvButton.vue';

// VitePress dark-mode indicator
const { isDark } = useData();

// Register all AG Grid Community features (sorting, filtering, pagination, etc.)
ModuleRegistry.registerModules([AllCommunityModule]);

// ──────────────────────────────────────────────────────────────────────────────
// 3️⃣ Theme Handling – AG Grid Quartz Theme (Dark / Light Mode)
// ──────────────────────────────────────────────────────────────────────────────
const globalIsDark = inject('globalIsDark', null);

/**
 * Dynamically computes the AG Grid theme matching VitePress's current color mode.
 */
const currentTheme = computed(() => {
  return isDark?.value
    ? themeQuartz.withPart(colorSchemeDark)
    : themeQuartz.withPart(colorSchemeLight);
});

// ──────────────────────────────────────────────────────────────────────────────
// 4️⃣ Reactive State Variables
// ──────────────────────────────────────────────────────────────────────────────
// Loading state indicators
const dataload = ref(false);             // True while an RPC request is pending
const dataloaded = ref(0);               // Count of fetched records for progress display

// Supabase client instance injected globally into the Vue application
const instance = getCurrentInstance();
const supabase = instance.appContext.config.globalProperties.$supabase;

// Grid data and organization filter state
const tabledata = ref([]);               // Grid row data (array of records from RPC)
const organisationsList = ref([]);       // List of available organizations for the dropdown
const selectedOrganisation = ref(null);   // UUID of the currently selected organization
const MyColDefs1 = ref([]);              // AG Grid column definitions

// AG Grid API instance reference
const gridApi1 = ref(null);

// AG Grid layout options: auto-fit columns to container width with 5px minimum
const autoSizeStrategy = { type: 'fitGridWidth', defaultMinWidth: 5 };
const MIN_GRID_HEIGHT = 200; // Minimum grid height in pixels

/**
 * Computes grid height dynamically based on the number of rows (up to 50 rows),
 * enforcing a minimum height of 200px.
 */
const gridHeight = computed(() => {
  const rowHeight = 42;               // default ag‑grid row height (themeQuartz)
  const headerFooterHeight = 96;       // header (~48px) + pagination bar (~48px)
  const maxRows = 49;                 // max rows before pagination kicks in (displays 1 to 49)
  const rows = Math.min(tabledata.value?.length ?? 0, maxRows) || 1;
  const height = rowHeight * rows + headerFooterHeight;
  return `${Math.max(height, MIN_GRID_HEIGHT)}px`;   // enforce min height
});

/**
 * Checks whether an organization is currently selected.
 */
const isOrgSelected = computed(() => {
  return !!selectedOrganisation.value;
});

// ──────────────────────────────────────────────────────────────────────────────
// 5️⃣ Helper: Build AG Grid Column Definitions
// ──────────────────────────────────────────────────────────────────────────────
/**
 * Configures the column definitions for the AG Grid table.
 * Field names correspond directly to the `RETURNS TABLE(...)` definition
 * of the PostgreSQL RPC function `stat_plots_without_gnss`.
 */
function buildColDefs() {
  MyColDefs1.value = [
    { field: "landesinventurleitung", headerName: "Landesinventurleitung", filter: "agTextColumnFilter" },
    { field: "cluster_name", headerName: "Trakt", filter: "agNumberColumnFilter" },
    { field: "plot_name", headerName: "Ecke", filter: "agNumberColumnFilter" },
    { field: "troop_name", headerName: "Trupp", filter: "agTextColumnFilter" },
    { field: "kt", headerName: "Kontrolltrupp?", filter: "agBooleanColumnFilter" },
    { field: "abgabedatum", headerName: "Abgabedatum", filter: "agDateColumnFilter" },
    { field: "waldstatus2027", headerName: "Waldstatus 2027", filter: "agNumberColumnFilter" },
    { field: "begehbarkeit2027", headerName: "Begehbarkeit 2027", filter: "agNumberColumnFilter" },
    { field: "gnss_einmessung_am", headerName: "GNSS-Einmessung am", filter: "agTextColumnFilter" }
  ];
}

// ──────────────────────────────────────────────────────────────────────────────
// 6️⃣ Data Loading – Fetch Plots Without GNSS via RPC
// ──────────────────────────────────────────────────────────────────────────────
/**
 * Fetches plot records without GNSS measurement by invoking
 * the PostgreSQL RPC function `stat_plots_without_gnss`.
 *
 * Parameter: `{ user_id: selectedOrganisation.value }`.
 */
async function fetchData() {
  if (!selectedOrganisation.value) {
    tabledata.value = [];
    dataloaded.value = 0;
    return [];
  }

  dataload.value = true;
  dataloaded.value = 0;

  try {
    const { data, error } = await supabase
      .rpc('stat_plots_without_gnss', {
        user_id: selectedOrganisation.value
      });

    if (error) {
      console.warn('RPC stat_plots_without_gnss returned an error:', error);
      tabledata.value = [];
      dataloaded.value = 0;
      return [];
    }

    if (!data || !Array.isArray(data) || data.length === 0) {
      tabledata.value = [];
      dataloaded.value = 0;
      return [];
    }

    const formatted = data.map(r => ({
      ...r,
      landesinventurleitung: r.landesinventurleitung || r.lil,
      cluster_name: r.cluster_name,
      plot_name: r.plot_name,
      troop_name: r.troop_name,
      kt: r.kt ?? r.kontrolltrupp,
      abgabedatum: r.abgabedatum || r.abgabedatum_at || r.completed_at_survey_troop,
      waldstatus2027: r.waldstatus2027,
      begehbarkeit2027: r.begehbarkeit2027,
      gnss_einmessung_am: r.gnss_einmessung_am
    }));

    dataloaded.value = formatted.length;

    // Client-side multi-column sort: Landesinventurleitung -> Trakt -> Ecke
    formatted.sort((a, b) => {
      if (!a || !b) return 0;
      const compareLil = String(a.landesinventurleitung || '').localeCompare(String(b.landesinventurleitung || ''));
      if (compareLil !== 0) return compareLil;
      const diffCluster = (a.cluster_name || 0) - (b.cluster_name || 0);
      if (diffCluster !== 0) return diffCluster;
      return (a.plot_name || 0) - (b.plot_name || 0);
    });

    tabledata.value = formatted;
    return formatted;
  } catch (err) {
    console.error('Error fetching or processing RPC data:', err);
    tabledata.value = [];
    dataloaded.value = 0;
    return [];
  } finally {
    dataload.value = false;
  }
}

// ──────────────────────────────────────────────────────────────────────────────
// 7️⃣ Lifecycle Hooks & Watchers
// ──────────────────────────────────────────────────────────────────────────────
onMounted(async () => {
  buildColDefs();
});

onUnmounted(() => {});

watch(selectedOrganisation, async () => {
  if (isOrgSelected.value) {
    await fetchData();
  } else {
    tabledata.value = [];
  }
});

// ──────────────────────────────────────────────────────────────────────────────
// 8️⃣ AG Grid Event Handlers & Export Actions
// ──────────────────────────────────────────────────────────────────────────────
function onGridReady1(params) {
  gridApi1.value = params.api;
}

function onOrgsLoaded(res) {
  organisationsList.value = res?.organisationsList || [];
}
</script>

<template>
  <!-- Reusable Organization and Troop Selector Component -->
  <OrganizationSelect
    v-model="selectedOrganisation"
    @loaded="onOrgsLoaded"
  />

  <!-- Data Loading Progress Indicator -->
  <v-card v-if="dataload" class="mb-4">
    <v-card-title class="d-flex flex-column align-center">
      <p><span>Lade Daten ({{ dataloaded }} Datensätze geladen...)</span></p>
      <p><v-progress-circular indeterminate color="primary" class="mt-2" /></p>
    </v-card-title>
  </v-card>

  <!-- Results Card with AG Grid Table and CSV Export -->
  <v-card>
    <v-card-title>Ergebnis</v-card-title>

    <!-- AG Grid Table (rendered when organization is selected and records exist) -->
    <ag-grid-vue
      v-if="isOrgSelected && tabledata && tabledata.length > 0"
      :rowData="tabledata"
      :columnDefs="MyColDefs1"
      :style="{ height: gridHeight }"
      style="width: 100%"
      :paginationAutoPageSize="true"
      :pagination="true"
      :autoSizeStrategy="autoSizeStrategy"
      :key="isDark"
      :theme="currentTheme"
      @grid-ready="onGridReady1"
    />

    <!-- Empty State Message -->
    <v-card-text v-else class="text-center text-grey italic">
      Keine Daten für die aktuelle Auswahl verfügbar. Bitte Auswahl ändern.
    </v-card-text>

    <ExportCsvButton
      :grid-api="gridApi1"
      filename-prefix="CI-Statistik_plots_ohne_gnss"
      :selected-organisation="selectedOrganisation"
      :organisations-list="organisationsList"
      :disabled="!tabledata || tabledata.length === 0"
      label="CSV Export (Plots ohne GNSS)"
    />
  </v-card>
</template>
