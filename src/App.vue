<template>
  <div class="app">
    <GroupList v-if="view === 'groups'" @select="selectGroup" />
    <WordList
      v-else-if="view === 'list'"
      :groupId="activeGroupId"
      @start="startQuiz"
      @learn="startLearn"
      @back="view = 'groups'"
    />
    <Quiz
      v-else-if="view === 'quiz'"
      :words="selectedWords"
      @finish="showResult"
      @back="view = 'list'"
    />
    <Learn
      v-else-if="view === 'learn'"
      :words="selectedWords"
      @back="view = 'list'"
    />
    <Result
      v-else-if="view === 'result'"
      :score="quizScore"
      :total="selectedWords.length"
      @restart="startQuiz"
      @home="view = 'list'"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import GroupList from './components/GroupList.vue'
import WordList from './components/WordList.vue'
import Learn from './components/Learn.vue'
import Quiz from './components/Quiz.vue'
import Result from './components/Result.vue'
import { words } from './data/words.js'

const view = ref('groups')
const activeGroupId = ref(null)
const selectedWords = ref([])
const quizScore = ref(0)
const lastEnabledIds = ref([])

function selectGroup(groupId) {
  activeGroupId.value = groupId
  view.value = 'list'
}

function startLearn(enabledIds) {
  const ids = enabledIds || lastEnabledIds.value
  lastEnabledIds.value = ids
  selectedWords.value = words.filter(w => ids.includes(w.id))
  view.value = 'learn'
}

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
