<template>
  <div id="app">
    <h1>Генератор форм</h1>
    <p class="subtitle">Компонент на Vue 3</p>

    <FormGenerator
        :schema="formSchema"
        v-model="formData"
        @submit="onSubmit"
    />

    <div class="live-data">
      <h3>Реактивные данные (v-model)</h3>
      <pre>{{ JSON.stringify(formData, null, 2) }}</pre>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import FormGenerator from './components/FormGenerator.vue'

const formSchema = {
  fields: [
    { type: "text", label: "Имя", model: "name", required: true },
    { type: "email", label: "Email", model: "email", required: true },
    { type: "password", label: "Пароль", model: "password", required: true, minLength: 6 },
    { type: "select", label: "Роль", model: "role", options: ["Админ", "Пользователь"], required: true },
    { type: "checkbox", label: "Согласен с условиями", model: "terms", required: true }
  ]
}

const formData = ref({})

const onSubmit = (data) => {
  console.log('Отправка формы:', data)
  alert('Форма отправлена! Смотрите консоль (F12)')
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background: #667eea;
  min-height: 100vh;
  padding: 40px 20px;
}

#app {
  max-width: 700px;
  margin: 0 auto;
}

h1 {
  text-align: center;
  color: white;
  margin-bottom: 8px;
}

.subtitle {
  text-align: center;
  color: rgba(255,255,255,0.8);
  margin-bottom: 32px;
  font-size: 14px;
}

.live-data {
  margin-top: 32px;
  background: white;
  border-radius: 16px;
  padding: 20px;
}

.live-data h3 {
  margin-bottom: 12px;
  color: #1a1a2e;
}

.live-data pre {
  background: #1e1e2e;
  color: #50fa7b;
  padding: 16px;
  border-radius: 12px;
  overflow-x: auto;
  font-size: 13px;
}
</style>