<template>
  <div class="sp-card">
    <div class="question-label">{{ isSentence ? '請排出正確句子' : '請拼出這個單字' }}</div>
    <div class="meaning-row">
      <div class="meaning-display">
        {{ question.meaning }} <span class="zhuyin-hint" v-if="question.zhuyin">{{ question.zhuyin }}</span>
      </div>
      <button class="btn-speak" @click="speak" title="播放發音">
        <svg
          width="22"
          height="22"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5" />
          <path d="M15.54 8.46a5 5 0 0 1 0 7.07" />
          <path d="M19.07 4.93a10 10 0 0 1 0 14.14" />
        </svg>
      </button>
    </div>

    <!-- Sentence mode: word slots -->
    <div v-if="isSentence" class="word-slots">
      <span
        v-for="(w, i) in sentenceLen"
        :key="i"
        class="word-slot"
        :class="slotClass(i)"
        @click="removeSlot(i)"
      >{{ userSlots[i] || '___' }}</span>
    </div>

    <div v-if="isSentence" class="letter-picks">
      <button
        v-for="(item, i) in shuffledWords"
        :key="i"
        class="pick-btn word-pick-btn"
        :class="{ used: item.used }"
        :disabled="item.used || answered"
        @click="pickWord(i)"
      >{{ item.text }}</button>
    </div>

    <!-- Word mode: letter slots -->
    <div v-else class="letter-cells">
      <span
        v-for="(ch, i) in len"
        :key="i"
        class="letter-cell"
        :class="[cellClass(i), { 'cell-space': word[i] === ' ' }]"
        @click="removeChar(i)"
      >{{ userChars[i] || '' }}</span>
    </div>

    <div v-if="!isSentence" class="letter-picks">
      <button
        v-for="(letter, i) in shuffledLetters"
        :key="i"
        class="pick-btn"
        :class="{ used: letter.used }"
        :disabled="letter.used || answered"
        @click="pickLetter(i)"
      >
        {{ letter.ch }}
      </button>
    </div>

    <button class="btn-submit" :disabled="!allFilled || answered" @click="submitAnswer">確認</button>

    <div v-if="answered" class="feedback" :class="isCorrect ? 'correct' : 'wrong'">
      {{ isCorrect ? '✓ 正確！' : `✗ 正確答案是：${answer}` }}
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'

const props = defineProps({
  question: Object
})

const emit = defineEmits(['answer'])

const answered = ref(false)
const isCorrect = ref(false)

const isSentence = computed(() => !!props.question.sentence)
const answer = computed(() => props.question.sentence || props.question.word)

// Sound effects using Web Audio API
const audioCtx = new (window.AudioContext || window.webkitAudioContext)()

function playTone(freq, duration, type = 'sine', volume = 0.3) {
  const osc = audioCtx.createOscillator()
  const gain = audioCtx.createGain()
  osc.type = type
  osc.frequency.value = freq
  gain.gain.value = volume
  gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration)
  osc.connect(gain)
  gain.connect(audioCtx.destination)
  osc.start()
  osc.stop(audioCtx.currentTime + duration)
}

function playPick() { playTone(600, 0.08, 'sine', 0.2) }
function playRemove() { playTone(300, 0.1, 'triangle', 0.15) }
function playCorrect() {
  playTone(523, 0.12, 'sine', 0.25)
  setTimeout(() => playTone(659, 0.12, 'sine', 0.25), 100)
  setTimeout(() => playTone(784, 0.2, 'sine', 0.25), 200)
}
function playWrong() {
  playTone(200, 0.2, 'sawtooth', 0.15)
  setTimeout(() => playTone(160, 0.3, 'sawtooth', 0.15), 200)
}

// ========== Word (letter) mode ==========
const word = computed(() => props.question.word || '')
const len = computed(() => word.value.length)
const userChars = reactive({})

// Characters that are auto-filled (spaces, hyphens, apostrophes)
const autoChars = new Set()
if (!isSentence.value) {
  word.value.split('').forEach((ch, i) => {
    if (/[^a-zA-Z]/.test(ch)) {
      autoChars.add(i)
      userChars[i] = ch
    }
  })
}

// Only include actual letters in the pick pool
const alphabet = 'abcdefghijklmnopqrstuvwxyz'
const extraLetters = []
if (!isSentence.value) {
  while (extraLetters.length < 2) {
    extraLetters.push(alphabet[Math.floor(Math.random() * 26)])
  }
}
const shuffledLetters = reactive(
  isSentence.value ? [] :
  [...word.value.split('').filter(ch => /[a-zA-Z]/.test(ch)).map(ch => ({ ch: ch.toLowerCase(), used: false })),
   ...extraLetters.map(ch => ({ ch, used: false }))
  ].sort(() => Math.random() - 0.5)
)

function isAutoChar(i) {
  return autoChars.has(i)
}

function firstEmptyIndex() {
  for (let i = 0; i < len.value; i++) {
    if (!isAutoChar(i) && !userChars[i]) return i
  }
  return -1
}

function pickLetter(pickIndex) {
  if (answered.value) return
  const slot = firstEmptyIndex()
  if (slot === -1) return
  userChars[slot] = shuffledLetters[pickIndex].ch
  shuffledLetters[pickIndex].used = true
  userChars[`_src_${slot}`] = pickIndex
  playPick()
}

function removeChar(slot) {
  if (answered.value || isAutoChar(slot) || !userChars[slot]) return
  playRemove()
  const pickIndex = userChars[`_src_${slot}`]
  if (pickIndex !== undefined) shuffledLetters[pickIndex].used = false
  // Collect remaining editable chars after removing this slot
  const items = [], sources = []
  for (let i = 0; i < len.value; i++) {
    if (isAutoChar(i)) continue
    if (i !== slot && userChars[i]) {
      items.push(userChars[i])
      sources.push(userChars[`_src_${i}`])
    }
  }
  let idx = 0
  for (let i = 0; i < len.value; i++) {
    if (isAutoChar(i)) continue
    if (idx < items.length) {
      userChars[i] = items[idx]
      userChars[`_src_${i}`] = sources[idx]
      idx++
    } else {
      userChars[i] = ''
      delete userChars[`_src_${i}`]
    }
  }
}

function cellClass(i) {
  if (isAutoChar(i)) return 'cell-auto'
  if (answered.value) {
    return userChars[i]?.toLowerCase() === word.value[i].toLowerCase() ? 'cell-correct' : 'cell-wrong'
  }
  if (userChars[i]) return 'cell-filled'
  return ''
}

// ========== Sentence (word) mode ==========
const sentenceWords = computed(() => isSentence.value ? props.question.sentence.split(/\s+/) : [])
const sentenceLen = computed(() => sentenceWords.value.length)
const userSlots = reactive({})

const shuffledWords = reactive(
  isSentence.value
    ? sentenceWords.value.map(w => ({ text: w, used: false })).sort(() => Math.random() - 0.5)
    : []
)

function firstEmptySlot() {
  for (let i = 0; i < sentenceLen.value; i++) {
    if (!userSlots[i]) return i
  }
  return -1
}

function pickWord(pickIndex) {
  if (answered.value) return
  const slot = firstEmptySlot()
  if (slot === -1) return
  userSlots[slot] = shuffledWords[pickIndex].text
  shuffledWords[pickIndex].used = true
  userSlots[`_src_${slot}`] = pickIndex
  playPick()
}

function removeSlot(slot) {
  if (answered.value || !userSlots[slot]) return
  playRemove()
  const pickIndex = userSlots[`_src_${slot}`]
  if (pickIndex !== undefined) shuffledWords[pickIndex].used = false
  const items = [], sources = []
  for (let i = 0; i < sentenceLen.value; i++) {
    if (i !== slot && userSlots[i]) {
      items.push(userSlots[i])
      sources.push(userSlots[`_src_${i}`])
    }
  }
  for (let i = 0; i < sentenceLen.value; i++) {
    if (i < items.length) {
      userSlots[i] = items[i]
      userSlots[`_src_${i}`] = sources[i]
    } else {
      userSlots[i] = ''
      delete userSlots[`_src_${i}`]
    }
  }
}

function slotClass(i) {
  if (!answered.value) {
    return userSlots[i] ? 'slot-filled' : ''
  }
  return userSlots[i]?.toLowerCase() === sentenceWords.value[i]?.toLowerCase() ? 'cell-correct' : 'cell-wrong'
}

// ========== Shared ==========
const allFilled = computed(() => {
  if (isSentence.value) {
    for (let i = 0; i < sentenceLen.value; i++) {
      if (!userSlots[i]) return false
    }
    return true
  }
  for (let i = 0; i < len.value; i++) {
    if (!userChars[i]) return false
  }
  return true
})

function speak() {
  const utterance = new SpeechSynthesisUtterance(answer.value)
  utterance.lang = 'en-US'
  utterance.rate = 0.85
  speechSynthesis.cancel()
  speechSynthesis.speak(utterance)
}

function submitAnswer() {
  if (!allFilled.value || answered.value) return
  answered.value = true
  if (isSentence.value) {
    const typed = Array.from({ length: sentenceLen.value }, (_, i) => userSlots[i] || '').join(' ')
    isCorrect.value = typed.toLowerCase() === props.question.sentence.toLowerCase()
  } else {
    const typed = Array.from({ length: len.value }, (_, i) => userChars[i] || '').join('')
    isCorrect.value = typed.toLowerCase() === word.value.toLowerCase()
  }
  if (isCorrect.value) playCorrect()
  else playWrong()
  emit('answer', isCorrect.value)
}

onMounted(() => {
  setTimeout(() => speak(), 300)
})
</script>

<style scoped>
.sp-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 24px;
  padding: 36px 32px;
  box-shadow: 0 8px 40px rgba(0, 0, 0, 0.2);
}

.question-label {
  font-size: 0.9rem;
  color: #a0aec0;
  margin-bottom: 8px;
  letter-spacing: 0.05em;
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

/* Letter cells (word mode) */
.letter-cells {
  display: flex;
  gap: 8px;
  margin-bottom: 20px;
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
  transition: border-color 0.2s, background 0.2s;
  text-transform: lowercase;
  cursor: pointer;
  user-select: none;
}

.letter-cell.cell-auto {
  background: #edf2f7;
  color: #a0aec0;
  border-color: #e2e8f0;
  cursor: default;
}

.letter-cell.cell-space {
  border: none;
  background: transparent;
  width: 16px;
  cursor: default;
}

.letter-cell.cell-filled {
  border-color: #764ba2;
  background: #f3e8ff;
}

/* Word slots (sentence mode) */
.word-slots {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
  justify-content: center;
}

.word-slot {
  min-width: 60px;
  height: 44px;
  padding: 0 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid #e2e8f0;
  border-radius: 10px;
  font-size: 1.1rem;
  font-weight: 700;
  color: #a0aec0;
  background: #fff;
  transition: border-color 0.2s, background 0.2s;
  cursor: pointer;
  user-select: none;
}

.word-slot.slot-filled {
  border-color: #764ba2;
  background: #f3e8ff;
  color: #2d3748;
}

/* Shared correct/wrong */
.cell-correct, .word-slot.cell-correct {
  background: #f0fff4;
  border-color: #38a169;
  color: #276749;
}

.cell-wrong, .word-slot.cell-wrong {
  background: #fff5f5;
  border-color: #e53e3e;
  color: #c53030;
}

/* Pick buttons */
.letter-picks {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
  flex-wrap: wrap;
  justify-content: center;
}

.pick-btn {
  width: 42px;
  height: 42px;
  border: 2px solid #cbd5e0;
  border-radius: 10px;
  background: #edf2f7;
  font-size: 1.2rem;
  font-weight: 700;
  font-family: monospace;
  color: #2d3748;
  cursor: pointer;
  transition: all 0.15s;
  text-transform: lowercase;
  user-select: none;
}

.pick-btn.word-pick-btn {
  width: auto;
  padding: 0 16px;
  font-family: inherit;
  text-transform: none;
}

.pick-btn:hover:not(:disabled) {
  border-color: #764ba2;
  background: #f3e8ff;
  transform: translateY(-2px);
}

.pick-btn:active:not(:disabled) {
  transform: scale(0.93);
}

.pick-btn.used {
  opacity: 0.25;
  cursor: default;
  transform: none;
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
