<script setup lang="ts">
import { ref } from 'vue'
import type { Konyv } from '@/types/konyv'
import KonyvLista from '@/components/KonyvLista.vue'

// Az alkalmazás adatai: a kölcsönzött könyvek listája
const konyvek = ref<Konyv[]>([
  { id: 1, cim: 'A Pál utcai fiúk', szerzo: 'Molnár Ferenc', hatarido: '2026-12-18' },
  { id: 2, cim: 'Egri csillagok', szerzo: 'Gárdonyi Géza', hatarido: '2026-12-22' },
  { id: 3, cim: 'Abigél', szerzo: 'Szabó Magda', hatarido: '2027-01-08' },
  { id: 4, cim: 'Légy jó mindhalálig', szerzo: 'Móricz Zsigmond', hatarido: '2027-01-15' },
])

// Visszahozott könyv törlése a listából
function visszahoz(id: number) {
  konyvek.value = konyvek.value.filter(konyv => konyv.id !== id)
}
</script>

<template>
  <main class="konyvtar">
    <h1>📚 Kölcsönzött könyveim</h1>

    <KonyvLista
      :konyvek="konyvek"
      @visszahozta="visszahoz"
    />
  </main>
</template>

<style>
body {
  margin: 0;
  font-family: system-ui, sans-serif;
  background: #f4f1ea;
  color: #2b2b2b;
}

.konyvtar {
  max-width: 560px;
  margin: 40px auto;
  padding: 0 16px;
}

h1 {
  font-size: 1.6rem;
  margin-bottom: 20px;
}
</style>
