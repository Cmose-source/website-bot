<script setup>
import { ref, onMounted, computed } from 'vue'
import BuyerForm from '../components/checkout/BuyerForm.vue'
import PaymentMethod from '../components/checkout/PaymentMethod.vue'
import OrderSummary from '../components/checkout/OrderSummary.vue'

const paket = ref({
  nama: 'Paket Default',
  durasi: '0 Hari',
  harga: 0,
  badge: '',
  fitur: [],
})

const buyerData = ref({
  fullName: '',
  whatsapp: '',
  email: '',
})

const isBuyerValid = computed(() => {
  const { fullName, whatsapp, email } = buyerData.value
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  return fullName.trim() !== '' && whatsapp.trim().length >= 9 && emailRegex.test(email)
})

onMounted(() => {
  const storedData = localStorage.getItem('selectedPaket')
  if (storedData) {
    try {
      paket.value = JSON.parse(storedData)
    } catch (e) {
      console.error('Failed to parse selected paket')
    }
  }
})
</script>

<template>
  <div class="min-h-screen bg-[#f8f9fa] text-[#111827]">
    <!-- NAVBAR -->
    <nav class="sticky top-0 z-50 bg-white shadow-sm" style="height: 60px; box-shadow: 0 1px 3px rgba(0,0,0,0.1)">
      <div class="max-w-[1100px] mx-auto px-6 h-full flex justify-between items-center">
        <div class="font-black text-xl text-[#1a4a3a]">SICOMP</div>
        <div class="flex items-center gap-2 border border-[#e5e7eb] rounded-full px-4 py-2 text-sm text-[#374151]" style="background-color: #ffffff;">
          <svg
            xmlns="http://www.w3.org/2000/svg"
            class="w-5 h-5 text-[#22c55e] flex-shrink-0"
            viewBox="0 0 20 20"
            fill="currentColor"
          >
            <path
              fill-rule="evenodd"
              d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z"
              clip-rule="evenodd"
            />
          </svg>
          <span class="font-medium">Pembelian Aman & Terenkripsi</span>
        </div>
      </div>
    </nav>

    <!-- PROGRESS BAR -->
    <div class="w-full h-[4px] bg-[#e5e7eb]" style="background-color: #e5e7eb;">
      <div
        class="h-[4px] w-[40%] transition-all duration-500"
        style="background: linear-gradient(90deg, #22c55e, #16a34a);"
      ></div>
    </div>

    <!-- MAIN CONTENT -->
    <main class="max-w-[1100px] mx-auto px-6 py-12 lg:py-16">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6" style="gap: 24px;">
        <!-- KOLOM KANAN - Mobile: Tampil pertama (Ringkasan Pesanan) -->
        <div class="lg:col-span-5 order-first lg:order-last">
          <div class="sticky" style="top: 80px;">
            <OrderSummary :paket="paket" :isValid="isBuyerValid" />
          </div>
        </div>

        <!-- KOLOM KIRI (Form & Metode Pembayaran) -->
        <div class="lg:col-span-7" style="display: flex; flex-direction: column; gap: 20px;">
          <BuyerForm v-model="buyerData" />
          <PaymentMethod />
        </div>
      </div>
    </main>

    <!-- FOOTER -->
    <footer class="bg-white mt-20" style="border-top: 2px solid #f3f4f6;">
      <!-- MAIN FOOTER -->
      <div class="max-w-[1100px] mx-auto" style="padding: 40px 48px; display: flex; justify-content: space-between; align-items: flex-start; gap: 40px;">
        <!-- Kolom Kiri: Logo & Deskripsi -->
        <div>
          <div style="font-weight: 800; font-size: 1.1rem; color: #111827; margin-bottom: 10px;">SICOMP</div>
          <p style="font-size: 0.875rem; color: #6b7280; line-height: 1.7; max-width: 260px;">
            Gateway pembayaran digital aman untuk kemudahan transaksi bisnis Anda di seluruh Indonesia.
          </p>
        </div>

        <!-- Kolom Kanan: WhatsApp Button & Links -->
        <div style="display: flex; flex-direction: column; align-items: flex-end; gap: 16px;">
          <!-- WhatsApp Button -->
          <a href="https://wa.me/62812345678" target="_blank" style="display: flex; align-items: center; gap: 8px; border: 2px solid #111827; border-radius: 999px; padding: 10px 22px; font-weight: 600; font-size: 0.9rem; color: #111827; background: white; cursor: pointer; transition: all 0.2s ease; text-decoration: none;" onmouseover="this.style.background='#111827'; this.style.color='white'" onmouseout="this.style.background='white'; this.style.color='#111827'">
            <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
              <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.67-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.076 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421-7.403h-.004a9.87 9.87 0 00-5.031 1.378c-3.055 2.223-3.632 6.445-1.286 9.786 2.354 3.365 6.696 3.964 9.961 1.855 3.259-2.1 3.216-6.726.029-8.79-1.185-.849-2.566-1.221-3.669-1.229zm0-2.405c1.547 0 3.081.405 4.422 1.175 3.360 1.902 5.677 5.462 5.677 9.575 0 5.981-4.744 10.573-10.416 10.573-2.782 0-5.123-.929-7.055-2.477C2.237 20.857.637 16.981 2.242 13.197c1.603-3.782 5.315-5.996 9.108-5.996z"/>
            </svg>
            <span>WhatsApp</span>
          </a>

          <!-- Navigation Links -->
          <div style="display: flex; align-items: center; gap: 20px;">
            <a href="#" style="font-size: 0.85rem; color: #6b7280; font-weight: 500; text-decoration: none; transition: color 0.2s; white-space: nowrap;" onmouseover="this.style.color='#111827'; this.style.textDecoration='underline'" onmouseout="this.style.color='#6b7280'; this.style.textDecoration='none'">Syarat & Ketentuan</a>
            <a href="#" style="font-size: 0.85rem; color: #6b7280; font-weight: 500; text-decoration: none; transition: color 0.2s; white-space: nowrap;" onmouseover="this.style.color='#111827'; this.style.textDecoration='underline'" onmouseout="this.style.color='#6b7280'; this.style.textDecoration='none'">Kebijakan Privasi</a>
            <a href="#" style="font-size: 0.85rem; color: #6b7280; font-weight: 500; text-decoration: none; transition: color 0.2s; white-space: nowrap;" onmouseover="this.style.color='#111827'; this.style.textDecoration='underline'" onmouseout="this.style.color='#6b7280'; this.style.textDecoration='none'">Hubungi Kami</a>
          </div>
        </div>
      </div>

      <!-- COPYRIGHT BAR -->
      <div style="border-top: 1px solid #f3f4f6; background: #f9fafb; padding: 16px 48px;">
        <div class="max-w-[1100px] mx-auto" style="display: flex; justify-content: space-between; align-items: center;">
          <p style="font-size: 0.8rem; color: #9ca3af; margin: 0;">© 2024 SICOMP. All rights reserved.</p>
          <div style="font-size: 0.8rem; color: #9ca3af; display: flex; align-items: center; gap: 4px;">
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z" clip-rule="evenodd" />
            </svg>
            <span>Secure Payment Gateway</span>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* Responsive Footer Styling */
@media (max-width: 768px) {
  footer {
    padding: 0 !important;
  }

  /* Main Footer - Mobile */
  footer > div:first-child {
    flex-direction: column !important;
    padding: 28px 20px !important;
    gap: 24px !important;
    align-items: flex-start !important;
  }

  /* Right Column - Mobile */
  footer div[style*="flex-direction: column; align-items: flex-end;"] {
    align-items: flex-start !important;
    width: 100% !important;
  }

  /* Navigation Links - Mobile */
  footer div[style*="gap: 20px;"] {
    flex-wrap: wrap !important;
    gap: 12px !important;
  }

  /* Copyright Bar - Mobile */
  footer > div:last-child > div {
    flex-direction: column !important;
    gap: 8px !important;
    text-align: center !important;
  }

  footer > div:last-child {
    padding: 14px 20px !important;
  }
}

@media (max-width: 480px) {
  footer > div:first-child {
    padding: 24px 16px !important;
  }

  footer > div:last-child {
    padding: 12px 16px !important;
  }
}
</style>
