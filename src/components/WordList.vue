<template>
  <div class="page">
    <div class="container">
      <div class="header">
        <button class="btn-back" @click="$emit('back')">← 返回</button>
        <h1>{{ groupName }}</h1>
        <p class="subtitle">已選 {{ enabledCount }} / {{ poolWords.length }} 個單字</p>
        <div class="action-row">
          <button class="btn-learn" :disabled="enabledCount === 0" @click="$emit('learn', enabledIds)">學習</button>
          <button class="btn-start" :disabled="enabledCount === 0" @click="$emit('start', enabledIds)">測驗</button>
        </div>
        <div class="toggle-all-row">
          <button class="btn-toggle-all" @click="enableAll">全開</button>
          <button class="btn-toggle-all" @click="disableAll">全關</button>
        </div>
        </div>

      <div class="word-grid">
        <div
          v-for="word in poolWords"
          :key="word.id"
          class="word-card"
          :class="{ disabled: !enabled[word.id] }"
          @click="toggleWord(word.id)"
        >
          <div class="card-toggle" :class="{ on: enabled[word.id] }">
            <div class="toggle-knob"></div>
          </div>
          <div class="word-en">{{ word.word || word.sentence }}</div>
          <div class="word-zh">{{ word.meaning }} <span class="word-zhuyin" v-if="word.zhuyin">{{ word.zhuyin }}</span></div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, computed, watch } from 'vue'
import { words as allWords } from '../data/words.js'

const props = defineProps({
  groupId: { default: null },
})

defineEmits(['start', 'learn', 'back'])

const STORAGE_KEY = 'vocab-enabled-words'

function loadEnabled() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) {
      const parsed = JSON.parse(saved)
      return Object.fromEntries(allWords.map(w => [w.id, parsed[w.id] ?? true]))
    }
  } catch {}
  return Object.fromEntries(allWords.map(w => [w.id, true]))
}

const enabled = reactive(loadEnabled())

watch(enabled, (val) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(val))
}, { deep: true })

const groupName = computed(() => {
  return props.groupId === null ? '全部單字' : `Lesson-${props.groupId}`
})

const poolWords = computed(() => {
  if (props.groupId === null) return allWords
  return allWords.filter(w => w.group === props.groupId)
})

function toggleWord(id) {
  enabled[id] = !enabled[id]
}

function enableAll() {
  poolWords.value.forEach(w => { enabled[w.id] = true })
}

function disableAll() {
  poolWords.value.forEach(w => { enabled[w.id] = false })
}

const enabledIds = computed(() => poolWords.value.filter(w => enabled[w.id]).map(w => w.id))
const enabledCount = computed(() => enabledIds.value.length)
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 40px 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 40px;
}

.btn-back {
  background: rgba(255,255,255,0.2);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.3);
  padding: 8px 20px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.2s;
  margin-bottom: 16px;
}

.btn-back:hover {
  background: rgba(255,255,255,0.3);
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
  margin-bottom: 24px;
}

.action-row {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 4px;
}

.btn-learn {
  background: rgba(255,255,255,0.2);
  color: #fff;
  border: 2px solid rgba(255,255,255,0.5);
  padding: 14px 40px;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s, background 0.2s;
}

.btn-learn:hover:not(:disabled) {
  transform: translateY(-2px);
  background: rgba(255,255,255,0.3);
}

.btn-learn:disabled {
  opacity: 0.5;
  cursor: default;
}

.btn-start {
  background: #fff;
  color: #764ba2;
  border: none;
  padding: 14px 40px;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-start:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(0,0,0,0.25);
}

.btn-start:disabled {
  opacity: 0.5;
  cursor: default;
}

.toggle-all-row {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-top: 16px;
}

.btn-toggle-all {
  background: rgba(255, 255, 255, 0.2);
  color: #fff;
  border: 1px solid rgba(255, 255, 255, 0.4);
  padding: 8px 24px;
  border-radius: 20px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-toggle-all:hover {
  background: rgba(255, 255, 255, 0.35);
}


.word-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;
}

.word-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  border: 2px solid rgba(255, 255, 255, 0.25);
  border-radius: 16px;
  padding: 20px;
  transition: transform 0.2s, background 0.2s, opacity 0.2s, border-color 0.2s;
  cursor: pointer;
  position: relative;
  user-select: none;
}

.word-card:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.22);
}

.word-card.disabled {
  opacity: 0.4;
  border-color: rgba(255, 255, 255, 0.1);
}

.card-toggle {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 36px;
  height: 20px;
  border-radius: 10px;
  background: rgba(255, 255, 255, 0.2);
  transition: background 0.2s;
  padding: 2px;
}

.card-toggle.on {
  background: #68d391;
}

.toggle-knob {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #fff;
  transition: transform 0.2s;
  transform: translateX(0);
}

.card-toggle.on .toggle-knob {
  transform: translateX(16px);
}

.word-en {
  font-size: 1.25rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 4px;
}

.word-zh {
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 8px;
}

.word-zhuyin {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.55);
  margin-left: 6px;
}
</style>
