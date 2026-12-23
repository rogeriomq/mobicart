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
const isMenuOpen = ref(false);

function handleScroll() {
  isScrolled.value = window.scrollY > 24;
}

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value;
}

function closeMenu() {
  isMenuOpen.value = false;
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isMenuOpen.value) {
    closeMenu();
  }
}

function handleResize() {
  if (window.innerWidth >= 768 && isMenuOpen.value) {
    closeMenu();
  }
}

onMounted(() => {
  handleScroll();
  window.addEventListener('scroll', handleScroll, { passive: true });
  window.addEventListener('keydown', handleKeydown);
  window.addEventListener('resize', handleResize, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
  window.removeEventListener('keydown', handleKeydown);
  window.removeEventListener('resize', handleResize);
});
</script>

<template>
  <header
    :class="[
      'fixed inset-x-0 top-0 z-50 border-b transition-[background-color,border-color,backdrop-filter] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]',
      isScrolled || isMenuOpen
        ? 'bg-canvas/95 backdrop-blur-lg border-hairline'
        : 'bg-transparent border-transparent',
    ]"
  >
    <div class="max-w-6xl mx-auto px-4 sm:px-8 h-16 sm:h-20 flex items-center justify-between gap-4">
      <a
        href="#inicio"
        @click="closeMenu"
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

      <!-- Desktop Inline Navigation -->
      <nav aria-label="Navegação principal" class="hidden md:flex items-center gap-8">
        <a
          v-for="item in menu"
          :key="item.to"
          :href="item.to"
          class="text-[length:var(--text-sm)] font-medium text-ink-muted hover:text-ink transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] whitespace-nowrap focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-sm"
        >
          {{ item.text }}
        </a>
      </nav>

      <!-- Mobile Menu Toggle Button -->
      <button
        type="button"
        class="md:hidden inline-flex items-center justify-center size-11 rounded-xl border border-hairline bg-surface/80 text-ink hover:bg-surface transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent"
        :aria-expanded="isMenuOpen"
        aria-controls="mobile-nav"
        :aria-label="isMenuOpen ? 'Fechar menu de navegação' : 'Abrir menu de navegação'"
        @click="toggleMenu"
      >
        <svg
          aria-hidden="true"
          class="size-5"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <template v-if="!isMenuOpen">
            <line x1="4" y1="7" x2="20" y2="7" />
            <line x1="4" y1="12" x2="20" y2="12" />
            <line x1="4" y1="17" x2="20" y2="17" />
          </template>
          <template v-else>
            <line x1="18" y1="6" x2="6" y2="18" />
            <line x1="6" y1="6" x2="18" y2="18" />
          </template>
        </svg>
      </button>
    </div>

    <!-- Mobile Collapsible Navigation Drawer -->
    <Transition
      enter-active-class="transition-[opacity,transform] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-[opacity,transform] duration-150 ease-[cubic-bezier(0.22,1,0.36,1)]"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <nav
        v-if="isMenuOpen"
        id="mobile-nav"
        aria-label="Navegação mobile"
        class="md:hidden border-t border-hairline bg-canvas/98 backdrop-blur-xl"
      >
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-col divide-y divide-hairline">
          <a
            v-for="item in menu"
            :key="item.to"
            :href="item.to"
            @click="closeMenu"
            class="py-3.5 flex items-center justify-between font-display font-semibold text-[length:var(--text-body)] text-ink hover:text-gold transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]"
          >
            <span>{{ item.text }}</span>
            <svg
              aria-hidden="true"
              class="size-4 text-ink-muted"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path d="m9 18 6-6-6-6" />
            </svg>
          </a>
        </div>
      </nav>
    </Transition>
  </header>

  <!-- Mobile Backdrop Overlay -->
  <Transition
    enter-active-class="transition-opacity duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]"
    enter-from-class="opacity-0"
    enter-to-class="opacity-100"
    leave-active-class="transition-opacity duration-150 ease-[cubic-bezier(0.22,1,0.36,1)]"
    leave-from-class="opacity-100"
    leave-to-class="opacity-0"
  >
    <div
      v-if="isMenuOpen"
      aria-hidden="true"
      class="fixed inset-0 z-40 bg-canvas/60 backdrop-blur-xs md:hidden"
      @click="closeMenu"
    />
  </Transition>
</template>
