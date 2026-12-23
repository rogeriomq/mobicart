<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue';
import mobicartLogo from '../../assets/mobicart-without-bg.png';

interface MenuItem {
  text: string;
  to: string;
}

const menu: MenuItem[] = [
  { text: 'Início', to: '#inicio' },
  { text: 'Experiência', to: '#experiencia' },
  { text: 'Sobre nós', to: '#sobre' },
  { text: 'Contato', to: '#contato' },
];

const isScrolled = ref(false);

function handleScroll() {
  isScrolled.value = window.scrollY > 24;
}

onMounted(() => {
  handleScroll();
  window.addEventListener('scroll', handleScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<template>
  <header
    :class="[
      'fixed inset-x-0 top-0 z-50 border-b transition-[background-color,border-color,backdrop-filter] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]',
      isScrolled
        ? 'bg-canvas/88 backdrop-blur-md border-hairline'
        : 'bg-transparent border-transparent',
    ]"
  >
    <div class="max-w-6xl mx-auto px-5 sm:px-8 h-16 sm:h-20 flex items-center justify-between gap-4">
      <a
        href="#inicio"
        class="flex items-center gap-2.5 sm:gap-3 shrink-0 group focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-md"
      >
        <img
          :src="mobicartLogo"
          alt="Escudo Mobicart"
          class="h-9 w-9 sm:h-11 sm:w-11 object-contain transition-transform duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] group-hover:scale-105"
        />
        <span class="font-display text-xl sm:text-2xl font-extrabold tracking-tight text-ink">
          Mobicart
        </span>
      </a>

      <nav aria-label="Navegação principal" class="flex items-center gap-4 sm:gap-8">
        <a
          v-for="item in menu"
          :key="item.to"
          :href="item.to"
          class="text-[length:var(--text-sm)] font-medium text-ink-muted hover:text-ink transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] whitespace-nowrap focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-sm"
        >
          {{ item.text }}
        </a>
      </nav>
    </div>
  </header>
</template>
