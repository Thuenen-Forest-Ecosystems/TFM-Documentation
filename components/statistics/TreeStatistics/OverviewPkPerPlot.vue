<script setup>
// 1️⃣ Component meta-information (JSDoc)
/**
 * @component OverviewPkPerPlot
 * @description VitePress-Komponente zur Darstellung der Statistik "4.3 Auftretende PKs pro Plot"
 * basierend auf der Supabase-RPC-Funktion `stat_overview_pk_per_plot`.
 */

// 2️⃣ Imports – Vue core, AG-Grid, VitePress utilities, etc.
// ──────────────────────────────────────────────────────────────────────────────
import { ref, onMounted, getCurrentInstance, computed, watch, inject, onUnmounted } from 'vue';
import { AllCommunityModule, ModuleRegistry, colorSchemeDark, colorSchemeLight, themeQuartz } from 'ag-grid-community';
import { AgGridVue } from "ag-grid-vue3";
import { useData } from 'vitepress';
import OrganizationSelect from '../OrganizationSelect.vue';
import ExportCsvButton from '../ExportCsvButton.vue';

const { isDark } = useData(); // VitePress dark-mode flag

// Register all AG-Grid community modules (filtering, sorting, etc.)
ModuleRegistry.registerModules([AllCommunityModule]);

// 3️⃣ Theme handling – switch between dark / light AG-Grid themes
// ──────────────────────────────────────────────────────────────────────────────
const darkTheme = themeQuartz.withPart(colorSchemeDark);
const lightTheme = themeQuartz.withPart(colorSchemeLight);
const globalIsDark = inject('globalIsDark'); // Provided by the VitePress layout

// Computed theme that reacts to VitePress `isDark` (or injected flag)
const currentTheme = computed(() => {
  return isDark?.value
    ? themeQuartz.withPart(colorSchemeDark)
    : themeQuartz.withPart(colorSchemeLight);
});

// ──────────────────────────────────────────────────────────────────────────────
// 4️⃣ Reactive state variables
// ──────────────────────────────────────────────────────────────────────────────
const dataload = ref(false);            // true while Supabase request is running
const dataloaded = ref(0);              // record count fetched
const instance = getCurrentInstance();  // Vue component instance
const supabase = instance.appContext.config.globalProperties.$supabase; // Supabase client
const tabledata = ref([]);              // processed data for Grid
const organisationsList = ref([]);      // list of organizations / troops
const selectedOrganisation = ref(null);  // UUID of selected organization or troop
const MyColDefs1 = ref([]);             // column definitions for Grid
const gridApi1 = ref(null);             // Grid API reference

// Strategy for automatically sizing the grid
const autoSizeStrategy = { type: 'fitGridWidth', defaultMinWidth: 5 };
const MIN_GRID_HEIGHT = 200; // px
const gridHeight = computed(() => {
  const rowHeight = 42;               // default ag‑grid row height (themeQuartz)
  const headerFooterHeight = 96;       // header (~48px) + pagination bar (~48px)
  const maxRows = 49;                 // max rows before pagination kicks in (displays 1 to 49)
  const rows = Math.min(tabledata.value?.length ?? 0, maxRows) || 1;
  const height = rowHeight * rows + headerFooterHeight;
  return `${Math.max(height, MIN_GRID_HEIGHT)}px`;   // enforce min height
});

// ──────────────────────────────────────────────────────────────────────────────
// 5️⃣ Helper: build column definitions
// ──────────────────────────────────────────────────────────────────────────────
function buildColDefs() {
  MyColDefs1.value = [
    { field: "landesinventurleitung", headerName: "Landesinventurleitung", filter: "agTextColumnFilter", minWidth: 160 },
    { field: "cluster_name", headerName: "Trakt", filter: "agNumberColumnFilter", minWidth: 80 },
    { field: "plot_name", headerName: "Traktecke", filter: "agNumberColumnFilter", minWidth: 80 },
    { field: "waldstatus2027", headerName: "Waldstatus 2027", filter: "agNumberColumnFilter", minWidth: 110 },
    { field: "begehbarkeit2027", headerName: "Begehbarkeit 2027", filter: "agNumberColumnFilter", minWidth: 120 },
    { field: "troop_name", headerName: "Aufnahmetrupp", filter: "agTextColumnFilter", minWidth: 120 },
    { field: "kt", headerName: "Kontrolltrupp?", filter: "agBooleanColumnFilter", minWidth: 100 },
    { field: "abgabedatum_at", headerName: "Abgabedatum AT", filter: "agDateColumnFilter", minWidth: 130 },
    { field: "pk_0", headerName: "PK 0", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_1", headerName: "PK 1", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_4", headerName: "PK 4", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_5", headerName: "PK 5", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_5_genutzt", headerName: "PK 5 genutzt", filter: "agNumberColumnFilter", minWidth: 100 },
    { field: "pk_6", headerName: "PK 6", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_8", headerName: "PK 8", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_9", headerName: "PK 9", filter: "agNumberColumnFilter", minWidth: 70 },
    { field: "pk_10", headerName: "PK 10", filter: "agNumberColumnFilter", minWidth: 75 },
    { field: "pk_11", headerName: "PK 11", filter: "agNumberColumnFilter", minWidth: 75 },
    { field: "pk_12", headerName: "PK 12", filter: "agNumberColumnFilter", minWidth: 75 },
    { field: "pk_1111", headerName: "PK 1111", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_1987", headerName: "PK 1987", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_2002", headerName: "PK 2002", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_2008", headerName: "PK 2008", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_2012", headerName: "PK 2012", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_2017", headerName: "PK 2017", filter: "agNumberColumnFilter", minWidth: 85 },
    { field: "pk_2022", headerName: "PK 2022", filter: "agNumberColumnFilter", minWidth: 85 }
  ];
}

async function fetchRecordChangesInBatches() {
  if (!selectedOrganisation.value) {
    tabledata.value = [];
    dataloaded.value = 0;
    return [];
  }

  dataload.value = true;
  try {
    const { data, error } = await supabase.rpc('stat_overview_pk_per_plot', {
      user_id: selectedOrganisation.value
    });

    if (error) throw error;

    const records = data || [];

    const formatted = records.map(r => ({
      ...r,
      lil: r.landesinventurleitung || r.lil,
      landesinventurleitung: r.landesinventurleitung || r.lil,
      cluster_name: r.cluster_name,
      plot_name: r.plot_name,
      waldstatus2027: r.waldstatus2027 ?? r.Waldstatus2027 ?? r.waldentscheid2027,
      begehbarkeit2027: r.begehbarkeit2027 ?? r.Begehbarkeit2027,
      troop_name: r.troop_name,
      kt: r.kt ?? r.kontrolltrupp,
      kontrolltrupp: r.kt ?? r.kontrolltrupp,
      abgabedatum_at: r.abgabedatum_at || r.abgabedatum || r.completed_at_survey_troop,
      pk_0: r.pk_0 ?? r.PK_0 ?? 0,
      pk_1: r.pk_1 ?? r.PK_1 ?? 0,
      pk_4: r.pk_4 ?? r.PK_4 ?? 0,
      pk_5: r.pk_5 ?? r.PK_5 ?? 0,
      pk_5_genutzt: r.pk_5_genutzt ?? r.PK_5_genutzt ?? 0,
      pk_6: r.pk_6 ?? r.PK_6 ?? 0,
      pk_8: r.pk_8 ?? r.PK_8 ?? 0,
      pk_9: r.pk_9 ?? r.PK_9 ?? 0,
      pk_10: r.pk_10 ?? r.PK_10 ?? 0,
      pk_11: r.pk_11 ?? r.PK_11 ?? 0,
      pk_12: r.pk_12 ?? r.PK_12 ?? 0,
      pk_1111: r.pk_1111 ?? r.PK_1111 ?? 0,
      pk_1987: r.pk_1987 ?? r.PK_1987 ?? 0,
      pk_2002: r.pk_2002 ?? r.PK_2002 ?? 0,
      pk_2008: r.pk_2008 ?? r.PK_2008 ?? 0,
      pk_2012: r.pk_2012 ?? r.PK_2012 ?? 0,
      pk_2017: r.pk_2017 ?? r.PK_2017 ?? 0,
      pk_2022: r.pk_2022 ?? r.PK_2022 ?? 0
    }));

    dataloaded.value = formatted.length;
    tabledata.value = formatted;
    return formatted;
  } catch (err) {
    console.error('Error fetching RPC stat_overview_pk_per_plot:', err);
    tabledata.value = [];
    return [];
  } finally {
    dataload.value = false;
  }
}

// ──────────────────────────────────────────────────────────────────────────────
// 6️⃣ Lifecycle hooks & Watchers
// ──────────────────────────────────────────────────────────────────────────────
onMounted(async () => {
  buildColDefs();
});

onUnmounted(() => {});

watch(selectedOrganisation, async () => {
  if (selectedOrganisation.value) {
    await fetchRecordChangesInBatches();
  } else {
    tabledata.value = [];
    dataloaded.value = 0;
  }
});

function onGridReady1(params) {
  gridApi1.value = params.api;
}

function onOrgsLoaded(res) {
  organisationsList.value = res?.organisationsList || [];
}
</script>

<template>
  <OrganizationSelect
    v-model="selectedOrganisation"
    @loaded="onOrgsLoaded"
  />

  <v-card v-if="dataload === true" class="mb-4">
    <v-card-title class="d-flex flex-column align-center">
      <p><span>Lade Daten ({{ dataloaded }} Datensätze)</span></p>
      <p><v-progress-circular indeterminate color="primary" class="mt-2" /></p>
    </v-card-title>
  </v-card>

  <v-card>
    <v-card-title>Ergebnis</v-card-title>

    <ag-grid-vue
      v-if="selectedOrganisation && tabledata && tabledata.length > 0"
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
    <v-card-text v-else class="text-center text-grey italic">
      Keine Daten für die aktuelle Auswahl verfügbar. Bitte Auswahl ändern.
    </v-card-text>

    <v-card-actions>
      <ExportCsvButton
        :grid-api="gridApi1"
        filename-prefix="CI-Statistik_overview_pk_per_plot"
        :selected-organisation="selectedOrganisation"
        :organisations-list="organisationsList"
        :disabled="!tabledata || tabledata.length === 0"
        label="CSV Export"
      />
    </v-card-actions>
  </v-card>
</template>
