<template>
  <div class="w-full">
    <table class="w-full border-collapse" :class="tableClass">
      <thead>
        <tr class="bg-slate-900/50 border-b border-slate-700/50">
          <th 
            v-for="(header, index) in headers" 
            :key="index"
            class="text-left px-3 py-2 font-bold leading-tight"
            :class="headerClass"
          >
            {{ header }}
          </th>
        </tr>
      </thead>
      <tbody class="text-slate-300">
        <tr 
          v-for="(row, rowIndex) in rows" 
          :key="rowIndex"
          class="border-b border-slate-700/30"
          :class="{'bg-slate-800/20': rowIndex % 2 === 1}"
        >
          <td 
            v-for="(cell, cellIndex) in row.cells" 
            :key="cellIndex"
            class="px-3 py-2 leading-relaxed"
            :class="[cellClass, cellIndex === 0 ? 'font-semibold text-white' : '']"
          >
            {{ cell }}
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface TableRow {
  cells: string[]
}

interface Props {
  headers: string[]
  rows: TableRow[]
  compact?: boolean
  headerColor?: 'blue' | 'emerald' | 'amber'
}

const props = withDefaults(defineProps<Props>(), {
  compact: false,
  headerColor: 'blue'
})

const tableClass = computed(() => {
  return props.compact ? 'text-xs' : 'text-sm'
})

const headerClass = computed(() => {
  const colorMap = {
    blue: 'text-blue-400',
    emerald: 'text-emerald-400',
    amber: 'text-amber-400'
  }
  return colorMap[props.headerColor]
})

const cellClass = computed(() => {
  return props.compact ? 'text-xs' : 'text-sm'
})
</script>







