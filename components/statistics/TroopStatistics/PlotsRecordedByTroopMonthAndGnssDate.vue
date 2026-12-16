<script setup>
// ──────────────────────────────────────────────────────────────────────────────
// 1️⃣ Component Meta-Information (JSDoc)
// ──────────────────────────────────────────────────────────────────────────────
/**
 * @component PlotsRecordedByTroopMonthAndGnssDate
 * @description VitePress component for visualizing recorded plot corners (Traktecken)
 * per field inventory team (Trupp) and month based on GNSS measurement date using AG Grid.
 *
 * Data source:
 * - Supabase PostgreSQL RPC function: `public.stat_erfasste_traktecken_pro_monat_nach_gnss_datum(user_id text)`
 *   executed via POST request, filtering by the selected organization/troop UUID.
 *
 * Columns returned by RPC:
 * - `landesinventurleitung`                     (text)    : Landesinventurleitung (LIL)
 * - `troop_name`                                (text)    : Truppname
 * - `kontrolltrupp`                             (boolean) : Kontrolltrupp-Kennung (KT)
 * - `monat`                                     (text)    : Monat (YYYY-MM)
 * - `anzahl_erfasster_ecken`                    (integer) : Erfasste Ecken gesamt
 * - `davon_wald_ecken`                          (integer) : Davon Waldecken
 * - `davon_begehbare_wald_ecken`                (integer) : Davon begehbare Waldecken
 * - `davon_holzboden_ecken`                     (integer) : Davon Holzboden-Ecken
 * - `davon_begehbare_holzboden_ecken`           (integer) : Davon begehbare Holzboden-Ecken
 * - `anzahl_tage_mit_gnss_messung`              (integer) : Feldtage mit GNSS-Messung
 * - `anzahl_erfasster_waldecken_pro_feld_tag`   (numeric) : Waldecken pro Feldtag
 *
 * Features:
 * - Organization selection with single-org auto-selection
 * - Dynamic AG Grid Quartz theme (Light / Dark mode integration with VitePress)
 * - Dynamic row-height computation & automatic column width fitting
 * - AG Grid client-side sorting, text/number filtering & pagination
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
 * of the PostgreSQL RPC function `stat_erfasste_traktecken_pro_monat_nach_gnss_datum`.
 */
function buildColDefs() {
  MyColDefs1.value = [
    { field: "landesinventurleitung", headerName: "Landesinventurleitung", filter: "agTextColumnFilter" },
    { field: "troop_name", headerName: "Trupp", filter: "agTextColumnFilter" },
    { field: "kontrolltrupp", headerName: "Kontrolltrupp?", filter: "agBooleanColumnFilter" },
    { field: "monat", headerName: "Monat", filter: "agTextColumnFilter" },
    { field: "anzahl_erfasster_ecken", headerName: "Erfasste Ecken", filter: "agNumberColumnFilter" },
    { field: "davon_wald_ecken", headerName: "Davon Wald-Ecken", filter: "agNumberColumnFilter" },
    { field: "davon_begehbare_wald_ecken", headerName: "Davon begehbare Wald-Ecken", filter: "agNumberColumnFilter" },
    { field: "davon_holzboden_ecken", headerName: "Davon Holzboden-Ecken", filter: "agNumberColumnFilter" },
    { field: "davon_begehbare_holzboden_ecken", headerName: "Davon begehbare Holzboden-Ecken", filter: "agNumberColumnFilter" },
    { field: "anzahl_tage_mit_gnss_messung", headerName: "Feldtage (GNSS)", filter: "agNumberColumnFilter" },
    { 
      field: "anzahl_erfasster_waldecken_pro_feld_tag", 
      headerName: "Waldecken / Feldtag", 
      filter: "agNumberColumnFilter",
      valueFormatter: params => {
        if (params.value == null) return '';
        const num = Number(params.value);
        return isNaN(num) ? params.value : num.toFixed(2);
      }
    }
  ];
}

// ──────────────────────────────────────────────────────────────────────────────
// 6️⃣ Data Loading – Fetch Recorded Plots via RPC
// ──────────────────────────────────────────────────────────────────────────────
/**
 * Fetches recorded plot records per troop and month based on GNSS date by invoking
 * the PostgreSQL RPC function `stat_erfasste_traktecken_pro_monat_nach_gnss_datum`.
 *
 * The call sends an HTTP POST request to `/rest/v1/rpc/stat_erfasste_traktecken_pro_monat_nach_gnss_datum`
 * with parameter `{ user_id: selectedOrganisation.value }`.
 */
async function fetchData() {
  // If no organization or troop is selected, clear table data and return early
  if (!selectedOrganisation.value) {
    tabledata.value = [];
    dataloaded.value = 0;
    return [];
  }

  dataload.value = true;
  dataloaded.value = 0;

  try {
    // Invoke Supabase RPC function (HTTP POST to /rest/v1/rpc/<fn>)
    const { data, error } = await supabase
      .rpc('stat_erfasste_traktecken_pro_monat_nach_gnss_datum', {
        user_id: selectedOrganisation.value
      });

    if (error) {
      console.warn('RPC stat_erfasste_traktecken_pro_monat_nach_gnss_datum returned an error:', error);
      tabledata.value = [];
      dataloaded.value = 0;
      return [];
    }

    // Prevent errors if RPC response is null, undefined, not an array, or empty
    if (!data || !Array.isArray(data) || data.length === 0) {
      tabledata.value = [];
      dataloaded.value = 0;
      return [];
    }

    const formatted = data.map(r => ({
      ...r,
      landesinventurleitung: r.landesinventurleitung || r.lil,
      troop_name: r.troop_name,
      kontrolltrupp: r.kontrolltrupp ?? r.kt,
      monat: r.monat || r.Monat,
      anzahl_erfasster_ecken: r.anzahl_erfasster_ecken ?? r.Anzahl_erfasster_Ecken ?? r.erfasste_ecken,
      davon_wald_ecken: r.davon_wald_ecken,
      davon_begehbare_wald_ecken: r.davon_begehbare_wald_ecken,
      davon_holzboden_ecken: r.davon_holzboden_ecken,
      davon_begehbare_holzboden_ecken: r.davon_begehbare_holzboden_ecken,
      anzahl_tage_mit_gnss_messung: r.anzahl_tage_mit_gnss_messung ?? r.Anzahl_Tage_mit_GNSS_Messung ?? r.feld_tage,
      anzahl_erfasster_waldecken_pro_feld_tag: r.anzahl_erfasster_waldecken_pro_feld_tag ?? r.Anzahl_erfasster_Waldecken_pro_Feld_Tag ?? r.waldecken_pro_feld_tag
    }));

    dataloaded.value = formatted.length;

    // Client-side multi-column sort: Landesinventurleitung -> Trupp -> Monat
    formatted.sort((a, b) => {
      if (!a || !b) return 0;
      const compareLil = String(a.landesinventurleitung || '').localeCompare(String(b.landesinventurleitung || ''));
      if (compareLil !== 0) return compareLil;
      const compareTroop = String(a.troop_name || '').localeCompare(String(b.troop_name || ''));
      if (compareTroop !== 0) return compareTroop;
      return String(a.monat || '').localeCompare(String(b.monat || ''));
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

/**
 * Watcher: Re-fetches data whenever the selected organization changes.
 * Clears the table if selection is cleared.
 */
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
/**
 * Stores the AG Grid API reference when the grid is initialized.
 * @param {import('ag-grid-community').GridReadyEvent} params
 */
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
      <p><span>Lade Daten...</span></p>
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
      filename-prefix="CI-Statistik_erfasste_traktecken_pro_monat_nach_gnss_datum"
      :selected-organisation="selectedOrganisation"
      :organisations-list="organisationsList"
      :disabled="!tabledata || tabledata.length === 0"
      label="CSV Export"
    />
  </v-card>
</template>
