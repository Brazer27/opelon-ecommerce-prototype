<script setup lang="ts">
import { computed, ref } from 'vue'
import ProductCard from '../../components/product/ProductCard.vue'
import { products } from '../../mocks/products.mock'

const activeCategory = ref('All')
const categories = ['All', 'Swimwear', 'Sportswear', 'Accessories']
const featuredProducts = computed(() => {
  if (activeCategory.value === 'All') return products.slice(0, 4)
  return products.filter((product) => product.category === activeCategory.value).slice(0, 4)
})
</script>

<template>
  <section class="hero">
    <div class="hero-copy">
      <p class="eyebrow eyebrow-light">THE EVERYDAY ESCAPE</p>
      <h1>Move freely.<br /><em>Feel everything.</em></h1>
      <p class="hero-description">Swimwear and sportswear designed to move with you — from slow mornings to spontaneous adventures.</p>
      <RouterLink class="button button-light" to="/katalog">Explore collection <span>↗</span></RouterLink>
    </div>
    <div class="hero-side-note"><span>01 / 03</span><span>OPL · SUMMER COLLECTION</span></div>
    <div class="hero-sticker"><span>Good days<br />start here</span><b>✳</b></div>
  </section>

  <section class="home-intro section-wrap">
    <p class="eyebrow">A LITTLE MORE YOU</p>
    <h2>Everyday essentials,<br /><em>with a little extra feeling.</em></h2>
    <p>Pieces that make getting dressed feel easy. Made for movement, moments, and everything in between.</p>
  </section>

  <section class="collection-section section-wrap">
    <div class="section-heading">
      <div>
        <p class="eyebrow">FIND YOUR FEEL</p>
        <h2>Shop the collection</h2>
      </div>
      <RouterLink class="text-link" to="/katalog">View all products <span>↗</span></RouterLink>
    </div>
    <div class="category-tabs" aria-label="Filter kategori produk">
      <button v-for="category in categories" :key="category" type="button" :class="['category-tab', { active: activeCategory === category }]" @click="activeCategory = category">{{ category }}</button>
    </div>
    <div class="product-grid">
      <ProductCard v-for="product in featuredProducts" :key="product.id" :product="product" />
    </div>
  </section>

  <section class="story-banner">
    <div class="story-image"></div>
    <div class="story-content">
      <p class="eyebrow eyebrow-light">MADE FOR YOUR MOMENTS</p>
      <h2>Not just what<br />you wear. <em>How you feel.</em></h2>
      <p>Comfort-first pieces to help you show up as yourself, wherever the day takes you.</p>
      <RouterLink class="button button-outline-light" to="/katalog">Find your fit <span>↗</span></RouterLink>
    </div>
  </section>
</template>