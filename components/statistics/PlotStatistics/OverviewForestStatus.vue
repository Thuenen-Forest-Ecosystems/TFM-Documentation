<script setup>
// 1️⃣ Component meta-information (JSDoc)
/**
 * @component OverviewForestStatus
 * @description A VitePress component for visualizing forest status decisions using AG Grid.
 * Nutzt die Supabase RPC-Funktion public.stat_overview_foreststatus(user_id text).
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

const MIN_GRID_HEIGHT = 200;
const gridHeight = computed(() => {
  const rowHeight = 42;               // default ag‑grid row height (themeQuartz)
  const headerFooterHeight = 100;      // header (~56px) + pagination bar (~42px) + borders
  const maxRows = 49;                 // max rows before pagination kicks in (displays 1 to 49)
  const rows = Math.min(tabledata.value?.length ?? 0, maxRows) || 1;
  const height = rowHeight * rows + headerFooterHeight;
  return `${Math.max(height, MIN_GRID_HEIGHT)}px`;
});

// 5️⃣ Column definitions
function buildColDefs() {
  const waDefinitions = [
    { code: '0', label: 'WA 0' },
    { code: '1', label: 'WA 1' },
    { code: '2', label: 'WA 2' },
    { code: '3', label: 'WA 3' },
    { code: '4', label: 'WA 4' },
    { code: '5', label: 'WA 5' },
    { code: '6', label: 'WA 6' },
    { code: '7', label: 'WA 7' },
    { code: '73', label: 'WA 73' },
    { code: '74', label: 'WA 74' },
    { code: '75', label: 'WA 75' },
    { code: '8', label: 'WA 8' },
    { code: '9', label: 'WA 9' }
  ];

  const waGroups = waDefinitions.map(wa => ({
    headerName: wa.label,
    marryChildren: true,
    children: [
      {
        field: `wa${wa.code}_begehbar`,
        headerName: 'beg.',
        headerTooltip: `${wa.label} begehbar`,
        filter: 'agNumberColumnFilter',
        width: 75,
        minWidth: 65,
        cellStyle: { textAlign: 'right' }
      },
      {
        field: `wa${wa.code}_unbegehbar`,
        headerName: 'unbeg.',
        headerTooltip: `${wa.label} unbegehbar`,
        filter: 'agNumberColumnFilter',
        width: 75,
        minWidth: 65,
        cellStyle: { textAlign: 'right' }
      }
    ]
  }));

  MyColDefs.value = [
    {
      field: 'landesinventurleitung',
      headerName: 'Landesinventurleitung',
      filter: 'agTextColumnFilter',
      minWidth: 160,
      pinned: 'left'
    },
    {
      field: 'troop_name',
      headerName: 'Trupp',
      filter: 'agTextColumnFilter',
      minWidth: 130,
      pinned: 'left'
    },
    {
      field: 'kt',
      headerName: 'KT',
      headerTooltip: 'Kontrolltrupp?',
      filter: 'agBooleanColumnFilter',
      width: 70,
      pinned: 'left',
      valueFormatter: (p) => (p.value === true ? 'Ja' : p.value === false ? 'Nein' : ''),
      cellStyle: { textAlign: 'center' }
    },
    ...waGroups
  ];
}

// 6️⃣ Supabase RPC
async function fetchData() {
  if (!selectedOrganisation.value) {
    tabledata.value = [];
    dataloaded.value = 0;
    return;
  }

  dataload.value = true;
  dataloaded.value = 0;

  try {
    const { data, error } = await supabase.rpc('stat_overview_foreststatus', {
      user_id: selectedOrganisation.value
    });

    if (error) throw error;

    const formatted = (data || []).map(r => ({
      landesinventurleitung: r.landesinventurleitung || r.lil || '',
      troop_name: r.troop_name || '',
      kt: r.kt,
      wa0_begehbar: r.wa0_begehbar ?? 0,
      wa0_unbegehbar: r.wa0_unbegehbar ?? 0,
      wa1_begehbar: r.wa1_begehbar ?? 0,
      wa1_unbegehbar: r.wa1_unbegehbar ?? 0,
      wa2_begehbar: r.wa2_begehbar ?? 0,
      wa2_unbegehbar: r.wa2_unbegehbar ?? 0,
      wa3_begehbar: r.wa3_begehbar ?? 0,
      wa3_unbegehbar: r.wa3_unbegehbar ?? 0,
      wa4_begehbar: r.wa4_begehbar ?? 0,
      wa4_unbegehbar: r.wa4_unbegehbar ?? 0,
      wa5_begehbar: r.wa5_begehbar ?? 0,
      wa5_unbegehbar: r.wa5_unbegehbar ?? 0,
      wa6_begehbar: r.wa6_begehbar ?? 0,
      wa6_unbegehbar: r.wa6_unbegehbar ?? 0,
      wa7_begehbar: r.wa7_begehbar ?? 0,
      wa7_unbegehbar: r.wa7_unbegehbar ?? 0,
      wa73_begehbar: r.wa73_begehbar ?? 0,
      wa73_unbegehbar: r.wa73_unbegehbar ?? 0,
      wa74_begehbar: r.wa74_begehbar ?? 0,
      wa74_unbegehbar: r.wa74_unbegehbar ?? 0,
      wa75_begehbar: r.wa75_begehbar ?? 0,
      wa75_unbegehbar: r.wa75_unbegehbar ?? 0,
      wa8_begehbar: r.wa8_begehbar ?? 0,
      wa8_unbegehbar: r.wa8_unbegehbar ?? 0,
      wa9_begehbar: r.wa9_begehbar ?? 0,
      wa9_unbegehbar: r.wa9_unbegehbar ?? 0
    }));

    dataloaded.value = formatted.length;
    tabledata.value = formatted;
  } catch (err) {
    console.error('Fehler beim Laden von stat_overview_foreststatus:', err);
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
      :key="isDark"
      :theme="currentTheme"
      @grid-ready="onGridReady"
    />
    <v-card-text v-else class="text-center text-grey italic">
      Keine Daten für die aktuelle Auswahl verfügbar. Bitte Auswahl ändern.
    </v-card-text>

    <ExportCsvButton
      :grid-api="gridApi"
      filename-prefix="CI-Statistik_ueberblick_waldentscheide"
      :selected-organisation="selectedOrganisation"
      :organisations-list="organisationsList"
      :disabled="!tabledata || tabledata.length === 0"
      label="CSV Export"
    />
  </v-card>
</template>

<style scoped>
</style>
