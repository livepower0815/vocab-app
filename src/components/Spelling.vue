<template>
  <div class="sp-card">
    <div class="question-label">請拼出這個單字</div>
    <img v-if="question.image" :src="question.image" alt="" class="quiz-image" />
    <div class="meaning-row">
      <div class="meaning-display">{{ question.meaning }} <span class="zhuyin-hint" v-if="question.zhuyin">{{ question.zhuyin }}</span></div>
      <button class="btn-speak" @click="speak" title="播放發音">
        <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"/><path d="M15.54 8.46a5 5 0 0 1 0 7.07"/><path d="M19.07 4.93a10 10 0 0 1 0 14.14"/></svg>
      </button>
    </div>

    <div class="letter-cells">
      <span
        v-for="(ch, i) in cells"
        :key="i"
        class="letter-cell"
        :class="cellClass(i)"
        :contenteditable="!answered"
        :data-index="i"
        @input="onCellInput($event, i)"
        @keydown="onCellKeydown($event, i)"
        @paste.prevent
        ref="cellRefs"
      >{{ userChars[i] }}</span>
    </div>

    <button
      class="btn-submit"
      :disabled="!allFilled || answered"
      @click="submitAnswer"
    >
      確認
    </button>

    <div v-if="answered" class="feedback" :class="isCorrect ? 'correct' : 'wrong'">
      {{ isCorrect ? '✓ 正確！' : `✗ 正確答案是：${question.word}` }}
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, nextTick } from 'vue'

const props = defineProps({
  question: Object,
})

const emit = defineEmits(['answer'])

const answered = ref(false)
const isCorrect = ref(false)
const cellRefs = ref([])

const word = computed(() => props.question.word)
const len = computed(() => word.value.length)

const cells = computed(() => word.value.split(''))

// Track user-typed characters per cell
const userChars = reactive({})

function firstEmptyIndex() {
  for (let i = 0; i < len.value; i++) {
    if (!userChars[i]) return i
  }
  return -1
}

const allFilled = computed(() => {
  for (let i = 0; i < len.value; i++) {
    if (!userChars[i]) return false
  }
  return true
})

function cellClass(i) {
  if (answered.value) {
    return userChars[i]?.toLowerCase() === word.value[i].toLowerCase() ? 'cell-correct' : 'cell-wrong'
  }
  if (userChars[i]) return 'cell-filled'
  return ''
}

function focusCell(i) {
  const el = cellRefs.value[i]
  if (!el) return
  el.focus()
  // Place cursor at end
  const range = document.createRange()
  const sel = window.getSelection()
  range.selectNodeContents(el)
  range.collapse(false)
  sel.removeAllRanges()
  sel.addRange(range)
}

function onCellInput(e, i) {
  if (answered.value) {
    e.target.textContent = userChars[i] || ''
    return
  }
  const text = e.target.textContent.replace(/[^a-zA-Z]/g, '')
  const ch = text.slice(-1)
  e.target.textContent = ch
  userChars[i] = ch

  if (ch) {
    for (let j = i + 1; j < len.value; j++) {
      if (!userChars[j]) {
        nextTick(() => focusCell(j))
        return
      }
    }
  }
}

function onCellKeydown(e, i) {
  if (answered.value) { e.preventDefault(); return }

  if (e.key === 'Backspace') {
    e.preventDefault()
    if (userChars[i]) {
      userChars[i] = ''
      const el = cellRefs.value[i]
      if (el) el.textContent = ''
    } else if (i > 0) {
      userChars[i - 1] = ''
      const el = cellRefs.value[i - 1]
      if (el) el.textContent = ''
      nextTick(() => focusCell(i - 1))
    }
  } else if (e.key === 'ArrowLeft') {
    e.preventDefault()
    if (i > 0) focusCell(i - 1)
  } else if (e.key === 'ArrowRight') {
    e.preventDefault()
    if (i < len.value - 1) focusCell(i + 1)
  } else if (e.key === 'Enter') {
    e.preventDefault()
    submitAnswer()
  }
}

function speak() {
  const utterance = new SpeechSynthesisUtterance(word.value)
  utterance.lang = 'en-US'
  utterance.rate = 0.85
  speechSynthesis.cancel()
  speechSynthesis.speak(utterance)
}

function submitAnswer() {
  if (!allFilled.value || answered.value) return
  answered.value = true
  const typed = Array.from({ length: len.value }, (_, i) => userChars[i] || '').join('')
  isCorrect.value = typed.toLowerCase() === word.value.toLowerCase()
  emit('answer', isCorrect.value)
}

onMounted(async () => {
  await nextTick()
  focusCell(0)
})
</script>

<style scoped>
.sp-card {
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

.meaning-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.meaning-display {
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

.letter-cells {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  flex-wrap: wrap;
  justify-content: center;
}

.letter-cell {
  width: 40px;
  height: 48px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  font-size: 1.3rem;
  font-weight: 700;
  font-family: monospace;
  color: #2d3748;
  background: #fff;
  outline: none;
  transition: border-color 0.2s, background 0.2s;
  text-transform: lowercase;
  caret-color: #764ba2;
  cursor: text;
}

.letter-cell:focus {
  border-color: #764ba2;
  box-shadow: 0 0 0 3px rgba(118, 75, 162, 0.15);
}

.letter-cell.cell-filled {
  border-color: #764ba2;
}

.letter-cell.cell-correct {
  background: #f0fff4;
  border-color: #38a169;
  color: #276749;
}

.letter-cell.cell-wrong {
  background: #fff5f5;
  border-color: #e53e3e;
  color: #c53030;
}

.btn-submit {
  display: block;
  width: 100%;
  padding: 14px 24px;
  background: #764ba2;
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-submit:hover:not(:disabled) {
  background: #553c9a;
}

.btn-submit:disabled {
  opacity: 0.5;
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
