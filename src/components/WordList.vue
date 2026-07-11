<template>
  <div class="page">
    <div class="container">
      <div class="header">
        <button class="btn-back" @click="$emit('back')">← 返回</button>
        <h1>{{ groupName }}</h1>
        <p class="subtitle">已選 {{ enabledCount }} / {{ poolWords.length }} 個單字</p>
        <button class="btn-start" :disabled="enabledCount === 0" @click="$emit('start', enabledIds)">開始測驗</button>
        <div class="toggle-all-row">
          <button class="btn-toggle-all" @click="enableAll">全開</button>
          <button class="btn-toggle-all" @click="disableAll">全關</button>
        </div>
        <!-- Edit group: add/remove words (only for user groups) -->
        <div v-if="groupId !== null" class="edit-row">
          <button class="btn-toggle-all" :class="{ active: editMode }" @click="editMode = !editMode">
            {{ editMode ? '完成編輯' : '編輯單字' }}
          </button>
        </div>
      </div>

      <!-- Edit mode: search + show ALL words for adding/removing -->
      <div v-if="editMode" class="search-row">
        <input
          v-model="searchQuery"
          class="search-input"
          placeholder="搜尋單字或中文..."
        />
      </div>
      <div v-if="editMode" class="word-grid">
        <div
          v-for="word in filteredWords"
          :key="word.id"
          class="word-card"
          :class="{ 'in-group': isInGroup(word.id), 'not-in-group': !isInGroup(word.id) }"
          @click="toggleGroupWord(word.id)"
        >
          <div class="group-badge" :class="{ added: isInGroup(word.id) }">
            {{ isInGroup(word.id) ? '✓' : '+' }}
          </div>
          <div class="word-en">{{ word.word || word.sentence }}</div>
          <div class="word-zh">{{ word.meaning }} <span class="word-zhuyin" v-if="word.zhuyin">{{ word.zhuyin }}</span></div>
        </div>
      </div>

      <!-- Normal mode: show group words with toggle -->
      <div v-else class="word-grid">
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
import { ref, reactive, computed, watch } from 'vue'
import { words as allWords } from '../data/words.js'

const props = defineProps({
  groupId: { default: null },
})

defineEmits(['start', 'back'])

const STORAGE_KEY = 'vocab-enabled-words'
const GROUPS_KEY = 'vocab-groups'

// --- Enabled state ---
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

// --- Group data ---
function loadGroups() {
  try {
    const saved = localStorage.getItem(GROUPS_KEY)
    if (saved) return JSON.parse(saved)
  } catch {}
  return []
}

const groups = reactive(loadGroups())

function saveGroups() {
  localStorage.setItem(GROUPS_KEY, JSON.stringify(groups))
}

const editMode = ref(false)
const searchQuery = ref('')

const filteredWords = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  if (!q) return allWords
  return allWords.filter(w =>
    (w.word || w.sentence || '').toLowerCase().includes(q) ||
    w.meaning.includes(q) ||
    (w.zhuyin && w.zhuyin.includes(q))
  )
})

const currentGroup = computed(() => {
  if (props.groupId === null) return null
  return groups.find(g => g.id === props.groupId) || null
})

const groupName = computed(() => {
  return currentGroup.value ? currentGroup.value.name : '全部單字'
})

const poolWords = computed(() => {
  if (!currentGroup.value) return allWords
  return allWords.filter(w => currentGroup.value.wordIds.includes(w.id))
})

function isInGroup(wordId) {
  return currentGroup.value ? currentGroup.value.wordIds.includes(wordId) : false
}

function toggleGroupWord(wordId) {
  if (!currentGroup.value) return
  const idx = currentGroup.value.wordIds.indexOf(wordId)
  if (idx !== -1) {
    currentGroup.value.wordIds.splice(idx, 1)
  } else {
    currentGroup.value.wordIds.push(wordId)
  }
  saveGroups()
}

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

.btn-start {
  background: #fff;
  color: #764ba2;
  border: none;
  padding: 14px 48px;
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

.edit-row {
  margin-top: 12px;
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

.btn-toggle-all.active {
  background: #fff;
  color: #764ba2;
}

.search-row {
  display: flex;
  justify-content: center;
  margin-bottom: 20px;
}

.search-input {
  padding: 10px 18px;
  border-radius: 24px;
  border: 1px solid rgba(255,255,255,0.4);
  background: rgba(255,255,255,0.2);
  color: #fff;
  font-size: 0.95rem;
  outline: none;
  width: 100%;
  max-width: 400px;
}

.search-input::placeholder {
  color: rgba(255,255,255,0.55);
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

.word-card.not-in-group {
  opacity: 0.5;
}

.word-card.in-group {
  border-color: #68d391;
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

.group-badge {
  position: absolute;
  top: 12px;
  left: 12px;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: rgba(255,255,255,0.2);
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.85rem;
  font-weight: 700;
}

.group-badge.added {
  background: #68d391;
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
