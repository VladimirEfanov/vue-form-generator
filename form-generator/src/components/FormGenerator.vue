<template>
  <form @submit.prevent="handleSubmit" class="form-generator">
    <div
        v-for="field in schema.fields"
        :key="field.model"
        class="form-field"
        :class="{ 'has-error': errors[field.model] }"
    >
      <label :for="field.model" v-if="field.type !== 'checkbox'">
        {{ field.label }}
        <span v-if="field.required" class="required">*</span>
      </label>

      <input
          v-if="['text', 'email', 'password'].includes(field.type)"
          :type="field.type"
          :id="field.model"
          v-model="localFormData[field.model]"
          @input="validateField(field)"
          :placeholder="field.placeholder || ''"
      />

      <select
          v-else-if="field.type === 'select'"
          :id="field.model"
          v-model="localFormData[field.model]"
          @change="validateField(field)"
      >
        <option value="" disabled>Выберите...</option>
        <option
            v-for="option in field.options"
            :key="option"
            :value="option"
        >
          {{ option }}
        </option>
      </select>

      <div v-else-if="field.type === 'checkbox'" class="checkbox-wrapper">
        <input
            type="checkbox"
            :id="field.model"
            v-model="localFormData[field.model]"
            @change="validateField(field)"
        />
        <label :for="field.model">
          {{ field.label }}
          <span v-if="field.required" class="required">*</span>
        </label>
      </div>

      <div v-if="errors[field.model]" class="error-message">
        {{ errors[field.model] }}
      </div>
    </div>

    <button type="submit" :disabled="!isValid">Отправить</button>
  </form>
</template>

<script setup>
import { reactive, watch, computed } from 'vue'

const props = defineProps({
  schema: {
    type: Object,
    required: true
  },
  modelValue: {
    type: Object,
    default: () => ({})
  }
})

const emit = defineEmits(['update:modelValue', 'submit'])

const localFormData = reactive({ ...props.modelValue })
const errors = reactive({})

const initFormData = () => {
  props.schema.fields.forEach(field => {
    if (localFormData[field.model] === undefined) {
      if (field.type === 'checkbox') {
        localFormData[field.model] = false
      } else if (field.type === 'select') {
        localFormData[field.model] = ''
      } else {
        localFormData[field.model] = ''
      }
    }
  })
}

const validateField = (field) => {
  const value = localFormData[field.model]
  const fieldErrors = []

  if (field.required) {
    if (field.type === 'checkbox') {
      if (!value) {
        fieldErrors.push('Необходимо подтверждение')
      }
    } else {
      if (!value || (typeof value === 'string' && !value.trim())) {
        fieldErrors.push('Поле обязательно для заполнения')
      }
    }
  }

  if (field.minLength && value && typeof value === 'string') {
    if (value.length < field.minLength) {
      fieldErrors.push(`Минимальная длина ${field.minLength} символов`)
    }
  }

  if (field.type === 'email' && value && typeof value === 'string') {
    const emailRegex = /^[^\s@]+@([^\s@.,]+\.)+[^\s@.,]{2,}$/
    if (!emailRegex.test(value)) {
      fieldErrors.push('Введите корректный email')
    }
  }

  if (fieldErrors.length > 0) {
    errors[field.model] = fieldErrors[0]
  } else {
    delete errors[field.model]
  }

  return fieldErrors.length === 0
}

const validateAll = () => {
  let isValid = true
  props.schema.fields.forEach(field => {
    if (!validateField(field)) isValid = false
  })
  return isValid
}

watch(
    localFormData,
    (newVal) => {
      emit('update:modelValue', { ...newVal })
    },
    { deep: true }
)

initFormData()

const isValid = computed(() => {
  validateAll()
  return Object.keys(errors).length === 0
})

const handleSubmit = () => {
  if (validateAll()) {
    emit('submit', { ...localFormData })
  }
}
</script>

<style scoped>
.form-generator {
  max-width: 500px;
  margin: 0 auto;
  padding: 20px;
}

.form-field {
  margin-bottom: 20px;
}

.form-field label {
  display: block;
  margin-bottom: 5px;
  font-weight: 500;
}

.required {
  color: #e53e3e;
  margin-left: 4px;
}

input, select {
  width: 100%;
  padding: 8px 12px;
  border: 1px solid #cbd5e0;
  border-radius: 6px;
  font-size: 14px;
}

input:focus, select:focus {
  outline: none;
  border-color: #4299e1;
}

.checkbox-wrapper {
  display: flex;
  align-items: center;
  gap: 8px;
}

.checkbox-wrapper input {
  width: auto;
}

.has-error input,
.has-error select {
  border-color: #e53e3e;
}

.error-message {
  color: #e53e3e;
  font-size: 12px;
  margin-top: 4px;
}

button {
  width: 100%;
  background-color: #4299e1;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 6px;
  font-size: 16px;
  cursor: pointer;
}

button:hover:not(:disabled) {
  background-color: #3182ce;
}

button:disabled {
  background-color: #a0aec0;
  cursor: not-allowed;
}
</style>