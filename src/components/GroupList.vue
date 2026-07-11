<template>
  <div class="page">
    <div class="container">
      <div class="header">
        <h1>英文單字學習</h1>
        <p class="subtitle">選擇群組開始練習</p>
      </div>

      <div class="group-grid">
        <!-- All words card -->
        <div class="group-card all-card" @click="$emit('select', null)">
          <div class="group-icon">📚</div>
          <div class="group-name">全部單字</div>
          <div class="group-count">{{ words.length }} 個單字</div>
        </div>

        <!-- Lesson groups derived from words.js -->
        <div
          v-for="g in lessonGroups"
          :key="g.number"
          class="group-card"
          @click="$emit('select', g.number)"
        >
          <div class="group-icon">📖</div>
          <div class="group-name">Lesson-{{ g.number }}</div>
          <div class="group-count">{{ g.count }} 個單字</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { words } from '../data/words.js'

defineEmits(['select'])

const lessonGroups = computed(() => {
  const map = new Map()
  for (const w of words) {
    if (w.group != null) {
      map.set(w.group, (map.get(w.group) || 0) + 1)
    }
  }
  return [...map.entries()]
    .sort((a, b) => a[0] - b[0])
    .map(([number, count]) => ({ number, count }))
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 40px 20px;
}

.container {
  max-width: 700px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 40px;
}

h1 {
  font-size: 2.4rem;
  color: #fff;
  font-weight: 700;
  margin-bottom: 8px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.subtitle {
  color: rgba(255, 255, 255, 0.85);
  font-size: 1rem;
}

.group-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 20px;
}

.group-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  border: 2px solid rgba(255, 255, 255, 0.25);
  border-radius: 20px;
  padding: 32px 20px;
  text-align: center;
  cursor: pointer;
  transition: transform 0.2s, background 0.2s, border-color 0.2s;
  position: relative;
  user-select: none;
}

.group-card:hover {
  transform: translateY(-4px);
  background: rgba(255, 255, 255, 0.22);
}

.group-card.all-card {
  border-color: rgba(255, 255, 255, 0.5);
}

.group-icon {
  font-size: 2.5rem;
  margin-bottom: 12px;
}

.group-name {
  font-size: 1.15rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 6px;
}

.group-count {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.65);
}

</style>
