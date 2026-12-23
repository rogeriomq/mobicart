<script setup lang="ts">
import About from "./components/about.vue";
import Footer from "./components/footer.vue";
import Header from "./components/header.vue";
import Main from "./components/main.vue";
</script>

<template>
  <div id="inicio" class="min-h-dvh bg-canvas text-ink flex flex-col overflow-x-clip">
    <Header />
    <main class="flex-1">
      <Main />
      <About id="sobre" />
    </main>
    <Footer id="contato" />
  </div>
</template>
