<script setup>
// 1️⃣ Component meta-information (JSDoc)
/**
 * @component ListInvalidForestStatus
 * @description A VitePress component for visualizing invalid forest status records using AG Grid.
 * Nutzt die Supabase RPC-Funktion public.stat_list_invalid_foreststatus(user_id text).
 */

// 2️⃣ Imports
import { ref, onMounted, getCurrentInstance, computed, watch } from 'vue';
import { AllCommunityModule, ModuleRegistry, colorSchemeDark, colorSchemeLight, themeQuartz } from 'ag-grid-community';
import { AgGridVue } from 'ag-grid-vue3';
import { useData } from 'vitepress';
import OrganizationSelect from '../OrganizationSelect.vue';
import ExportCsvButton from '../ExportCsvButton.vue';

const { isDark } = useData();

// Register AG-Grid community modules
ModuleRegistry.registerModules([AllCommunityModule]);

// 3️⃣ Theme handling
const darkTheme = themeQuartz.withPart(colorSchemeDark);
const lightTheme = themeQuartz.withPart(colorSchemeLight);

const currentTheme = computed(() => {
  return isDark?.value ? darkTheme : lightTheme;
});

// 4️⃣ Reactive state variables
const dataload = ref(false);
const dataloaded = ref(0);
const instance = getCurrentInstance();
const supabase = instance.appContext.config.globalProperties.$supabase;
const tabledata = ref([]);
const organisationsList = ref([]);
const selectedOrganisation = ref(null);
const MyColDefs = ref([]);
const gridApi = ref(null);

const autoSizeStrategy = { type: 'fitGridWidth', defaultMinWidth: 5 };
const MIN_GRID_HEIGHT = 200;
const gridHeight = computed(() => {
  const rowHeight = 42;               // default ag‑grid row height (themeQuartz)
  const headerFooterHeight = 96;       // header (~48px) + pagination bar (~48px)
  const maxRows = 49;                 // max rows before pagination kicks in (displays 1 to 49)
  const rows = Math.min(tabledata.value?.length ?? 0, maxRows) || 1;
  const height = rowHeight * rows + headerFooterHeight;
  return `${Math.max(height, MIN_GRID_HEIGHT)}px`;   // enforce min height
});

// Formatierungs-Maps
const waldstatusMap = {
  0: 'Nichtwald',
  1: 'Holzboden',
  2: 'Nichtholzboden',
  3: 'Nichtholzboden (früher Holzboden)',
  4: 'Blöße',
  5: 'Nichtholzboden (früher Blöße)',
  6: 'Holzboden (früher Nichtholzboden)',
  7: 'Holzboden (früher Nichtwald)',
  73: 'Wald (unklar)',
  74: 'Holzboden (sukz. Bestockung)',
  75: 'Nichtholzboden (sukz. Bestockung)',
  8: 'Wald (zeitw. unbestockt)',
  9: 'Nichtholzboden (Waldweg)'
};

const begehbarkeitMap = {
  1: 'begehbar',
  2: 'nicht begehbar'
};

function formatDate(val) {
  if (!val) return '';
  const d = new Date(val);
  return isNaN(d.getTime()) ? val : d.toLocaleDateString('de-DE');
}

// 5️⃣ Spaltendefinitionen
function buildColDefs() {
  MyColDefs.value = [
    {
      field: 'landesinventurleitung',
      headerName: 'Landesinventurleitung',
      filter: 'agTextColumnFilter'
    },
    {
      field: 'cluster_name',
      headerName: 'Trakt',
      filter: 'agNumberColumnFilter'
    },
    {
      field: 'plot_name',
      headerName: 'Ecke',
      filter: 'agNumberColumnFilter'
    },
    {
      field: 'troop_name',
      headerName: 'Trupp',
      filter: 'agTextColumnFilter'
    },
    {
      field: 'kt',
      headerName: 'Kontrolltrupp?',
      filter: 'agBooleanColumnFilter',
      valueFormatter: (p) => (p.value === true ? 'Ja' : p.value === false ? 'Nein' : '')
    },
    {
      field: 'abgabedatum',
      headerName: 'Abgabedatum',
      filter: 'agDateColumnFilter',
      valueFormatter: (p) => formatDate(p.value),
      filterParams: {
        comparator: (filterLocalDateAtMidnight, cellValue) => {
          if (!cellValue) return -1;
          const cellDate = new Date(cellValue);
          const cellDateAtMidnight = new Date(cellDate.getFullYear(), cellDate.getMonth(), cellDate.getDate());
          if (cellDateAtMidnight.getTime() === filterLocalDateAtMidnight.getTime()) return 0;
          return cellDateAtMidnight < filterLocalDateAtMidnight ? -1 : 1;
        }
      }
    },
    {
      field: 'waldstatus2027',
      headerName: 'Waldstatus 2027',
      filter: 'agNumberColumnFilter',
      valueFormatter: (p) => (p.value != null ? (waldstatusMap[p.value] ? `${p.value} (${waldstatusMap[p.value]})` : p.value) : '')
    },
    {
      field: 'begehbarkeit2027',
      headerName: 'Begehbarkeit 2027',
      filter: 'agNumberColumnFilter',
      valueFormatter: (p) => (p.value != null ? (begehbarkeitMap[p.value] ? `${p.value} (${begehbarkeitMap[p.value]})` : p.value) : '')
    }
  ];
}

// 6️⃣ Datenabruf via Supabase RPC
async function fetchData() {
  if (!selectedOrganisation.value) {
    tabledata.value = [];
    dataloaded.value = 0;
    return;
  }

  dataload.value = true;
  dataloaded.value = 0;

  try {
    const { data, error } = await supabase.rpc('stat_list_invalid_foreststatus', {
      user_id: selectedOrganisation.value
    });

    if (error) throw error;

    const formatted = (data || []).map(r => ({
      landesinventurleitung: r.landesinventurleitung || r.lil || '',
      cluster_name: r.cluster_name,
      plot_name: r.plot_name,
      troop_name: r.troop_name || '',
      kt: r.kt,
      abgabedatum: r.abgabedatum || r.abgabedatum_at || r.completed_at_survey_troop,
      waldstatus2027: r.waldstatus2027,
      begehbarkeit2027: r.begehbarkeit2027
    }));

    dataloaded.value = formatted.length;
    tabledata.value = formatted;
  } catch (err) {
    console.error('Fehler beim Laden von stat_list_invalid_foreststatus:', err);
    tabledata.value = [];
  } finally {
    dataload.value = false;
  }
}

function onGridReady(params) {
  gridApi.value = params.api;
}

function onOrgsLoaded(res) {
  organisationsList.value = res?.organisationsList || [];
}

watch(selectedOrganisation, async () => {
  if (selectedOrganisation.value) {
    await fetchData();
  } else {
    tabledata.value = [];
  }
});

onMounted(() => {
  buildColDefs();
});
</script>

<template>
  <OrganizationSelect
    v-model="selectedOrganisation"
    @loaded="onOrgsLoaded"
  />

  <v-card v-if="dataload === true" class="mb-4">
    <v-card-title class="d-flex flex-column align-center">
      <p><span>Lade Daten ({{ dataloaded }} Datensätze geladen...)</span></p>
      <p><v-progress-circular indeterminate color="primary" class="mt-2" /></p>
    </v-card-title>
  </v-card>

  <v-card>
    <v-card-title>Ergebnis</v-card-title>

    <ag-grid-vue
      v-if="selectedOrganisation && tabledata && tabledata.length > 0"
      :rowData="tabledata"
      :columnDefs="MyColDefs"
      :style="{ height: gridHeight }"
      style="width: 100%"
      :paginationAutoPageSize="true"
      :pagination="true"
      :autoSizeStrategy="autoSizeStrategy"
      :key="isDark"
      :theme="currentTheme"
      @grid-ready="onGridReady"
    />
    <v-card-text v-else class="text-center text-grey italic">
      Keine Daten für die aktuelle Auswahl verfügbar. Bitte Auswahl ändern.
    </v-card-text>

    <ExportCsvButton
      :grid-api="gridApi"
      filename-prefix="CI-Statistik_unzulaessige_waldentscheide"
      :selected-organisation="selectedOrganisation"
      :organisations-list="organisationsList"
      :disabled="!tabledata || tabledata.length === 0"
      label="CSV Export (Alle Traktecken)"
    />
  </v-card>
</template>

<style scoped>
</style>
