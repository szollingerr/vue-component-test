<script setup lang="ts">
import type { Konyv } from '@/types/konyv'

const props = defineProps<{ konyv: Konyv }>()

const emit = defineEmits<{
  visszahozta: [id: number]
}>()

function visszahoz() {
  emit('visszahozta', props.konyv.id)
}
</script>

<template>
  <li class="elem">
    <div class="adatok">
      <span class="cim">{{ konyv.cim }}</span>
      <span class="szerzo">{{ konyv.szerzo }}</span>
      <span class="hatarido">Határidő: {{ konyv.hatarido }}</span>
    </div>

    <button class="gomb" @click="visszahoz">Visszahoztam</button>
  </li>
</template>

<style scoped>
.elem {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 16px;
  background: #fff;
  border-left: 5px solid #8b5e3c;
  border-radius: 6px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.adatok {
  display: flex;
  flex-direction: column;
}

.cim {
  font-weight: bold;
}

.szerzo {
  color: #555;
}

.hatarido {
  font-size: 0.85rem;
  color: #8b5e3c;
}

.gomb {
  padding: 6px 12px;
  border: none;
  border-radius: 4px;
  background: #2e7d32;
  color: #fff;
  cursor: pointer;
}

.gomb:hover {
  background: #1b5e20;
}
</style>
