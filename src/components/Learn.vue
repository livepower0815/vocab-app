<template>
  <div class="page">
    <div class="container">
      <div class="top-bar">
        <button class="btn-back" @click="$emit('back')">← 返回</button>
        <span class="progress">{{ current + 1 }} / {{ words.length }}</span>
      </div>

      <div class="progress-bar">
        <div class="progress-fill" :style="{ width: ((current + 1) / words.length * 100) + '%' }"></div>
      </div>

      <div class="card">
        <button class="btn-sound" @click="speak" :class="{ playing: isSpeaking }">
          <span class="sound-icon">🔊</span>
        </button>
        <div class="word-text">{{ currentWord.word || currentWord.sentence }}</div>
        <div class="divider"></div>
        <div class="meaning">{{ currentWord.meaning }}</div>
        <div class="zhuyin" v-if="currentWord.zhuyin">{{ currentWord.zhuyin }}</div>
      </div>

      <div class="nav-buttons">
        <button class="btn-nav" @click="prev" :disabled="current === 0">上一個</button>
        <button class="btn-nav primary" @click="next">
          {{ current === words.length - 1 ? '完成' : '下一個' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
  words: { type: Array, required: true },
})

const emit = defineEmits(['back'])

const current = ref(0)
const isSpeaking = ref(false)

const currentWord = computed(() => props.words[current.value])

function speak() {
  if (!window.speechSynthesis) return
  window.speechSynthesis.cancel()
  const text = currentWord.value.word || currentWord.value.sentence
  const utter = new SpeechSynthesisUtterance(text)
  utter.lang = 'en-US'
  utter.rate = 0.85
  isSpeaking.value = true
  utter.onend = () => { isSpeaking.value = false }
  utter.onerror = () => { isSpeaking.value = false }
  window.speechSynthesis.speak(utter)
}

function next() {
  if (current.value < props.words.length - 1) {
    current.value++
  } else {
    emit('back')
  }
}

function prev() {
  if (current.value > 0) current.value--
}

watch(current, () => {
  speak()
})

onMounted(() => {
  speak()
})

onBeforeUnmount(() => {
  window.speechSynthesis?.cancel()
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 40px 20px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.container {
  max-width: 500px;
  width: 100%;
}

.top-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 16px;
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
}

.btn-back:hover {
  background: rgba(255,255,255,0.3);
}

.progress {
  color: rgba(255,255,255,0.8);
  font-size: 0.95rem;
  font-weight: 600;
}

.progress-bar {
  height: 4px;
  background: rgba(255,255,255,0.2);
  border-radius: 2px;
  margin-bottom: 40px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #fff;
  border-radius: 2px;
  transition: width 0.4s ease;
}

.card {
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(12px);
  border: 2px solid rgba(255,255,255,0.25);
  border-radius: 28px;
  padding: 48px 40px 40px;
  text-align: center;
  position: relative;
  margin-bottom: 32px;
}

.btn-sound {
  position: absolute;
  top: 20px;
  right: 20px;
  background: rgba(255,255,255,0.2);
  border: none;
  border-radius: 50%;
  width: 44px;
  height: 44px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  transition: background 0.2s, transform 0.15s;
}

.btn-sound:hover {
  background: rgba(255,255,255,0.35);
}

.btn-sound.playing {
  background: rgba(255,255,255,0.4);
  animation: pulse 0.8s ease infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.1); }
}

.word-text {
  font-size: 2.8rem;
  font-weight: 700;
  color: #fff;
  text-shadow: 0 2px 8px rgba(0,0,0,0.2);
  margin-bottom: 24px;
  line-height: 1.2;
}

.divider {
  width: 48px;
  height: 2px;
  background: rgba(255,255,255,0.35);
  margin: 0 auto 24px;
  border-radius: 1px;
}

.meaning {
  font-size: 1.6rem;
  color: rgba(255,255,255,0.95);
  font-weight: 600;
  margin-bottom: 12px;
}

.zhuyin {
  font-size: 1rem;
  color: rgba(255,255,255,0.6);
  letter-spacing: 0.05em;
}

.nav-buttons {
  display: flex;
  gap: 16px;
}

.btn-nav {
  flex: 1;
  padding: 16px;
  border-radius: 50px;
  font-size: 1.05rem;
  font-weight: 700;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  border: 2px solid rgba(255,255,255,0.4);
  background: rgba(255,255,255,0.15);
  color: #fff;
}

.btn-nav:hover:not(:disabled) {
  background: rgba(255,255,255,0.25);
  transform: translateY(-2px);
}

.btn-nav:disabled {
  opacity: 0.3;
  cursor: default;
}

.btn-nav.primary {
  background: #fff;
  color: #764ba2;
  border-color: transparent;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
}

.btn-nav.primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(0,0,0,0.25);
}
</style>
