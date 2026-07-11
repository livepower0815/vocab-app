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

        <!-- User groups -->
        <div
          v-for="g in groups"
          :key="g.id"
          class="group-card"
          @click="$emit('select', g.id)"
        >
          <button class="btn-delete" @click.stop="deleteGroup(g.id)" title="刪除群組">&times;</button>
          <div class="group-icon">📁</div>
          <div class="group-name">{{ g.name }}</div>
          <div class="group-count">{{ g.wordIds.length }} 個單字</div>
        </div>

        <!-- Add group card -->
        <div v-if="!showNewGroup" class="group-card add-card" @click="showNewGroup = true">
          <div class="group-icon">+</div>
          <div class="group-name">新增群組</div>
        </div>

        <!-- New group input card -->
        <div v-else class="group-card input-card">
          <input
            v-model="newGroupName"
            class="group-input"
            placeholder="群組名稱"
            @keydown.enter="createGroup"
            @keydown.escape="cancelNew"
            ref="inputRef"
          />
          <div class="input-actions">
            <button class="btn-action" @click="createGroup">建立</button>
            <button class="btn-action cancel" @click="cancelNew">取消</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, watch, nextTick } from 'vue'
import { words } from '../data/words.js'

const GROUPS_KEY = 'vocab-groups'

const emit = defineEmits(['select'])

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

const showNewGroup = ref(false)
const newGroupName = ref('')
const inputRef = ref(null)

let nextGroupId = groups.length ? Math.max(...groups.map(g => g.id)) + 1 : 1

function createGroup() {
  const name = newGroupName.value.trim()
  if (!name) return
  groups.push({ id: nextGroupId++, name, wordIds: [] })
  saveGroups()
  cancelNew()
}

function deleteGroup(id) {
  const idx = groups.findIndex(g => g.id === id)
  if (idx !== -1) {
    groups.splice(idx, 1)
    saveGroups()
  }
}

function cancelNew() {
  newGroupName.value = ''
  showNewGroup.value = false
}

watch(showNewGroup, (v) => {
  if (v) nextTick(() => inputRef.value?.focus())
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

.group-card.add-card {
  border-style: dashed;
  opacity: 0.7;
}

.group-card.add-card:hover {
  opacity: 1;
}

.group-card.input-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 12px;
  cursor: default;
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

.btn-delete {
  position: absolute;
  top: 10px;
  right: 10px;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, 0.15);
  color: rgba(255, 255, 255, 0.6);
  font-size: 1.1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
  line-height: 1;
}

.btn-delete:hover {
  background: #e53e3e;
  color: #fff;
}

.group-input {
  padding: 10px 14px;
  border-radius: 12px;
  border: 1px solid rgba(255,255,255,0.4);
  background: rgba(255,255,255,0.2);
  color: #fff;
  font-size: 0.95rem;
  outline: none;
  width: 100%;
  text-align: center;
}

.group-input::placeholder {
  color: rgba(255,255,255,0.5);
}

.input-actions {
  display: flex;
  gap: 8px;
}

.btn-action {
  background: rgba(255,255,255,0.25);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.4);
  padding: 6px 16px;
  border-radius: 16px;
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-action:hover {
  background: rgba(255,255,255,0.4);
}

.btn-action.cancel {
  background: rgba(255,255,255,0.1);
}
</style>
