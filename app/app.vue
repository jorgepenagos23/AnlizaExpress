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

    <!-- 📋 Tabla de pedidos responsive -->
    <v-row>
      <v-col cols="12">
        <!-- Desktop / Tablet: tabla normal -->
        <v-sheet class="elevation-2 d-none d-md-block" style="overflow-x:auto;">
          <v-data-table
            :items="filteredPedidos"
            :headers="headers"
            item-key="id"
            dense
            hide-default-footer
            class="text-nowrap"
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
        </v-sheet>

        <!-- Mobile: tarjetas verticales -->
        <v-sheet class="d-block d-md-none">
          <v-row dense>
            <v-col cols="12" v-for="pedido in filteredPedidos" :key="pedido.id">
              <v-card class="pa-3 mb-3 elevation-2">
                <v-row>
                  <v-col cols="12"><strong>Pedido:</strong> {{ pedido.id }}</v-col>
                  <v-col cols="12"><strong>Cliente:</strong> {{ pedido.cliente_id }}</v-col>
                  <v-col cols="12"><strong>Total:</strong> ${{ Number(pedido.total).toFixed(2) }}</v-col>
                  <v-col cols="12"><strong>MV Usados:</strong> {{ pedido.mv_coins_usados }}</v-col>
                  <v-col cols="12"><strong>MV Ganados:</strong> {{ pedido.mv_coins_ganados }}</v-col>
                  <v-col cols="12">
                    <strong>Estado:</strong>
                    <v-chip :color="estadoColor(pedido.estado)" dark>{{ pedido.estado || 'N/A' }}</v-chip>
                  </v-col>
                  <v-col cols="12"><strong>Fecha:</strong> {{ pedido.fecha_pedido }}</v-col>
                  <v-col cols="12"><strong>Dirección:</strong> {{ pedido.CTEDIR_CODIGO_K }}</v-col>
                  <v-col cols="12"><strong>Entrega:</strong> {{ pedido.CTEDIR_CODIGO_ENT }}</v-col>
                  <v-col cols="12">
                    <strong>Productos:</strong>
                    <v-list dense class="pa-0 ma-0">
                      <v-list-item
                        v-for="prod in pedido.productos"
                        :key="prod.sku"
                        class="pa-0"
                      >
                        <v-list-item-content class="text-white text-caption">
                          {{ prod.nombre }} ({{ prod.cantidad }} × ${{ Number(prod.precio_unitario).toFixed(2) }})
                          = ${{ Number(prod.subtotal).toFixed(2) }}
                        </v-list-item-content>
                      </v-list-item>
                    </v-list>
                  </v-col>
                </v-row>
              </v-card>
            </v-col>
          </v-row>
        </v-sheet>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted, nextTick } from 'vue'

const pedidos = ref([])
const loading = ref(true)
const searchCliente = ref('')
const searchFecha = ref('')

// Cabeceras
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
]

// Agrupar productos por pedido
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

// Filtrar pedidos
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

// Colores por estado
const estadoColor = estado => {
  switch (estado) {
    case 'Entregado': return 'success'
    case 'Pendiente': return 'warning'
    case 'Cancelado': return 'error'
    default: return 'grey'
  }
}

// Carga de datos
onMounted(async () => {
  loading.value = true
  try {
    const data = await $fetch('https://grupomvapp.3utilities.com:5000/api/pedidos', {
      headers: { 'x-api-key': 'mvplay270410' },
    })
    pedidos.value = data
    await nextTick()
  } catch (err) {
    console.error('Error al cargar pedidos:', err)
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.text-white { color: #fff !important; }
</style>
