<template>
  <div class="mc-card">
    <div class="question-label">這個單字的意思是？</div>
    <img v-if="question.image" :src="question.image" alt="" class="quiz-image" />
    <div class="word-row">
      <div class="word-display">{{ question.word }} <span class="zhuyin-hint" v-if="question.zhuyin">{{ question.zhuyin }}</span></div>
      <button class="btn-speak" @click="speak" title="播放發音">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></svg>
      </button>
    </div>

    <div class="options">
      <button
        v-for="opt in options"
        :key="opt.id"
        class="option-btn"
        :class="getOptionClass(opt)"
        :disabled="answered"
        @click="selectAnswer(opt)"
      >
        {{ opt.meaning }}
      </button>
    </div>

    <div v-if="answered" class="feedback" :class="isCorrect ? 'correct' : 'wrong'">
      {{ isCorrect ? '✓ 正確！' : `✗ 正確答案是：${question.meaning}` }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { words } from '../data/words.js'

const props = defineProps({
  question: Object,
  allWords: Array,
})

const emit = defineEmits(['answer'])

const answered = ref(false)
const selected = ref(null)
const isCorrect = ref(false)

function speak() {
  const utterance = new SpeechSynthesisUtterance(props.question.word)
  utterance.lang = 'en-US'
  utterance.rate = 0.85
  speechSynthesis.cancel()
  speechSynthesis.speak(utterance)
}

const options = computed(() => {
  const wrong = words
    .filter(w => w.id !== props.question.id)
    .sort(() => Math.random() - 0.5)
    .slice(0, 3)
  return [...wrong, props.question].sort(() => Math.random() - 0.5)
})

function selectAnswer(opt) {
  if (answered.value) return
  answered.value = true
  selected.value = opt
  isCorrect.value = opt.id === props.question.id
  emit('answer', isCorrect.value)
}

function getOptionClass(opt) {
  if (!answered.value) return ''
  if (opt.id === props.question.id) return 'correct'
  if (selected.value?.id === opt.id) return 'wrong'
  return 'dimmed'
}
</script>

<style scoped>
.mc-card {
  background: rgba(255,255,255,0.95);
  border-radius: 24px;
  padding: 36px 32px;
  box-shadow: 0 8px 40px rgba(0,0,0,0.2);
}

.question-label {
  font-size: 0.85rem;
  color: #718096;
  margin-bottom: 12px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.quiz-image {
  display: block;
  max-width: 200px;
  max-height: 140px;
  border-radius: 12px;
  object-fit: cover;
  margin-bottom: 16px;
  border: 2px solid #e2e8f0;
}

.word-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 12px;
}

.word-display {
  font-size: 2.8rem;
  font-weight: 800;
  color: #2d3748;
}

.btn-speak {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  border: 2px solid #e2e8f0;
  background: #f7fafc;
  color: #764ba2;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s;
  flex-shrink: 0;
}

.btn-speak:hover {
  background: #f3e8ff;
  border-color: #764ba2;
}

.btn-speak:active {
  transform: scale(0.92);
}

.zhuyin-hint {
  font-size: 1.2rem;
  font-weight: 400;
  color: #a0aec0;
  margin-left: 8px;
}

.options {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.option-btn {
  padding: 16px 12px;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  background: #f7fafc;
  color: #2d3748;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: 500;
}

.option-btn:hover:not(:disabled) {
  border-color: #764ba2;
  background: #f3e8ff;
  color: #764ba2;
}

.option-btn.correct {
  background: #c6f6d5;
  border-color: #38a169;
  color: #276749;
}

.option-btn.wrong {
  background: #fed7d7;
  border-color: #e53e3e;
  color: #c53030;
}

.option-btn.dimmed {
  opacity: 0.45;
}

.option-btn:disabled {
  cursor: default;
}

.feedback {
  margin-top: 20px;
  padding: 12px 16px;
  border-radius: 10px;
  font-weight: 600;
  font-size: 0.95rem;
}

.feedback.correct {
  background: #c6f6d5;
  color: #276749;
}

.feedback.wrong {
  background: #fed7d7;
  color: #c53030;
}
</style>
