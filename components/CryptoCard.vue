<script setup lang="ts">
  const props = defineProps(['coin'])
</script>

<template>
  <div class="crypto-card">
    <div class="crypto-card__img">
      <img :src="coin.image" :alt="coin.name" />
    </div>
    <div class="crypto-card__name">{{ coin.name }} ({{ coin.symbol.toUpperCase() }})</div>
    <div class="crypto-card__price">${{ coin.current_price.toLocaleString() }}</div>
    <div
        class="crypto-card__change"
        :class="coin.price_change_percentage_24h >= 0 ? 'positive' : 'negative'"
    >
      {{ coin.price_change_percentage_24h.toFixed(2) }}%
    </div>
  </div>
</template>

<style scoped>
  .crypto-card {
    background: rgba(255, 255, 255, 0.05);
    border-radius: 12px;
    padding: 20px;
    text-align: center;
    text-decoration: none;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .crypto-card__img {
    display: flex;
    justify-content: center;
  }

  .crypto-card__img img {
    height: 50px;
  }

  .crypto-card__name {
    margin-top: 20px;
    font-size: 25px;
    font-weight: bold;
  }

  .crypto-card__price {
    font-size: 16px;
    margin-top: 10px;
  }

  .crypto-card__change {
    font-size: 16px;
  }

  .positive {
    color: #4caf50;
  }

  .negative {
    color: #f44336;
  }
</style>