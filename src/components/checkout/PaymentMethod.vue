<script setup>
import { ref } from 'vue'

const activeTab = ref('bank')
const isCopied = ref(false)

const copyToClipboard = () => {
  navigator.clipboard.writeText('8831092244')
  isCopied.value = true
  setTimeout(() => {
    isCopied.value = false
  }, 2000)
}

const ewallets = [
  { id: 'gopay', name: 'GoPay', color: '#1f3a93' },
  { id: 'ovo', name: 'OVO', color: '#8b1e8b' },
  { id: 'dana', name: 'DANA', color: '#004aad' },
  { id: 'shopeepay', name: 'ShopeePay', color: '#ee3723' },
]
const selectedEwallet = ref('')
</script>

<template>
  <div style="background: #ffffff; border: 1px solid #e5e7eb; border-radius: 16px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.06);">
    <div style="padding: 28px; padding-bottom: 0;">
      <!-- Header -->
      <div style="display: flex; align-items: flex-start; gap: 12px; margin-bottom: 20px;">
        <div style="width: 40px; height: 40px; background: #f0fdf4; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 1.25rem; flex-shrink: 0;">
          💳
        </div>
        <div>
          <h2 style="font-size: 1.1rem; font-weight: 700; color: #111827;">Metode Pembayaran</h2>
        </div>
      </div>

      <!-- PILL TABS -->
      <div style="background: #f3f4f6; display: inline-flex; border-radius: 10px; padding: 4px; gap: 0px; margin-bottom: 24px;">
        <button
          @click="activeTab = 'bank'"
          style="padding: 8px 20px; font-size: 0.9rem; font-weight: 600; border-radius: 8px; border: none; cursor: pointer; transition: all 0.2s ease; font-family: 'Inter', sans-serif;"
          :style="{
            'background-color': activeTab === 'bank' ? '#ffffff' : 'transparent',
            'color': activeTab === 'bank' ? '#16a34a' : '#6b7280',
            'box-shadow': activeTab === 'bank' ? '0 1px 3px rgba(0,0,0,0.1)' : 'none'
          }"
        >
          Transfer Bank
        </button>
        <button
          @click="activeTab = 'qris'"
          style="padding: 8px 20px; font-size: 0.9rem; font-weight: 600; border-radius: 8px; border: none; cursor: pointer; transition: all 0.2s ease; font-family: 'Inter', sans-serif;"
          :style="{
            'background-color': activeTab === 'qris' ? '#ffffff' : 'transparent',
            'color': activeTab === 'qris' ? '#16a34a' : '#6b7280',
            'box-shadow': activeTab === 'qris' ? '0 1px 3px rgba(0,0,0,0.1)' : 'none'
          }"
        >
          QRIS
        </button>
        <button
          @click="activeTab = 'ewallet'"
          style="padding: 8px 20px; font-size: 0.9rem; font-weight: 600; border-radius: 8px; border: none; cursor: pointer; transition: all 0.2s ease; font-family: 'Inter', sans-serif;"
          :style="{
            'background-color': activeTab === 'ewallet' ? '#ffffff' : 'transparent',
            'color': activeTab === 'ewallet' ? '#16a34a' : '#6b7280',
            'box-shadow': activeTab === 'ewallet' ? '0 1px 3px rgba(0,0,0,0.1)' : 'none'
          }"
        >
          E-Wallet
        </button>
      </div>
    </div>

    <div style="padding: 28px; padding-top: 24px;">
      <!-- TAB: Bank -->
      <transition name="fade" mode="out-in">
        <div v-if="activeTab === 'bank'" key="bank" style="display: flex; flex-direction: column; gap: 20px;">
          <!-- BCA Card -->
          <div style="background: #f9fafb; border: 1px solid #e5e7eb; border-radius: 12px; padding: 16px 20px; display: flex; justify-content: space-between; align-items: center;">
            <div style="display: flex; align-items: center; gap: 16px; flex: 1;">
              <!-- BCA Logo -->
              <div style="width: 48px; height: 28px; background: #1a56db; border-radius: 6px; display: flex; align-items: center; justify-content: center; font-size: 0.75rem; font-weight: 700; color: white; flex-shrink: 0;">
                BCA
              </div>
              <!-- Account Info -->
              <div>
                <p style="font-size: 0.85rem; color: #6b7280; margin-bottom: 4px;">Nomor Rekening</p>
                <p style="font-size: 1.3rem; font-weight: 700; color: #111827; letter-spacing: 2px;">8831 0922 44</p>
              </div>
            </div>
            <!-- Copy Button -->
            <button
              @click="copyToClipboard"
              style="border: 1.5px solid #22c55e; color: #16a34a; background: white; border-radius: 8px; padding: 8px 16px; font-weight: 600; font-size: 0.9rem; cursor: pointer; transition: all 0.2s ease; display: flex; align-items: center; gap: 6px; font-family: 'Inter', sans-serif; white-space: nowrap; flex-shrink: 0;"
              :style="{
                'background-color': isCopied ? '#f0fdf4' : 'white',
                'border-color': isCopied ? '#22c55e' : '#22c55e'
              }"
            >
              <span v-if="isCopied">✓ Tersalin!</span>
              <span v-else>📋 Salin</span>
            </button>
          </div>

          <!-- Instruction Card -->
          <div style="background: #f0fdf4; border: 1px solid #bbf7d0; border-left: 4px solid #22c55e; border-radius: 10px; padding: 16px 20px;">
            <h4 style="font-weight: 700; color: #16a34a; display: flex; align-items: center; gap: 8px; margin-bottom: 12px; font-size: 0.95rem;">
              <svg style="width: 18px; height: 18px; color: #3b82f6; flex-shrink: 0;" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd" />
              </svg>
              Instruksi Transfer
            </h4>
            <ul style="display: flex; flex-direction: column; gap: 8px;">
              <li style="font-size: 0.9rem; line-height: 1.7; color: #374151; display: flex; gap: 8px; align-items: flex-start;">
                <span style="color: #22c55e; font-weight: 700; flex-shrink: 0;">•</span>
                <span>Masukkan nominal yang tertera hingga 3 digit terakhir.</span>
              </li>
              <li style="font-size: 0.9rem; line-height: 1.7; color: #374151; display: flex; gap: 8px; align-items: flex-start;">
                <span style="color: #22c55e; font-weight: 700; flex-shrink: 0;">•</span>
                <span>Pastikan nama pengirim sesuai dengan identitas pembeli.</span>
              </li>
              <li style="font-size: 0.9rem; line-height: 1.7; color: #374151; display: flex; gap: 8px; align-items: flex-start;">
                <span style="color: #22c55e; font-weight: 700; flex-shrink: 0;">•</span>
                <span>Simpan bukti transfer hingga akses otomatis aktif.</span>
              </li>
            </ul>
          </div>
        </div>

        <!-- TAB: QRIS -->
        <div v-else-if="activeTab === 'qris'" key="qris" style="display: flex; flex-direction: column; align-items: center; padding: 32px 0;">
          <div style="width: 224px; height: 224px; background: #f3f4f6; border: 2px dashed #d1d5db; border-radius: 16px; display: flex; align-items: center; justify-content: center; margin-bottom: 24px;">
            <span style="color: #9ca3af; font-weight: 500;">QR Code Placeholder</span>
          </div>
          <p style="color: #6b7280; font-size: 1rem; margin-bottom: 8px; text-align: center; font-weight: 500;">
            Scan QR Code dengan aplikasi e-wallet Anda
          </p>
          <p style="color: #9ca3af; font-size: 0.9rem; text-align: center; max-width: 280px;">
            Proses pembayaran akan dikonfirmasi secara otomatis
          </p>
        </div>

        <!-- TAB: E-Wallet -->
        <div v-else-if="activeTab === 'ewallet'" key="ewallet" style="display: grid; grid-template-columns: 1fr 1fr; gap: 16px;">
          <button
            v-for="ewallet in ewallets"
            :key="ewallet.id"
            @click="selectedEwallet = ewallet.id"
            style="display: flex; align-items: center; gap: 12px; padding: 16px; border: 2px solid #e5e7eb; border-radius: 12px; transition: all 0.2s ease; font-weight: 600; color: #6b7280; background: white; cursor: pointer; font-family: 'Inter', sans-serif;"
            :style="{
              'border-color': selectedEwallet === ewallet.id ? '#22c55e' : '#e5e7eb',
              'background-color': selectedEwallet === ewallet.id ? '#f0fdf4' : 'white',
              'color': selectedEwallet === ewallet.id ? '#16a34a' : '#6b7280'
            }"
          >
            <div style="width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 0.7rem; font-weight: 700; color: white; flex-shrink: 0;" :style="{ 'background-color': ewallet.color }">
              {{ ewallet.name.charAt(0) }}
            </div>
            <span>{{ ewallet.name }}</span>
          </button>
        </div>
      </transition>
    </div>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
