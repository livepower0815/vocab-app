<template>
  <div class="page">
    <div class="result-card">
      <div class="trophy">{{ emoji }}</div>
      <h2>測驗結束！</h2>
      <div class="score-display">
        <span class="score-num">{{ score }}</span>
        <span class="score-divider">/</span>
        <span class="score-total">{{ total }}</span>
      </div>
      <div class="score-percent">{{ percent }}%</div>
      <div class="grade-label" :class="gradeClass">{{ gradeText }}</div>

      <div class="actions">
        <button class="btn-restart" @click="$emit('restart')">再來一次</button>
        <button class="btn-home" @click="$emit('home')">回單字表</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  score: Number,
  total: Number,
})

defineEmits(['restart', 'home'])

const percent = computed(() => Math.round((props.score / props.total) * 100))

const emoji = computed(() => {
  if (percent.value >= 90) return '🏆'
  if (percent.value >= 70) return '🎉'
  if (percent.value >= 50) return '💪'
  return '📖'
})

const gradeText = computed(() => {
  if (percent.value >= 90) return '太棒了！'
  if (percent.value >= 70) return '表現良好！'
  if (percent.value >= 50) return '繼續加油！'
  return '需要多練習'
})

const gradeClass = computed(() => {
  if (percent.value >= 90) return 'grade-s'
  if (percent.value >= 70) return 'grade-a'
  if (percent.value >= 50) return 'grade-b'
  return 'grade-c'
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.result-card {
  background: rgba(255,255,255,0.95);
  border-radius: 28px;
  padding: 52px 48px;
  text-align: center;
  box-shadow: 0 8px 50px rgba(0,0,0,0.25);
  min-width: 320px;
}

.trophy {
  font-size: 4.5rem;
  margin-bottom: 16px;
}

h2 {
  font-size: 1.8rem;
  color: #2d3748;
  margin-bottom: 28px;
}

.score-display {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 8px;
  margin-bottom: 8px;
}

.score-num {
  font-size: 4rem;
  font-weight: 800;
  color: #764ba2;
}

.score-divider {
  font-size: 2rem;
  color: #a0aec0;
}

.score-total {
  font-size: 2.5rem;
  font-weight: 600;
  color: #718096;
}

.score-percent {
  font-size: 1.4rem;
  color: #a0aec0;
  margin-bottom: 16px;
}

.grade-label {
  display: inline-block;
  padding: 6px 24px;
  border-radius: 20px;
  font-weight: 700;
  font-size: 1rem;
  margin-bottom: 40px;
}

.grade-s { background: #fefcbf; color: #744210; }
.grade-a { background: #c6f6d5; color: #276749; }
.grade-b { background: #bee3f8; color: #2a69ac; }
.grade-c { background: #fed7d7; color: #c53030; }

.actions {
  display: flex;
  gap: 14px;
  justify-content: center;
}

.btn-restart {
  background: #764ba2;
  color: #fff;
  border: none;
  padding: 14px 32px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-restart:hover {
  background: #553c9a;
}

.btn-home {
  background: #edf2f7;
  color: #4a5568;
  border: none;
  padding: 14px 32px;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.btn-home:hover {
  background: #e2e8f0;
}
</style>
