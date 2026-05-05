<script setup>
import PricingPage from '../components/PricingPage.vue'
import { useRouter } from 'vue-router'

const router = useRouter()

const handleBeli = (paket) => {
  localStorage.setItem(
    'selectedPaket',
    JSON.stringify({
      nama: paket.nama,
      durasi: paket.durasi,
      harga: paket.harga,
      badge: paket.badge,
      fitur: paket.fitur,
    }),
  )
  router.push('/checkout')
}
</script>

<template>
  <div>
    <!-- We wrap the PricingPage component and assume it emits a 'beli' event or we can pass handleBeli as a prop/event depending on its implementation -->
    <PricingPage @beli="handleBeli" />
  </div>
</template>
