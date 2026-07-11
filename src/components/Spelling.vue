<template>
  <div class="sp-card">
    <div class="question-label">請拼出這個單字</div>
    <div class="meaning-display">{{ question.meaning }}</div>

    <div class="hint-row">
      <button class="btn-hint" @click="revealHint" :disabled="hintLevel >= maxHints || answered">
        提示 ({{ hintLevel }}/{{ maxHints }})
      </button>
    </div>

    <div class="letter-cells">
      <span
        v-for="(ch, i) in cells"
        :key="i"
        class="letter-cell"
        :class="cellClass(i)"
        :contenteditable="!isRevealed(i) && !answered"
        :data-index="i"
        @input="onCellInput($event, i)"
        @keydown="onCellKeydown($event, i)"
        @paste.prevent
        ref="cellRefs"
      >{{ isRevealed(i) ? ch.upper : userChars[i] }}</span>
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
import { ref, reactive, computed, onMounted, nextTick, watch } from 'vue'

const props = defineProps({
  question: Object,
})

const emit = defineEmits(['answer'])

const answered = ref(false)
const isCorrect = ref(false)
const hintLevel = ref(0)
const cellRefs = ref([])

const word = computed(() => props.question.word)
const len = computed(() => word.value.length)

const maxHints = computed(() => Math.floor(len.value / 2))

// Each cell: { upper: original char }
const cells = computed(() =>
  word.value.split('').map(ch => ({ upper: ch }))
)

// Track user-typed characters per cell
const userChars = reactive({})

function isRevealed(i) {
  // First letter always revealed; hint reveals from index 1 up to hintLevel
  return i === 0 || i <= hintLevel.value
}

// When hintLevel changes, fill in revealed chars and clear their editable text
watch(hintLevel, () => {
  for (let i = 0; i <= hintLevel.value; i++) {
    userChars[i] = word.value[i]
  }
  nextTick(() => {
    // Focus first empty cell
    const idx = firstEmptyIndex()
    if (idx !== -1) focusCell(idx)
  })
})

function firstEmptyIndex() {
  for (let i = 0; i < len.value; i++) {
    if (!isRevealed(i) && !userChars[i]) return i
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
  if (isRevealed(i)) return 'cell-revealed'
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
  if (isRevealed(i) || answered.value) {
    e.target.textContent = isRevealed(i) ? word.value[i] : (userChars[i] || '')
    return
  }
  const text = e.target.textContent.replace(/[^a-zA-Z]/g, '')
  const ch = text.slice(-1) // Take last typed char
  e.target.textContent = ch
  userChars[i] = ch

  if (ch) {
    // Move to next empty cell
    for (let j = i + 1; j < len.value; j++) {
      if (!isRevealed(j) && !userChars[j]) {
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
    if (userChars[i] && !isRevealed(i)) {
      userChars[i] = ''
      const el = cellRefs.value[i]
      if (el) el.textContent = ''
    } else {
      // Move to previous editable cell
      for (let j = i - 1; j >= 0; j--) {
        if (!isRevealed(j)) {
          userChars[j] = ''
          const el = cellRefs.value[j]
          if (el) el.textContent = ''
          nextTick(() => focusCell(j))
          return
        }
      }
    }
  } else if (e.key === 'ArrowLeft') {
    e.preventDefault()
    for (let j = i - 1; j >= 0; j--) {
      if (!isRevealed(j)) { focusCell(j); return }
    }
  } else if (e.key === 'ArrowRight') {
    e.preventDefault()
    for (let j = i + 1; j < len.value; j++) {
      if (!isRevealed(j)) { focusCell(j); return }
    }
  } else if (e.key === 'Enter') {
    e.preventDefault()
    submitAnswer()
  }
}

function revealHint() {
  if (hintLevel.value < maxHints.value) hintLevel.value++
}

function submitAnswer() {
  if (!allFilled.value || answered.value) return
  answered.value = true
  const typed = Array.from({ length: len.value }, (_, i) => userChars[i] || '').join('')
  isCorrect.value = typed.toLowerCase() === word.value.toLowerCase()
  emit('answer', isCorrect.value)
}

onMounted(async () => {
  // Reveal first letter
  userChars[0] = word.value[0]
  await nextTick()
  // Focus first editable cell
  const idx = firstEmptyIndex()
  if (idx !== -1) focusCell(idx)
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

.meaning-display {
  font-size: 2.8rem;
  font-weight: 800;
  color: #2d3748;
  margin-bottom: 20px;
}

.hint-row {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 24px;
}

.btn-hint {
  background: #ebf4ff;
  color: #3182ce;
  border: 1px solid #bee3f8;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-hint:hover:not(:disabled) {
  background: #bee3f8;
}

.btn-hint:disabled {
  opacity: 0.45;
  cursor: default;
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

.letter-cell.cell-revealed {
  background: #ebf4ff;
  color: #3182ce;
  border-color: #bee3f8;
  cursor: default;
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
