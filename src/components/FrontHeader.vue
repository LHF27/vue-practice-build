<script setup>
import { RouterLink } from 'vue-router'
</script>

<template>
  <header>
    <nav>
      <RouterLink to="/">首頁</RouterLink> |
      <RouterLink to="/products">商品列表</RouterLink> |
      <RouterLink to="/products/3">商品詳情範例（3）</RouterLink> |
      <RouterLink to="/cart">購物車</RouterLink> |
      <RouterLink to="/checkout">結帳</RouterLink> |
      <RouterLink to="/order-success">購買成功</RouterLink>
    </nav>
  </header>
</template>
