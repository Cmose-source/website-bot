<template>
  <div style="background: #ffffff; border: 1px solid #e5e7eb; border-radius: 16px; box-shadow: 0 2px 8px rgba(0,0,0,0.06); padding: 28px;">
    <!-- Header -->
    <div style="display: flex; align-items: flex-start; gap: 12px; margin-bottom: 20px;">
      <div style="width: 40px; height: 40px; background: #f0fdf4; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 1.25rem; flex-shrink: 0;">
        👤
      </div>
      <div>
        <h2 style="font-size: 1.1rem; font-weight: 700; color: #111827;">Informasi Pembeli</h2>
      </div>
    </div>

    <div style="display: flex; flex-direction: column; gap: 20px;">
      <!-- Nama Lengkap -->
      <div>
        <label style="display: block; font-size: 0.85rem; font-weight: 600; color: #374151; margin-bottom: 6px;">
          Nama Lengkap <span style="color: #ef4444;">*</span>
        </label>
        <input
          v-model="formData.fullName"
          type="text"
          placeholder="Contoh: John Doe"
          style="width: 100%; height: 48px; border: 1.5px solid #e5e7eb; border-radius: 10px; font-size: 0.95rem; padding: 0 16px; font-family: 'Inter', sans-serif; transition: all 0.2s ease; outline: none;"
          :style="{
            'border-color': formData.fullName ? '#22c55e' : '#e5e7eb',
            'box-shadow': formData.fullName ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'
          }"
          @focus="$event.target.style.borderColor = '#22c55e'; $event.target.style.boxShadow = '0 0 0 3px rgba(34, 197, 94, 0.15)'"
          @blur="$event.target.style.borderColor = formData.fullName ? '#22c55e' : '#e5e7eb'; $event.target.style.boxShadow = formData.fullName ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'"
        />
      </div>

      <!-- WhatsApp dan Email -->
      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 20px;">
        <!-- WhatsApp -->
        <div>
          <label style="display: block; font-size: 0.85rem; font-weight: 600; color: #374151; margin-bottom: 6px;">
            WhatsApp <span style="color: #ef4444;">*</span>
          </label>
          <div style="display: flex; gap: 0;">
            <span style="display: flex; align-items: center; padding: 0 16px; border: 1.5px solid #e5e7eb; border-right: none; background: #f3f4f6; color: #6b7280; font-size: 0.95rem; font-weight: 600; border-radius: 10px 0 0 10px;">
              +62
            </span>
            <input
              v-model="formData.whatsapp"
              type="text"
              placeholder="81234567890"
              style="flex: 1; height: 48px; border: 1.5px solid #e5e7eb; border-radius: 0 10px 10px 0; font-size: 0.95rem; padding: 0 16px; font-family: 'Inter', sans-serif; transition: all 0.2s ease; outline: none;"
              :style="{
                'border-color': isWAValid === true ? '#22c55e' : isWAValid === false ? '#ef4444' : '#e5e7eb',
                'box-shadow': isWAValid === true ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'
              }"
              @focus="handleFocus"
              @blur="handleBlur"
            />
          </div>
          <p v-if="isWAValid === false" style="font-size: 0.75rem; color: #ef4444; margin-top: 6px;">Minimal 9 digit angka</p>
        </div>

        <!-- Email -->
        <div>
          <label style="display: block; font-size: 0.85rem; font-weight: 600; color: #374151; margin-bottom: 6px;">
            Email <span style="color: #ef4444;">*</span>
          </label>
          <input
            v-model="formData.email"
            type="email"
            placeholder="email@example.com"
            style="width: 100%; height: 48px; border: 1.5px solid #e5e7eb; border-radius: 10px; font-size: 0.95rem; padding: 0 16px; font-family: 'Inter', sans-serif; transition: all 0.2s ease; outline: none;"
            :style="{
              'border-color': isEmailValid === true ? '#22c55e' : isEmailValid === false ? '#ef4444' : '#e5e7eb',
              'box-shadow': isEmailValid === true ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'
            }"
            @focus="$event.target.style.borderColor = '#22c55e'; $event.target.style.boxShadow = '0 0 0 3px rgba(34, 197, 94, 0.15)'"
            @blur="$event.target.style.borderColor = isEmailValid === true ? '#22c55e' : isEmailValid === false ? '#ef4444' : '#e5e7eb'; $event.target.style.boxShadow = isEmailValid === true ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'"
          />
          <p v-if="isEmailValid === false" style="font-size: 0.75rem; color: #ef4444; margin-top: 6px;">Email tidak valid</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  modelValue: {
    type: Object,
    required: true,
  },
})

const emit = defineEmits(['update:modelValue'])

const formData = computed({
  get: () => props.modelValue,
  set: (val) => emit('update:modelValue', val),
})

const isEmailValid = computed(() => {
  const v = formData.value.email
  if (!v) return null
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v)
})

const isWAValid = computed(() => {
  const v = formData.value.whatsapp
  if (!v) return null
  return v.trim().length >= 9 && /^\d+$/.test(v)
})

const handleFocus = (e) => {
  e.target.style.borderColor = '#22c55e'
  e.target.style.boxShadow = '0 0 0 3px rgba(34, 197, 94, 0.15)'
}

const handleBlur = (e) => {
  e.target.style.borderColor = isWAValid.value === true ? '#22c55e' : isWAValid.value === false ? '#ef4444' : '#e5e7eb'
  e.target.style.boxShadow = isWAValid.value === true ? '0 0 0 3px rgba(34, 197, 94, 0.15)' : 'none'
}
</script>
