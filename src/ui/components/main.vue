<script setup lang="ts">
import { computed, ref } from 'vue';

type AudienceRole = 'passenger' | 'driver';

interface RoleFeature {
  title: string;
  description: string;
}

const activeRole = ref<AudienceRole>('passenger');

const roleContent: Record<AudienceRole, RoleFeature[]> = {
  passenger: [
    {
      title: 'Solicitação rápida e segura',
      description:
        'Peça corridas em poucos toques e escolha entre diversas opções de veículos para deslocamentos diários, viagens longas ou grupos.',
    },
    {
      title: 'Acompanhamento em tempo real',
      description:
        'Acompanhe a chegada do motorista pelo aplicativo com visibilidade completa do trajeto até o embarque.',
    },
    {
      title: 'Pagamento conveniente',
      description:
        'Realize pagamentos de forma prática e segura diretamente pela plataforma, sem atritos ao final da corrida.',
    },
  ],
  driver: [
    {
      title: 'Gerenciamento de rotas',
      description:
        'Ferramentas dedicadas para organizar trajetos com eficiência e atender passageiros em toda a região de Gurupi.',
    },
    {
      title: 'Histórico de corridas',
      description:
        'Acompanhe todas as viagens realizadas em um só lugar para manter o controle da sua operação diária.',
    },
    {
      title: 'Suporte ao cliente e verificação',
      description:
        'Processos rigorosos de verificação de motoristas e veículos aliados a suporte contínuo e avaliações de atendimento.',
    },
  ],
};

const currentFeatures = computed(() => roleContent[activeRole.value]);
</script>

<template>
  <div>
    <!-- Full-bleed Hero -->
    <section
      aria-labelledby="hero-title"
      class="relative min-h-dvh w-full flex items-end overflow-hidden bg-canvas"
    >
      <img
        src="/darwin-vegher-IAc1x02D9K0-unsplash.jpg"
        alt="Passageiro e motorista dentro do veículo ao entardecer"
        class="absolute inset-0 h-full w-full object-cover object-center"
      />
      <div
        aria-hidden="true"
        class="absolute inset-0 bg-gradient-to-b from-canvas/65 via-canvas/45 to-canvas"
      />
      <div
        aria-hidden="true"
        class="absolute inset-0 bg-gradient-to-r from-canvas/85 via-canvas/40 to-transparent"
      />

      <div class="relative z-10 w-full max-w-6xl mx-auto px-5 sm:px-8 pt-32 pb-16 sm:pb-24">
        <div class="max-w-4xl space-y-6">
          <h1
            id="hero-title"
            class="font-display font-extrabold text-[clamp(2.5rem,6vw,5rem)] leading-[0.98] tracking-[-0.035em] text-ink"
          >
            Mobilidade com conforto e segurança em Gurupi.
          </h1>
          <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[54ch]">
            Conectamos passageiros e motoristas com agilidade, acompanhamento em tempo real e atendimento confiável no Tocantins.
          </p>
          <div class="pt-2">
            <a
              href="#contato"
              class="inline-flex items-center justify-center gap-2.5 rounded-lg bg-accent hover:bg-accent-hover px-7 py-3.5 font-display font-semibold text-[length:var(--text-body)] text-white transition-[background-color,transform] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] active:scale-[0.98] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent"
            >
              <span>Falar com a Mobicart</span>
              <svg
                aria-hidden="true"
                class="size-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2.2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M5 12h14" />
                <path d="m12 5 7 7-7 7" />
              </svg>
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- Value Pillars & Interactive Platform Showcase -->
    <section
      id="diferenciais"
      aria-labelledby="pillars-title"
      class="w-full max-w-6xl mx-auto px-5 sm:px-8 py-20 sm:py-28 space-y-20 sm:space-y-28"
    >
      <!-- Feature 1: Asymmetric Photographic Stage -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <div class="lg:col-span-7 overflow-hidden rounded-2xl border border-hairline bg-surface">
          <img
            src="/a-l-moheR9rdRGY-unsplash.jpg"
            alt="Visão interna do painel do carro em movimento ao entardecer"
            class="w-full aspect-[16/10] object-cover transition-transform duration-300 ease-[cubic-bezier(0.22,1,0.36,1)] hover:scale-[1.02]"
          />
        </div>

        <div class="lg:col-span-5 space-y-4">
          <h2
            id="pillars-title"
            class="font-display font-bold text-[length:var(--text-heading)] leading-[1.15] tracking-[-0.025em] text-ink"
          >
            Rápido, Confiável e Inovador
          </h2>
          <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[60ch]">
            Entrega a melhor solução de aplicativo de transporte de passageiros. Mais do que apenas transporte, é a facilidade de se deslocar sem esforço de um lugar para o outro.
          </p>
        </div>
      </div>

      <!-- Feature 2: Interactive Role Switcher -->
      <div class="border-t border-hairline pt-16 sm:pt-20 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
        <div class="lg:col-span-5 space-y-6">
          <div class="space-y-4">
            <h2 class="font-display font-bold text-[length:var(--text-heading)] leading-[1.15] tracking-[-0.025em] text-ink">
              Qualidade em Primeiro Lugar
            </h2>
            <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[60ch]">
              Nós nos esforçamos para transportar passageiros com eficiência e conforto. A
              <strong class="font-semibold text-amber-warm">Mobicart</strong>
              está revolucionando as viagens urbanas, unindo verificação rigorosa e atendimento próximo.
            </p>
          </div>

          <div
            role="tablist"
            aria-label="Recursos da plataforma por perfil"
            class="inline-flex rounded-xl bg-surface p-1 border border-hairline"
          >
            <button
              type="button"
              role="tab"
              :aria-selected="activeRole === 'passenger'"
              @click="activeRole = 'passenger'"
              :class="[
                'px-4 py-2 rounded-lg text-[length:var(--text-sm)] font-medium transition-[background-color,color] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent',
                activeRole === 'passenger'
                  ? 'bg-accent text-white'
                  : 'text-ink-muted hover:text-ink',
              ]"
            >
              Para passageiros
            </button>
            <button
              type="button"
              role="tab"
              :aria-selected="activeRole === 'driver'"
              @click="activeRole = 'driver'"
              :class="[
                'px-4 py-2 rounded-lg text-[length:var(--text-sm)] font-medium transition-[background-color,color] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent',
                activeRole === 'driver'
                  ? 'bg-accent text-white'
                  : 'text-ink-muted hover:text-ink',
              ]"
            >
              Para motoristas
            </button>
          </div>
        </div>

        <div class="lg:col-span-7 divide-y divide-hairline border-y border-hairline" role="tabpanel">
          <div
            v-for="feature in currentFeatures"
            :key="feature.title"
            class="py-6 first:pt-2 last:pb-2 space-y-1.5"
          >
            <h3 class="font-display font-semibold text-[length:var(--text-body)] text-ink">
              {{ feature.title }}
            </h3>
            <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[62ch]">
              {{ feature.description }}
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
