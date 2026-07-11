<template>
  <div class="mc-card">
    <div class="question-label">這個單字的意思是？</div>
    <div class="word-display">{{ question.word }}</div>
    <div class="example">{{ question.example }}</div>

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

.word-display {
  font-size: 2.8rem;
  font-weight: 800;
  color: #2d3748;
  margin-bottom: 12px;
}

.example {
  font-size: 0.9rem;
  color: #a0aec0;
  font-style: italic;
  margin-bottom: 32px;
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
