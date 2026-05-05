<template>
  <div class="pricing-container">
    <!-- Border Wrapper -->
    <div class="border-wrapper">
      <!-- HEADER SECTION -->
      <div class="header-section">
        <h1 class="main-title">SICOMP SOLUSI DIGITALMU</h1>
        <p class="subtitle">
          Ramaikan Grub anda dengan Automasi cerdas yang bekerja 24/7 tanpa henti
        </p>
      </div>

      <!-- DURATION TABS -->
      <div class="tabs-container">
        <button
          v-for="duration in ['7 Hari', '14 Hari', '28 Hari']"
          :key="duration"
          :class="['tab-button', { 'tab-active': activeDuration === duration }]"
          @click="activeDuration = duration"
        >
          {{ duration }}
        </button>
      </div>

      <!-- PRICING CARDS -->
      <div class="cards-grid">
        <!-- KARTU 1: PAKET STARTER -->
        <div class="pricing-card starter-card">
          <div class="badge badge-hemat">HEMAT</div>
          <h2 class="card-title starter-title">Paket Starter</h2>
          <div class="price-label">MULAI DARI</div>
          <div class="price-container">
            <span class="price">{{ getPrice('starter') }}</span>
            <span class="duration-unit">/ {{ activeDuration }}</span>
          </div>

          <ul class="features-list">
            <li class="feature-item">
              <span class="feature-icon">🖼</span>
              <span class="feature-name">Sticker Maker</span>
              <span class="feature-badge">Sticker</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">⬇</span>
              <span class="feature-name">Media Downloader</span>
              <span class="feature-badge">Utility</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">💬</span>
              <span class="feature-name">Auto Reply FAQ</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">🕐</span>
              <span class="feature-name">24/7 Active</span>
            </li>
          </ul>

          <button
            class="cta-button cta-orange"
            @click="
              handleBeliSekarang(
                'Paket Starter',
                'HEMAT',
                ['Sticker Maker', 'Media Downloader', 'Auto Reply FAQ', '24/7 Active'],
                'starter',
              )
            "
          >
            💬 Beli Sekarang
          </button>
        </div>

        <!-- KARTU 2: PAKET PRO (FEATURED) -->
        <div class="pricing-card pro-card featured">
          <div class="badge badge-popular">TERPOPULER</div>
          <h2 class="card-title pro-title">Paket Pro</h2>
          <div class="price-label">HARGA</div>
          <div class="price-container">
            <span class="price">{{ getPrice('pro') }}</span>
            <span class="duration-unit">/ {{ activeDuration }}</span>
          </div>

          <ul class="features-list">
            <li class="feature-item">
              <span class="feature-icon">📢</span>
              <span class="feature-name">Broadcast Blast</span>
              <span class="feature-badge badge-marketing">Marketing</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">🛒</span>
              <span class="feature-name">Product Catalog</span>
              <span class="feature-badge badge-ecommerce">E-Commerce</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">🤖</span>
              <span class="feature-name">Order Bot Integration</span>
            </li>
            <li class="feature-item include-all">
              <span class="feature-icon">✅</span>
              <span class="feature-name">Include All Starter Features</span>
            </li>
          </ul>

          <button
            class="cta-button cta-green"
            @click="
              handleBeliSekarang(
                'Paket Pro',
                'TERPOPULER',
                [
                  'Broadcast Blast',
                  'Product Catalog',
                  'Order Bot Integration',
                  'Include All Starter Features',
                ],
                'pro',
              )
            "
          >
            💬 Beli Sekarang
          </button>
        </div>

        <!-- KARTU 3: PAKET ULTIMATE -->
        <div class="pricing-card ultimate-card">
          <div class="badge badge-lengkap">LENGKAP</div>
          <h2 class="card-title ultimate-title">Paket Ultimate</h2>
          <div class="sub-label">TERBAIK</div>
          <div class="price-container">
            <span class="price">{{ getPrice('ultimate') }}</span>
            <span class="duration-unit">/ {{ activeDuration }}</span>
          </div>

          <ul class="features-list">
            <li class="feature-item">
              <span class="feature-icon">📅</span>
              <span class="feature-name">Appointment Scheduler</span>
              <span class="feature-badge badge-calendar">Calendar</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">🤝</span>
              <span class="feature-name">Live Agent Handoff</span>
              <span class="feature-badge badge-helper">AI Helper</span>
            </li>
            <li class="feature-item">
              <span class="feature-icon">🔄</span>
              <span class="feature-name">Custom Auto Reply Flow</span>
            </li>
            <li class="feature-item include-all">
              <span class="feature-icon">✅</span>
              <span class="feature-name">Include All Pro Features</span>
            </li>
          </ul>

          <button
            class="cta-button cta-dark"
            @click="
              handleBeliSekarang(
                'Paket Ultimate',
                'LENGKAP',
                [
                  'Appointment Scheduler',
                  'Live Agent Handoff',
                  'Custom Auto Reply Flow',
                  'Include All Pro Features',
                ],
                'ultimate',
              )
            "
          >
            💬 Beli Sekarang
          </button>
        </div>
      </div>

      <!-- STATS BAR -->
      <div class="stats-bar">
        <div class="stat-item">
          <div class="stat-icon">👥</div>
          <div class="stat-content">
            <div class="stat-number">500+</div>
            <div class="stat-label">PENGGUNA</div>
          </div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">⚡</div>
          <div class="stat-content">
            <div class="stat-number">AKTIF 24/7</div>
            <div class="stat-label"></div>
          </div>
        </div>
        <div class="stat-item">
          <div class="stat-icon">📲</div>
          <div class="stat-content">
            <div class="stat-number">FAST RESPOND</div>
            <div class="stat-label"></div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const emit = defineEmits(['beli'])

const activeDuration = ref('7 Hari')

// Pricing data based on duration
const priceData = {
  starter: {
    '7 Hari': 'Rp 20.000',
    '14 Hari': 'Rp 35.000',
    '28 Hari': 'Rp 60.000',
  },
  pro: {
    '7 Hari': 'Rp 35.000',
    '14 Hari': 'Rp 60.000',
    '28 Hari': 'Rp 100.000',
  },
  ultimate: {
    '7 Hari': 'Rp 55.000',
    '14 Hari': 'Rp 95.000',
    '28 Hari': 'Rp 160.000',
  },
}

// Function to get price based on package and active duration
const getPrice = (packageType) => {
  return priceData[packageType][activeDuration.value]
}

const handleBeliSekarang = (nama, badge, fitur, type) => {
  // Parse the price to integer for checkout
  const rawPrice = getPrice(type)
  const numericPrice = parseInt(rawPrice.replace(/[^0-9]/g, ''), 10)

  emit('beli', {
    nama,
    durasi: activeDuration.value,
    harga: numericPrice,
    badge,
    fitur,
  })
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;900&family=Inter:wght@400;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

*::-webkit-scrollbar {
  display: none;
}

html,
body {
  width: 100%;
  margin: 0;
  padding: 0;
  overflow-x: hidden;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

html::-webkit-scrollbar,
body::-webkit-scrollbar {
  display: none;
}

.pricing-container {
  width: 100%;
  min-height: 100%;
  padding: 0;
  margin: 0;
  background: linear-gradient(135deg, #0d4a3a 0%, #2d8c5e 100%);
  display: flex;
  flex-direction: column;
  align-items: stretch;
  justify-content: center;
  font-family: 'Poppins', 'Inter', sans-serif;
  overflow-x: hidden;
  overflow-y: auto;
  scrollbar-width: none;
  -ms-overflow-style: none;
}

.pricing-container::-webkit-scrollbar {
  display: none;
}

.border-wrapper {
  width: 100%;
  padding: 60px 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}

/* ============ HEADER SECTION ============ */
.header-section {
  text-align: center;
  margin-bottom: 50px;
  width: 100%;
  max-width: 1200px;
}

.main-title {
  font-size: 2.5rem;
  font-weight: 900;
  color: #ffffff;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 10px;
  font-family: 'Poppins', sans-serif;
}

.subtitle {
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 400;
  max-width: 600px;
  margin: 0 auto;
  line-height: 1.5;
}

/* ============ TABS SECTION ============ */
.tabs-container {
  display: flex;
  justify-content: center;
  gap: 15px;
  margin-bottom: 50px;
  flex-wrap: wrap;
  width: 100%;
}

.tab-button {
  padding: 10px 20px;
  border: none;
  border-radius: 50px;
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  color: #ffffff;
  background: transparent;
  font-family: 'Poppins', sans-serif;
}

.tab-button:hover {
  transform: translateY(-2px);
}

.tab-active {
  background: #4ade80;
  color: #000000;
  font-weight: 700;
  box-shadow: 0 4px 15px rgba(74, 222, 128, 0.4);
}

/* ============ PRICING CARDS ============ */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin-bottom: 50px;
  align-items: flex-start;
  width: 100%;
  max-width: 1200px;
}

.pricing-card {
  border-radius: 16px;
  padding: 30px;
  position: relative;
  transition: all 0.4s ease;
  display: flex;
  flex-direction: column;
}

.pricing-card:hover {
  transform: translateY(-8px);
}

.pricing-card:hover {
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

/* STARTER CARD */
.starter-card {
  background: linear-gradient(135deg, #0f3d2e 0%, #1a5a3a 100%);
  border: 1px solid rgba(74, 222, 128, 0.2);
}

.starter-title {
  color: #ffffff;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 10px;
}

/* PRO CARD (FEATURED) */
.pro-card {
  background: linear-gradient(135deg, #1e7c54 0%, #22a55f 100%);
  border: 2px solid #4ade80;
  transform: translateY(-20px);
  box-shadow: 0 20px 50px rgba(74, 222, 128, 0.3);
  position: relative;
  padding-top: 50px;
}

.pro-card:hover {
  transform: translateY(-28px);
  box-shadow: 0 25px 60px rgba(74, 222, 128, 0.4);
}

.featured {
  z-index: 10;
}

.pro-title {
  color: #ffffff;
  font-size: 1.8rem;
  font-weight: 700;
  font-style: italic;
  margin-bottom: 10px;
}

/* ULTIMATE CARD */
.ultimate-card {
  background: linear-gradient(135deg, #d1fae5 0%, #ecfdf5 100%);
  border: 1px solid rgba(34, 197, 94, 0.3);
}

.ultimate-card .card-title,
.ultimate-card .price-label,
.ultimate-card .sub-label,
.ultimate-card .price,
.ultimate-card .duration-unit {
  color: #0f3d2e;
}

.ultimate-card .feature-name,
.ultimate-card .include-all {
  color: #0f3d2e;
}

.ultimate-title {
  color: #0f3d2e;
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 5px;
}

/* ============ BADGE STYLES ============ */
.badge {
  position: absolute;
  top: 15px;
  right: 15px;
  font-size: 0.7rem;
  font-weight: 700;
  padding: 6px 12px;
  border-radius: 20px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.badge-hemat {
  background: rgba(74, 222, 128, 0.2);
  color: #4ade80;
  border: 1px solid #4ade80;
}

.badge-popular {
  background: rgba(34, 197, 94, 0.3);
  color: #ffffff;
  border: 1px solid #22c55e;
  left: 20px;
  right: auto;
  top: 10px;
  z-index: 10;
}

.badge-lengkap {
  background: rgba(34, 197, 94, 0.2);
  color: #0f3d2e;
  border: 1px solid #22c55e;
}

/* ============ PRICE SECTION ============ */
.price-label {
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.6);
  font-weight: 600;
  margin-top: 30px;
  margin-bottom: 5px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.ultimate-card .price-label {
  color: rgba(15, 61, 46, 0.5);
}

.sub-label {
  font-size: 0.75rem;
  color: rgba(15, 61, 46, 0.7);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.price-container {
  display: flex;
  align-items: baseline;
  gap: 8px;
  margin-bottom: 30px;
}

.price {
  font-size: 2.2rem;
  font-weight: 900;
  color: #ffffff;
  font-family: 'Poppins', sans-serif;
}

.ultimate-card .price {
  color: #0f3d2e;
}

.duration-unit {
  font-size: 0.85rem;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 500;
}

.ultimate-card .duration-unit {
  color: rgba(15, 61, 46, 0.7);
}

/* ============ FEATURES LIST ============ */
.features-list {
  list-style: none;
  margin-bottom: 30px;
  flex-grow: 1;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 15px;
  font-size: 0.9rem;
  color: rgba(255, 255, 255, 0.9);
  font-weight: 500;
}

.ultimate-card .feature-item {
  color: #0f3d2e;
}

.feature-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  background: rgba(249, 115, 22, 0.2);
  border-radius: 50%;
  font-size: 0.95rem;
  flex-shrink: 0;
}

.pro-card .feature-icon {
  background: rgba(74, 222, 128, 0.2);
}

.ultimate-card .feature-icon {
  background: rgba(34, 197, 94, 0.15);
}

.feature-name {
  flex-grow: 1;
}

.feature-badge {
  display: inline-block;
  font-size: 0.65rem;
  font-weight: 700;
  padding: 3px 8px;
  border-radius: 12px;
  background: rgba(249, 115, 22, 0.2);
  color: #f97316;
  text-transform: uppercase;
  letter-spacing: 0.3px;
  white-space: nowrap;
  flex-shrink: 0;
}

.badge-marketing {
  background: rgba(34, 197, 94, 0.2);
  color: #22c55e;
}

.badge-ecommerce {
  background: rgba(34, 197, 94, 0.2);
  color: #22c55e;
}

.badge-calendar {
  background: rgba(34, 197, 94, 0.2);
  color: #22c55e;
}

.badge-helper {
  background: rgba(34, 197, 94, 0.2);
  color: #22c55e;
}

.include-all {
  color: rgba(255, 255, 255, 0.6) !important;
  font-size: 0.85rem;
}

.ultimate-card .include-all {
  color: rgba(15, 61, 46, 0.6) !important;
}

/* ============ CTA BUTTON ============ */
.cta-button {
  width: 100%;
  padding: 14px;
  border: none;
  border-radius: 50px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  font-family: 'Poppins', sans-serif;
  text-transform: none;
  letter-spacing: 0;
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.cta-button:active {
  transform: translateY(0);
}

.cta-orange {
  background: #f97316;
  color: #ffffff;
}

.cta-orange:hover {
  background: #ea580c;
}

.cta-green {
  background: #22c55e;
  color: #ffffff;
}

.cta-green:hover {
  background: #16a34a;
}

.cta-dark {
  background: #0f3d2e;
  color: #ffffff;
  border: 1px solid #22c55e;
}

.cta-dark:hover {
  background: #1a5a3a;
  border-color: #4ade80;
}

/* ============ STATS BAR ============ */
.stats-bar {
  background: #0f2d1f;
  border-radius: 12px;
  padding: 30px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  text-align: center;
  border: 1px solid rgba(74, 222, 128, 0.1);
  width: 100%;
  max-width: 1200px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
}

.stat-icon {
  font-size: 2rem;
}

.stat-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-number {
  font-size: 1.5rem;
  font-weight: 900;
  color: #ffffff;
  font-family: 'Poppins', sans-serif;
}

.stat-label {
  font-size: 0.75rem;
  color: rgba(255, 255, 255, 0.7);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}

/* ============ RESPONSIVE DESIGN ============ */
@media (max-width: 1024px) {
  .border-wrapper {
    padding: 40px 30px;
  }

  .cards-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
  }

  .main-title {
    font-size: 2rem;
  }

  .pricing-card {
    padding: 25px;
  }

  .pro-card {
    transform: translateY(-15px);
  }

  .pro-card:hover {
    transform: translateY(-22px);
  }
}

@media (max-width: 768px) {
  .border-wrapper {
    padding: 30px 20px;
  }

  .cards-grid {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .pro-card {
    transform: translateY(0);
  }

  .pro-card:hover {
    transform: translateY(-8px);
  }

  .main-title {
    font-size: 1.5rem;
    margin-bottom: 15px;
  }

  .subtitle {
    font-size: 0.8rem;
  }

  .header-section {
    margin-bottom: 30px;
  }

  .tabs-container {
    margin-bottom: 35px;
    gap: 10px;
  }

  .tab-button {
    padding: 8px 16px;
    font-size: 0.85rem;
  }

  .pricing-card {
    padding: 20px;
  }

  .price {
    font-size: 1.8rem;
  }

  .card-title {
    font-size: 1.2rem !important;
  }

  .feature-item {
    font-size: 0.85rem;
    margin-bottom: 12px;
  }

  .stats-bar {
    grid-template-columns: 1fr;
    gap: 20px;
    padding: 20px;
  }

  .stat-number {
    font-size: 1.2rem;
  }
}

@media (max-width: 480px) {
  .border-wrapper {
    padding: 20px 15px;
  }

  .main-title {
    font-size: 1.2rem;
    margin-bottom: 10px;
  }

  .subtitle {
    font-size: 0.75rem;
  }

  .tabs-container {
    flex-direction: column;
    margin-bottom: 25px;
  }

  .tab-button {
    width: 100%;
    padding: 10px;
  }

  .pricing-card {
    padding: 15px;
    border-radius: 12px;
  }

  .badge {
    font-size: 0.65rem;
    padding: 5px 10px;
  }

  .card-title {
    font-size: 1rem !important;
  }

  .price {
    font-size: 1.5rem;
  }

  .cta-button {
    padding: 12px;
    font-size: 0.9rem;
  }

  .feature-item {
    font-size: 0.8rem;
    gap: 8px;
  }

  .feature-icon {
    width: 24px;
    height: 24px;
  }

  .stat-number {
    font-size: 1rem;
  }

  .stat-label {
    font-size: 0.65rem;
  }
}
</style>
