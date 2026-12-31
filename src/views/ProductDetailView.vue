<script setup>
import { useRoute } from 'vue-router'
const route = useRoute()
</script>

<template>
  <main>
    <h1>商品詳情</h1>
    <p>編號：{{ route.params.id }}</p>
  </main>
</template>
