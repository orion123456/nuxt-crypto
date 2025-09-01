<script setup lang="ts">

</script>

<template>
  <div class="main-layout">
    <Header />

    <slot />
  </div>

</template>

<style scoped>
  .main-layout {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(180deg, #111 0%, #000 100%);
    color: #e0e0e0;
    min-height: 100vh;
  }
</style>