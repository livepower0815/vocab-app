<template>
  <div class="page">
    <div class="container">
      <div class="header">
        <h1>英文單字學習</h1>
        <p class="subtitle">共 {{ words.length }} 個單字，開始測驗隨機抽取 10 題</p>
        <button class="btn-start" @click="$emit('start')">開始測驗</button>
      </div>

      <div class="word-grid">
        <div v-for="word in words" :key="word.id" class="word-card">
          <div class="word-en">{{ word.word }}</div>
          <div class="word-zh">{{ word.meaning }}</div>
          <div class="word-example">{{ word.example }}</div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { words } from '../data/words.js'

defineEmits(['start'])
</script>

<style scoped>
.page {
  min-height: 100vh;
  padding: 40px 20px;
}

.container {
  max-width: 900px;
  margin: 0 auto;
}

.header {
  text-align: center;
  margin-bottom: 40px;
}

h1 {
  font-size: 2.4rem;
  color: #fff;
  font-weight: 700;
  margin-bottom: 8px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

.subtitle {
  color: rgba(255, 255, 255, 0.85);
  font-size: 1rem;
  margin-bottom: 24px;
}

.btn-start {
  background: #fff;
  color: #764ba2;
  border: none;
  padding: 14px 48px;
  border-radius: 50px;
  font-size: 1.1rem;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  transition: transform 0.2s, box-shadow 0.2s;
}

.btn-start:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(0,0,0,0.25);
}

.word-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: 16px;
}

.word-card {
  background: rgba(255, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.25);
  border-radius: 16px;
  padding: 20px;
  transition: transform 0.2s, background 0.2s;
}

.word-card:hover {
  transform: translateY(-3px);
  background: rgba(255, 255, 255, 0.22);
}

.word-en {
  font-size: 1.25rem;
  font-weight: 700;
  color: #fff;
  margin-bottom: 4px;
}

.word-zh {
  font-size: 1rem;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 8px;
}

.word-example {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.65);
  font-style: italic;
  line-height: 1.4;
}
</style>
