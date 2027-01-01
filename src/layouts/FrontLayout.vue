<script setup>
import { RouterView } from 'vue-router'
import FrontHeader from '@/components/FrontHeader.vue'
import FrontFooter from '@/components/FrontFooter.vue'
</script>
<template>
  <FrontHeader />
  <RouterView />
  <h1 class="text-danger">My App</h1>
  <FrontFooter />
</template>
