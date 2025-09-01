<script setup lang="ts">
  import {onMounted, ref} from "vue"
  import axios from "axios"

  const router = useRouter()
  const route = useRoute()
  const coinId = route.params.id as string
  let coinData = ref({})

  const getCryptoCoin = async () => {
    try {
      const res = await axios.get(`https://api.coingecko.com/api/v3/coins/${coinId}`)
      coinData.value = res.data
      console.log('res', coinData)
      console.log('coinData?.image?.large', coinData?.image?.large)
    } catch (e) {
      console.log(e)
    }
  }

  onMounted(() => {
    getCryptoCoin()
  })
</script>

<template>
  <div class="back-block">
    <NuxtLink to="/">Назад</NuxtLink>
  </div>

  <div class="crypto-card">
    <img :src="coinData?.image?.large" :alt="coinData?.name" class="coin-image" />

    <h2 class="coin-name">
      {{ coinData?.name }}
      <span class="coin-symbol">({{ coinData?.symbol?.toUpperCase() }})</span>
    </h2>

    <p class="coin-price">
      Текущая цена:
      <span class="price">${{ coinData?.market_data?.current_price?.usd?.toFixed(2) }}</span>
    </p>

    <p
        class="coin-change"
        :class="{
        positive: coinData?.market_data?.price_change_percentage_24h > 0,
        negative: coinData?.market_data?.price_change_percentage_24h < 0
      }"
    >
      Изменение за 24ч:
      {{ coinData?.market_data?.price_change_percentage_24h?.toFixed(2) }}%
    </p>

    <div class="coin-description" v-html="coinData?.description?.en"></div>
  </div>
</template>

<style scoped>
.back-block {
  max-width: 700px;
  margin: 20px auto;
}

.back {
  cursor: pointer;
}

.crypto-card {
  background-color: #1e1e2f;
  color: #fff;
  padding: 30px;
  border-radius: 16px;
  max-width: 700px;
  margin: 20px auto;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.05);
  transition: transform 0.3s ease;
}

.coin-image {
  width: 100px;
  height: 100px;
  object-fit: contain;
  display: block;
  margin: 0 auto 20px;
}

.coin-name {
  text-align: center;
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 10px;
}

.coin-symbol {
  font-size: 18px;
  color: #888;
  margin-left: 6px;
}

.coin-price {
  text-align: center;
  font-size: 20px;
  margin-bottom: 8px;
}

.price {
  font-weight: bold;
  color: #00ffff;
}

.coin-change {
  text-align: center;
  font-size: 18px;
  margin-bottom: 20px;
}
.coin-change.positive {
  color: #4caf50;
}
.coin-change.negative {
  color: #f44336;
}

.coin-description {
  margin-top: 20px;
  font-size: 16px;
  line-height: 1.6;
  color: #ccc;
}
.coin-description a {
  color: #00ffff;
  text-decoration: underline;
}
</style>