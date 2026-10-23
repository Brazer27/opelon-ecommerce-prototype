<script setup lang="ts">
import { useCartStore } from './stores/cart.store'

const cart = useCartStore()
</script>

<template>
  <div class="app-shell">
    <div class="announcement-bar">FREE SHIPPING untuk pesanan di atas Rp500.000</div>

    <header class="site-header">
      <RouterLink class="brand" to="/" aria-label="Opelon Indonesia - Beranda">opelon<span>.</span></RouterLink>

      <nav class="main-nav" aria-label="Navigasi utama">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/katalog">Shop All</RouterLink>
        <RouterLink to="/katalog?category=Swimwear">Swimwear</RouterLink>
        <RouterLink to="/katalog?category=Sportswear">Sportswear</RouterLink>
      </nav>

      <div class="header-actions">
        <RouterLink class="admin-link" to="/admin">Admin</RouterLink>
        <RouterLink class="cart-link" to="/keranjang" aria-label="Keranjang belanja">
          <span class="cart-icon">♧</span><span>Bag</span>
          <span v-if="cart.totalItems" class="cart-count">{{ cart.totalItems }}</span>
        </RouterLink>
      </div>
    </header>

    <main>
      <RouterView />
    </main>

    <footer class="site-footer">
      <RouterLink class="brand brand-light" to="/">opelon<span>.</span></RouterLink>
      <p>Made for movement. Designed for your everyday.</p>
      <small>© 2026 Opelon Indonesia · Prototype</small>
    </footer>
  </div>
</template>