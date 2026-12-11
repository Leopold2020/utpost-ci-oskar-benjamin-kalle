<script setup>
import { RouterLink, RouterView } from 'vue-router'
import "./components/somefile.vue"
</script>

<template>
  <header>
    <RouterLink to="/guider">Utpost</RouterLink>
  </header>
  <main>
    <RouterView />
  </main>
</template>
