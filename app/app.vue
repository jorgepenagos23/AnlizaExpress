<template>
  <v-container class="py-4" fluid>
    <h1 class="mb-4 text-h5 text-white">MVExpressDash - Pedidos</h1>

    <!-- 🔍 Filtros -->
    <v-row class="mb-3" dense>
      <v-col cols="12" md="6" lg="4">
        <v-text-field
          v-model="searchCliente"
          label="Buscar por cliente"
          dense
          outlined
          color="primary"
        />
      </v-col>
      <v-col cols="12" md="6" lg="4">
        <v-text-field
          v-model="searchFecha"
          type="date"
          label="Filtrar por fecha"
          dense
          outlined
          color="secondary"
        />
      </v-col>
    </v-row>

    <!-- 📊 Gráfico -->
    <v-row class="mb-5">
      <v-col cols="12" md="8">
        <v-card class="pa-4 elevation-2">
          <h2 class="text-h6 mb-3">Pedidos por Estado</h2>

          <!-- 🔁 usamos key dinámica para forzar render si cambia -->
          <v-chart
            v-if="chartDataReady && !loading"
            :key="chartKey"
            class="h-96"
            :option="chartOptions"
            autoresize
          />

          <v-skeleton-loader
            v-else
            type="image"
            class="h-96"
          />
        </v-card>
      </v-col>
    </v-row>

    <!-- 📋 Tabla de pedidos -->
    <v-data-table
      :items="filteredPedidos"
      :headers="headers"
      item-key="id"
      dense
      class="elevation-2"
      hide-default-footer
    >
      <template #item.estado="{ item }">
        <v-chip :color="estadoColor(item.estado)" dark>
          {{ item.estado || 'N/A' }}
        </v-chip>
      </template>

      <template #item.productos="{ item }">
        <v-list dense class="pa-0 ma-0">
          <v-list-item
            v-for="prod in item.productos"
            :key="prod.sku"
            class="pa-0"
          >
            <v-list-item-content class="text-white text-caption">
              {{ prod.nombre }} ({{ prod.cantidad }} × ${{ Number(prod.precio_unitario).toFixed(2) }})
              = ${{ Number(prod.subtotal).toFixed(2) }}
            </v-list-item-content>
          </v-list-item>
        </v-list>
      </template>
    </v-data-table>
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { use } from 'echarts/core'
import VChart from 'vue-echarts'
import { BarChart } from 'echarts/charts'
import { TooltipComponent, LegendComponent, TitleComponent } from 'echarts/components'
import { CanvasRenderer } from 'echarts/renderers'

use([BarChart, TooltipComponent, LegendComponent, TitleComponent, CanvasRenderer])

// 🔹 Refs
const pedidos = ref([])
const loading = ref(true)
const searchCliente = ref('')
const searchFecha = ref('')
const chartKey = ref(0) // 👈 fuerza redibujo del gráfico

// 🔹 Cabeceras
const headers = [
  { text: 'Pedido', value: 'id' },
  { text: 'Cliente', value: 'cliente_id' },
  { text: 'Total', value: 'total' },
  { text: 'MV Usados', value: 'mv_coins_usados' },
  { text: 'MV Ganados', value: 'mv_coins_ganados' },
  { text: 'Estado', value: 'estado' },
  { text: 'Fecha', value: 'fecha_pedido' },
  { text: 'Dirección', value: 'CTEDIR_CODIGO_K' },
  { text: 'Entrega', value: 'CTEDIR_CODIGO_ENT' },
  { text: 'Productos', value: 'productos' },
]

// 🔹 Agrupar productos por pedido
const pedidosAgrupados = computed(() => {
  const map = {}
  pedidos.value.forEach(p => {
    if (!map[p.id]) map[p.id] = { ...p, productos: [] }
    map[p.id].productos.push({
      sku: p.sku,
      nombre: p.nombre,
      cantidad: p.cantidad,
      precio_unitario: p.precio_unitario,
      subtotal: p.subtotal,
    })
  })
  return Object.values(map)
})

// 🔹 Filtrar pedidos
const filteredPedidos = computed(() => {
  return pedidosAgrupados.value.filter(p => {
    const matchCliente = searchCliente.value
      ? p.cliente_id?.toString().toLowerCase().includes(searchCliente.value.toLowerCase())
      : true
    const matchFecha = searchFecha.value
      ? new Date(p.fecha_pedido).toISOString().startsWith(searchFecha.value)
      : true
    return matchCliente && matchFecha
  })
})

// 🔹 Colores por estado
const estadoColor = estado => {
  switch (estado) {
    case 'Entregado': return 'success'
    case 'Pendiente': return 'warning'
    case 'Cancelado': return 'error'
    default: return 'grey'
  }
}

// 🔹 Datos para gráfica
const chartDataReady = computed(() => pedidosAgrupados.value.length > 0)

const chartOptions = computed(() => {
  if (!chartDataReady.value) {
    return {
      title: { text: 'Cargando datos...', left: 'center' },
      series: [],
    }
  }

  const estadoStats = {}
  pedidosAgrupados.value.forEach(p => {
    const estado = p.estado || 'Sin Estado'
    const total = parseFloat(p.total) || 0
    if (!estadoStats[estado]) estadoStats[estado] = { total: 0, cantidad: 0 }
    estadoStats[estado].total += total
    estadoStats[estado].cantidad += 1
  })

  const estados = Object.keys(estadoStats)
  const totales = estados.map(e => estadoStats[e].total)
  const cantidades = estados.map(e => estadoStats[e].cantidad)

  return {
    backgroundColor: 'transparent',
    title: {
      text: 'Pedidos por Estado',
      left: 'center',
      textStyle: { color: '#fff', fontSize: 16 },
    },
    tooltip: {
      trigger: 'axis',
      axisPointer: { type: 'shadow' },
      formatter: params => {
        const estado = params[0].axisValue
        const totalMXN = params[0].value.toLocaleString('es-MX', { style: 'currency', currency: 'MXN' })
        const cantidad = params[1]?.value || 0
        return `
          <strong>${estado}</strong><br/>
          Total: ${totalMXN}<br/>
          Pedidos: ${cantidad}
        `
      },
    },
    legend: {
      data: ['Monto Total (MXN)', 'Cantidad de Pedidos'],
      top: '10%',
      textStyle: { color: '#ccc' },
    },
    xAxis: {
      type: 'category',
      data: estados,
      axisLabel: { color: '#ccc', rotate: 45 },
    },
    yAxis: [
      {
        type: 'value',
        name: 'Monto (MXN)',
        axisLabel: {
          formatter: value => `$${value.toLocaleString('es-MX')}`,
          color: '#ccc',
        },
      },
      {
        type: 'value',
        name: 'Pedidos',
        axisLabel: { color: '#ccc' },
      },
    ],
    series: [
      {
        name: 'Monto Total (MXN)',
        type: 'bar',
        data: totales,
        yAxisIndex: 0,
        itemStyle: { color: '#43A047' },
        label: {
          show: true,
          position: 'top',
          color: '#fff',
          formatter: val => `$${val.value.toLocaleString('es-MX')}`,
        },
      },
      {
        name: 'Cantidad de Pedidos',
        type: 'bar',
        data: cantidades,
        yAxisIndex: 1,
        itemStyle: { color: '#29B6F6' },
        label: {
          show: true,
          position: 'top',
          color: '#fff',
        },
      },
    ],
  }
})

// 🔁 Forzar actualización de gráfica al cambiar datos
watch(pedidosAgrupados, () => {
  chartKey.value++
})

// 📡 Carga de datos
onMounted(async () => {
  try {
    loading.value = true
    const data = await $fetch('https://grupomvapp.3utilities.com:5000/api/pedidos', {
      headers: { 'x-api-key': 'mvplay270410' },
    })
    pedidos.value = data
    console.log('Pedidos cargados:', data.length)
  } catch (err) {
    console.error('Error al cargar pedidos:', err)
  } finally {
    loading.value = false
    chartKey.value++ // 👈 redibuja la gráfica justo al final
  }
})
</script>

<style scoped>
.text-white {
  color: #fff !important;
}
.h-96 {
  height: 400px;
}
</style>
