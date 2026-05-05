<script setup>
import { computed } from 'vue'

const props = defineProps({
  paket: {
    type: Object,
    required: true,
  },
  isValid: {
    type: Boolean,
    default: false,
  },
})

const formatRupiah = (number) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(number || 0)
}
</script>

<template>
  <div style="display: flex; flex-direction: column; gap: 16px;">
    <!-- Order Summary Card -->
    <div style="background: white; border: 1px solid #e5e7eb; border-radius: 16px; overflow: hidden; box-shadow: 0 4px 16px rgba(0,0,0,0.08);">
      <!-- Header -->
      <div style="background: #1a3a2e; color: white; padding: 16px 24px; font-weight: 700; font-size: 1rem;">
        Ringkasan Pesanan
      </div>

      <!-- Body -->
      <div style="padding: 24px;">
        <!-- Package Name & Badge -->
        <div style="display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 12px;">
          <div>
            <h3 style="font-size: 1.3rem; font-weight: 800; color: #111827;">{{ paket.nama }}</h3>
            <p style="font-size: 0.85rem; color: #6b7280; margin-top: 8px;">Durasi: <span style="font-weight: 600;">{{ paket.durasi }}</span></p>
          </div>
          <span
            v-if="paket.badge"
            style="background: #f97316; color: white; font-size: 0.7rem; font-weight: 700; padding: 4px 10px; border-radius: 999px;"
          >
            {{ paket.badge }}
          </span>
        </div>

        <!-- Divider -->
        <div style="border: none; border-top: 1px dashed #e5e7eb; margin: 16px 0;"></div>

        <!-- Features List -->
        <ul style="display: flex; flex-direction: column; gap: 10px; margin-bottom: 16px;">
          <li
            v-for="(fitur, index) in paket.fitur"
            :key="index"
            style="display: flex; align-items: center; gap: 10px; font-size: 0.9rem; color: #374151;"
          >
            <div style="width: 18px; height: 18px; background: #22c55e; border-radius: 4px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
              <span style="color: white; font-size: 0.75rem; font-weight: 700;">✓</span>
            </div>
            <span>{{ fitur }}</span>
          </li>
          <li
            v-if="!paket.fitur || paket.fitur.length === 0"
            style="display: flex; align-items: center; gap: 10px; font-size: 0.9rem; color: #374151;"
          >
            <div style="width: 18px; height: 18px; background: #22c55e; border-radius: 4px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
              <span style="color: white; font-size: 0.75rem; font-weight: 700;">✓</span>
            </div>
            <span>Akses semua fitur premium</span>
          </li>
          <li
            v-if="!paket.fitur || paket.fitur.length === 0"
            style="display: flex; align-items: center; gap: 10px; font-size: 0.9rem; color: #374151;"
          >
            <div style="width: 18px; height: 18px; background: #22c55e; border-radius: 4px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
              <span style="color: white; font-size: 0.75rem; font-weight: 700;">✓</span>
            </div>
            <span>Konsultasi 1-on-1 Prioritas</span>
          </li>
          <li
            v-if="!paket.fitur || paket.fitur.length === 0"
            style="display: flex; align-items: center; gap: 10px; font-size: 0.9rem; color: #374151;"
          >
            <div style="width: 18px; height: 18px; background: #22c55e; border-radius: 4px; display: flex; align-items: center; justify-content: center; flex-shrink: 0;">
              <span style="color: white; font-size: 0.75rem; font-weight: 700;">✓</span>
            </div>
            <span>Update konten mingguan</span>
          </li>
        </ul>

        <!-- Divider -->
        <div style="border: none; border-top: 1px dashed #e5e7eb; margin: 16px 0;"></div>

        <!-- Total Pembayaran -->
        <div style="display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 24px;">
          <span style="font-size: 0.9rem; color: #6b7280;">Total Pembayaran</span>
          <span style="font-size: 1.6rem; font-weight: 800; color: #111827;">{{ formatRupiah(paket.harga) }}</span>
        </div>

        <!-- Payment Button -->
        <button
          style="width: 100%; height: 52px; border-radius: 12px; font-size: 1rem; font-weight: 700; border: none; cursor: pointer; transition: all 0.2s ease; display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 4px; font-family: 'Inter', sans-serif;"
          :style="{
            'background': isValid ? 'linear-gradient(135deg, #1a4a3a, #16a34a)' : '#e5e7eb',
            'color': isValid ? 'white' : '#9ca3af',
            'box-shadow': isValid ? '0 4px 12px rgba(22, 163, 74, 0.3)' : 'none',
            'opacity': isValid ? '1' : '1'
          }"
          @mouseover="$event.target.style.opacity = isValid ? '0.9' : '1'; $event.target.style.transform = isValid ? 'translateY(-1px)' : 'none'"
          @mouseout="$event.target.style.opacity = '1'; $event.target.style.transform = 'none'"
          :disabled="!isValid"
        >
          <span>Bayar Sekarang</span>
          <span style="font-size: 0.75rem; font-weight: 400; opacity: 0.8;">Akses aktif setelah konfirmasi</span>
        </button>
      </div>
    </div>

    <!-- Info Badges -->
    <div style="display: flex; flex-direction: column; gap: 8px;">
      <!-- Lock Badge -->
      <div style="border: 1px solid #e5e7eb; border-radius: 10px; padding: 12px 16px; display: flex; align-items: center; gap: 12px; transition: all 0.2s ease;" @mouseover="$event.currentTarget.style.boxShadow = '0 2px 8px rgba(0,0,0,0.06)'" @mouseout="$event.currentTarget.style.boxShadow = 'none'">
        <svg style="width: 20px; height: 20px; color: #6b7280; flex-shrink: 0;" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z" clip-rule="evenodd" />
        </svg>
        <span style="font-size: 0.85rem; font-weight: 500; color: #374151;">Pembayaran Terenkripsi 256-bit</span>
      </div>

      <!-- Lightning Badge -->
      <div style="border: 1px solid #e5e7eb; border-radius: 10px; padding: 12px 16px; display: flex; align-items: center; gap: 12px; transition: all 0.2s ease;" @mouseover="$event.currentTarget.style.boxShadow = '0 2px 8px rgba(0,0,0,0.06)'" @mouseout="$event.currentTarget.style.boxShadow = 'none'">
        <svg style="width: 20px; height: 20px; color: #f59e0b; flex-shrink: 0;" fill="currentColor" viewBox="0 0 20 20">
          <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd" />
        </svg>
        <span style="font-size: 0.85rem; font-weight: 500; color: #374151;">Aktivasi Otomatis Real-time</span>
      </div>

      <!-- Headset Badge -->
      <div style="border: 1px solid #e5e7eb; border-radius: 10px; padding: 12px 16px; display: flex; align-items: center; gap: 12px; transition: all 0.2s ease;" @mouseover="$event.currentTarget.style.boxShadow = '0 2px 8px rgba(0,0,0,0.06)'" @mouseout="$event.currentTarget.style.boxShadow = 'none'">
        <svg style="width: 20px; height: 20px; color: #3b82f6; flex-shrink: 0;" fill="currentColor" viewBox="0 0 20 20">
          <path d="M2 11a1 1 0 011-1h2a1 1 0 011 1v5a1 1 0 01-1 1H3a1 1 0 01-1-1v-5zM8 7a1 1 0 011-1h2a1 1 0 011 1v9a1 1 0 01-1 1H9a1 1 0 01-1-1V7zM14 4a1 1 0 011-1h2a1 1 0 011 1v12a1 1 0 01-1 1h-2a1 1 0 01-1-1V4z" />
        </svg>
        <span style="font-size: 0.85rem; font-weight: 500; color: #374151;">Dukungan Customer Support 24/7</span>
      </div>
    </div>

    <!-- Promo Banner -->
    <div style="background: linear-gradient(135deg, #064e3b, #065f46); border-radius: 12px; padding: 20px; color: white; position: relative; overflow: hidden;">
      <!-- Background decoration -->
      <div style="position: absolute; width: 160px; height: 160px; background: rgba(255,255,255,0.1); border-radius: 50%; right: -32px; top: -32px; filter: blur(40px);"></div>
      
      <!-- Content -->
      <div style="position: relative; z-index: 10;">
        <p style="font-size: 0.7rem; font-weight: 700; color: #86efac; letter-spacing: 1.5px; text-transform: uppercase; margin-bottom: 4px;">
          🎉 Promo Terbatas
        </p>
        <p style="font-size: 1.1rem; font-weight: 800; color: white;">Diskon 20% khusus pengguna baru</p>
      </div>
    </div>
  </div>
</template>
