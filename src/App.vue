<template>
  <div class="app">
    <WordList v-if="view === 'list'" @start="startQuiz" ref="wordListRef" />
    <Quiz
      v-else-if="view === 'quiz'"
      :words="selectedWords"
      @finish="showResult"
      @back="view = 'list'"
    />
    <Result
      v-else-if="view === 'result'"
      :score="quizScore"
      :total="selectedWords.length * 2"
      @restart="startQuiz"
      @home="view = 'list'"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import WordList from './components/WordList.vue'
import Quiz from './components/Quiz.vue'
import Result from './components/Result.vue'
import { words } from './data/words.js'

const view = ref('list')
const selectedWords = ref([])
const quizScore = ref(0)
const lastEnabledIds = ref([])

function startQuiz(enabledIds) {
  const ids = enabledIds || lastEnabledIds.value
  lastEnabledIds.value = ids
  const enabled = words.filter(w => ids.includes(w.id))
  selectedWords.value = [...enabled].sort(() => Math.random() - 0.5)
  view.value = 'quiz'
}

function showResult(score) {
  quizScore.value = score
  view.value = 'result'
}
</script>

<style>
.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
</style>
