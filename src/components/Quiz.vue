<template>
  <div class="page">
    <div class="container">
      <div class="quiz-header">
        <button class="btn-back" @click="$emit('back')">← 返回</button>
        <div class="progress-info">
          <span class="question-count">第 {{ currentIndex + 1 }} / {{ totalQuestions }} 題</span>
          <span class="score-info">得分: {{ score }}</span>
        </div>
      </div>

      <div class="progress-bar">
        <div class="progress-fill" :style="{ width: progressPercent + '%' }"></div>
      </div>

      <div class="type-badge" :class="currentQuestion.type">
        {{ currentQuestion.type === 'multiple' ? '選擇題' : '拼字題' }}
      </div>

      <MultipleChoice
        v-if="currentQuestion.type === 'multiple'"
        :key="currentIndex"
        :question="currentQuestion"
        :all-words="words"
        @answer="handleAnswer"
      />
      <Spelling
        v-else
        :key="currentIndex"
        :question="currentQuestion"
        @answer="handleAnswer"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import MultipleChoice from './MultipleChoice.vue'
import Spelling from './Spelling.vue'

const props = defineProps({
  words: Array,
})

const emit = defineEmits(['finish', 'back'])

const currentIndex = ref(0)
const score = ref(0)

// Each word appears twice: once as multiple choice, once as spelling
const questions = [
  ...props.words.map(word => ({ ...word, type: 'multiple' })),
  ...props.words.map(word => ({ ...word, type: 'spelling' })),
].sort(() => Math.random() - 0.5)

const totalQuestions = questions.length

const currentQuestion = computed(() => questions[currentIndex.value])
const progressPercent = computed(() => (currentIndex.value / totalQuestions) * 100)

function handleAnswer(correct) {
  if (correct) score.value++

  setTimeout(() => {
    if (currentIndex.value + 1 >= totalQuestions) {
      emit('finish', score.value)
    } else {
      currentIndex.value++
    }
  }, 1200)
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 30px 20px;
}

.container {
  max-width: 640px;
  margin: 0 auto;
}

.quiz-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.btn-back {
  background: rgba(255,255,255,0.2);
  color: #fff;
  border: 1px solid rgba(255,255,255,0.3);
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.2s;
}

.btn-back:hover {
  background: rgba(255,255,255,0.3);
}

.progress-info {
  display: flex;
  gap: 16px;
  color: rgba(255,255,255,0.9);
  font-size: 0.9rem;
}

.score-info {
  font-weight: 700;
  color: #fff;
}

.progress-bar {
  height: 6px;
  background: rgba(255,255,255,0.25);
  border-radius: 3px;
  margin-bottom: 28px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #fff;
  border-radius: 3px;
  transition: width 0.4s ease;
}

.type-badge {
  display: inline-block;
  padding: 4px 16px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: 600;
  margin-bottom: 20px;
}

.type-badge.multiple {
  background: rgba(99, 179, 237, 0.3);
  color: #bee3f8;
  border: 1px solid rgba(99, 179, 237, 0.4);
}

.type-badge.spelling {
  background: rgba(154, 230, 180, 0.3);
  color: #c6f6d5;
  border: 1px solid rgba(154, 230, 180, 0.4);
}
</style>
