<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'
const router = useRouter()

// interface Coin
interface Coin {
  id: string
  name: string
  symbol: string
  image: string
  current_price: number
  price_change_percentage_24h: number
}

// Список криптовалют
const cryptoList = ref<Coin[]>([])

// Номер страницы
const page = ref(1)

// Флаг загрузки данных
const isLoading = ref(true)

// Ошибка загрузки данных
const error = ref<Error | null>(null)

// Количество запрашиваемых криптовалют
const perPage = ref(10)

// Получение списка криптовалют
const getCryptoList = async () => {
  isLoading.value = true
  error.value = null
  try {
    const { data } = await axios.get<Coin[]>(
        'https://api.coingecko.com/api/v3/coins/markets',
        {
          params: {
            vs_currency: 'usd',
            per_page: perPage.value,
            page: page.value,
            price_change_percentage: '24h',
          },
        }
    )

    if (data && Array.isArray(data)) {
      cryptoList.value.push(...data)
      page.value++
    }
  } catch (err: any) {
    console.error(err)
    error.value = err
  } finally {
    isLoading.value = false
  }
}

// Загружаем первую страницу при монтировании
onMounted(() => {
  getCryptoList()
})

onMounted(() => {
  console.log('ROUTES:', router.getRoutes())
})

</script>


<template>
  <div
      v-if="cryptoList.length === 0 && isLoading"
      class="crypto-load-data"
  >
    Загрузка данных...
  </div>

  <div
      v-else-if="error"
      class="crypto-error-block"
  >
    <p>Ошибка загрузки данных</p>
    <button
        @click="getCryptoList"
        class="crypto-btn"
    >
      Попробовать снова
    </button>
  </div>

  <div v-else>
    <div class="crypto-list">
      <CryptoCard
          v-for="coin in cryptoList"
          :key="coin.id"
          :coin="coin"
          @click="router.push({name: 'card-id', params: {id: coin.id}})"
          class="crypto-card"
      />
    </div>

    <div class="crypto-btn-block">
      <button
          @click="getCryptoList"
          :disabled="isLoading"
          class="crypto-btn"
      >
        {{ isLoading ? 'Загрузка...' : 'Загрузить ещё' }}
      </button>
    </div>
  </div>
</template>

<style scoped>
  .crypto-list {
    display: grid;
    gap: 20px;
    padding: 30px;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  }

  .crypto-btn-block {
    margin-top: 20px;
    text-align: center;
  }

  .crypto-btn {
    padding: 10px 20px;
    font-size: 16px;
    cursor: pointer;
    border: 1px solid #fff;
    transition: all 0.3s;
  }

  .crypto-btn:hover {
    background-color: #fff;
    color: #000;
  }
  
  .crypto-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .crypto-error-block {
    margin-top: 20px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    gap: 20px;
  }

  .crypto-load-data {
    margin-top: 20px;
    text-align: center;
  }
  
  .crypto-card {
    cursor: pointer;
  }
</style>
