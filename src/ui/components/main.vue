<script setup lang="ts">
import { computed, ref } from 'vue';

type AudienceRole = 'passenger' | 'driver';

interface RolePillar {
  title: string;
  description: string;
}

interface RoleStage {
  headline: string;
  summary: string;
  routeOrigin: string;
  routeTarget: string;
  routeNote: string;
  pillars: RolePillar[];
}

const activeRole = ref<AudienceRole>('passenger');

const stages: Record<AudienceRole, RoleStage> = {
  passenger: {
    headline: 'Conforto imediato para a sua rotina ou viagem.',
    summary:
      'Solicite um carro em segundos, escolha a opção ideal para o momento e acompanhe todo o percurso sem incertezas.',
    routeOrigin: 'Ponto de embarque em Gurupi',
    routeTarget: 'Chegada tranquila ao seu destino',
    routeNote: 'Motorista verificado em deslocamento pelo mapa em tempo real',
    pillars: [
      {
        title: 'Veículo certo para cada ocasião',
        description:
          'Opções pensadas para compromissos diários pela cidade, viagens mais longas ou deslocamento confortável em grupo.',
      },
      {
        title: 'Visibilidade total do trajeto',
        description:
          'Agende quando precisar e acompanhe a aproximação do motorista na tela até o instante do embarque.',
      },
      {
        title: 'Pagamento prático e protegido',
        description:
          'Finalize sua corrida com agilidade e segurança diretamente pelo aplicativo, sem complicações.',
      },
    ],
  },
  driver: {
    headline: 'Ferramentas claras para dirigir com tranquilidade.',
    summary:
      'Uma plataforma construída para valorizar quem está ao volante, com organização de chamadas e suporte próximo.',
    routeOrigin: 'Chamada confirmada na região',
    routeTarget: 'Rota otimizada até o passageiro',
    routeNote: 'Histórico organizado e atendimento dedicado ao motorista parceiro',
    pillars: [
      {
        title: 'Gerenciamento inteligente de rotas',
        description:
          'Conduza pelas vias de Gurupi com recursos pensados para tornar cada atendimento mais ágil e produtivo.',
      },
      {
        title: 'Histórico completo na palma da mão',
        description:
          'Consulte todas as corridas realizadas com clareza para organizar seu dia a dia com previsibilidade.',
      },
      {
        title: 'Suporte próximo e respeito mútuo',
        description:
          'Conte com assistência dedicada e uma rede qualificada por avaliações transparentes.',
      },
    ],
  },
};

const currentStage = computed(() => stages[activeRole.value]);
</script>

<template>
  <div>
    <!-- Full-bleed Hero bleeding to y = 0 -->
    <section
      aria-labelledby="hero-title"
      class="relative min-h-dvh w-full flex items-end overflow-hidden bg-canvas"
    >
      <img
        src="/hero-mobicart.jpg"
        alt="Sedan moderno da Mobicart percorrendo avenida iluminada ao anoitecer"
        class="absolute inset-0 h-full w-full object-cover object-[70%_center] md:object-center"
      />
      <div
        aria-hidden="true"
        class="absolute inset-0 bg-gradient-to-r from-canvas/90 via-canvas/55 to-transparent"
      />
      <div
        aria-hidden="true"
        class="absolute inset-0 bg-gradient-to-t from-canvas via-canvas/75 to-canvas/45 md:via-canvas/25"
      />

      <div class="relative z-10 w-full max-w-6xl mx-auto px-4 sm:px-8 pt-24 pb-12 sm:pt-32 sm:pb-24">
        <div class="max-w-2xl space-y-5 sm:space-y-6">
          <h1
            id="hero-title"
            class="hero-enter font-display font-extrabold text-[clamp(2.15rem,6.2vw,5.15rem)] leading-[1.02] sm:leading-[0.97] tracking-[-0.035em] text-ink"
          >
            Chegue tranquilo a qualquer destino em Gurupi.
          </h1>
          <p
            class="hero-enter-delay-1 text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[52ch]"
          >
            Motoristas verificados, trajeto acompanhado em tempo real e carros prontos para levar você com rapidez e segurança.
          </p>
          <div class="hero-enter-delay-2 pt-1 sm:pt-2">
            <a
              href="#contato"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 rounded-lg bg-accent hover:bg-accent-hover px-6 sm:px-7 py-3.5 font-display font-semibold text-[length:var(--text-body)] text-white transition-[background-color,transform] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] active:scale-[0.98] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent"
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

    <!-- Experience & Interactive Platform Stage -->
    <section
      id="experiencia"
      aria-labelledby="experience-title"
      class="w-full max-w-6xl mx-auto px-4 sm:px-8 py-14 sm:py-20 lg:py-28 space-y-14 sm:space-y-20 lg:space-y-28"
    >
      <!-- Asymmetric Editorial Split -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-center">
        <div class="lg:col-span-5 space-y-5">
          <h2
            id="experience-title"
            class="font-display font-bold text-[length:var(--text-heading)] leading-[1.12] tracking-[-0.028em] text-ink"
          >
            Cada viagem pensada para você relaxar do embarque ao destino.
          </h2>
          <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[58ch]">
            Mais do que levar você de um ponto a outro, a Mobicart transforma o deslocamento diário em Gurupi em uma experiência pontual, acolhedora e sem esforço.
          </p>
        </div>

        <div class="lg:col-span-7 overflow-hidden rounded-2xl border border-hairline bg-surface">
          <img
            src="/cabin-mobicart.jpg"
            alt="Interior confortável de veículo moderno com rota iluminada no painel"
            class="w-full aspect-[3/2] object-cover transition-transform duration-300 ease-[cubic-bezier(0.22,1,0.36,1)] hover:scale-[1.02]"
          />
        </div>
      </div>

      <!-- Interactive Audience Toggle & Live Route Stage -->
      <div class="border-t border-hairline pt-12 sm:pt-16 lg:pt-20 space-y-10 sm:space-y-12">
        <div class="flex flex-col md:flex-row md:items-end md:justify-between gap-6">
          <div class="max-w-xl space-y-3">
            <h2 class="font-display font-bold text-[length:var(--text-heading)] leading-[1.12] tracking-[-0.028em] text-ink">
              {{ currentStage.headline }}
            </h2>
            <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted">
              {{ currentStage.summary }}
            </p>
          </div>

          <div
            role="tablist"
            aria-label="Alternar visão da plataforma"
            class="grid grid-cols-2 w-full sm:w-auto sm:inline-flex self-start rounded-xl bg-surface p-1 border border-hairline shrink-0"
          >
            <button
              type="button"
              role="tab"
              :aria-selected="activeRole === 'passenger'"
              @click="activeRole = 'passenger'"
              :class="[
                'px-3 sm:px-4 py-2.5 rounded-lg text-[length:var(--text-sm)] font-medium text-center transition-[background-color,color] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent',
                activeRole === 'passenger'
                  ? 'bg-accent text-white'
                  : 'text-ink-muted hover:text-ink',
              ]"
            >
              Para quem viaja
            </button>
            <button
              type="button"
              role="tab"
              :aria-selected="activeRole === 'driver'"
              @click="activeRole = 'driver'"
              :class="[
                'px-3 sm:px-4 py-2.5 rounded-lg text-[length:var(--text-sm)] font-medium text-center transition-[background-color,color] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-accent',
                activeRole === 'driver'
                  ? 'bg-accent text-white'
                  : 'text-ink-muted hover:text-ink',
              ]"
            >
              Para quem dirige
            </button>
          </div>
        </div>

        <div
          role="tabpanel"
          class="grid grid-cols-1 lg:grid-cols-12 gap-8 sm:gap-10 lg:gap-14 items-center"
        >
          <!-- Bespoke Route Trajectory Visual -->
          <div class="lg:col-span-5 rounded-2xl bg-surface border border-hairline p-5 sm:p-8 space-y-5 sm:space-y-6">
            <svg
              aria-hidden="true"
              viewBox="0 0 360 150"
              class="w-full h-auto"
              fill="none"
            >
              <path
                d="M28 118 C 110 118, 125 34, 215 34 C 275 34, 295 72, 332 72"
                stroke="rgba(255,255,255,0.14)"
                stroke-width="3"
                stroke-linecap="round"
              />
              <path
                :d="
                  activeRole === 'passenger'
                    ? 'M28 118 C 110 118, 125 34, 215 34 C 275 34, 295 72, 332 72'
                    : 'M28 72 C 95 72, 145 114, 225 114 C 280 114, 300 42, 332 42'
                "
                stroke="#1d7afc"
                stroke-width="3.5"
                stroke-linecap="round"
              />
              <circle
                :cx="28"
                :cy="activeRole === 'passenger' ? 118 : 72"
                r="6"
                fill="#f4f7fb"
              />
              <circle
                :cx="332"
                :cy="activeRole === 'passenger' ? 72 : 42"
                r="7"
                fill="#f5a524"
              />
              <circle
                :cx="332"
                :cy="activeRole === 'passenger' ? 72 : 42"
                r="14"
                fill="#f5a524"
                fill-opacity="0.2"
              />
            </svg>

            <div class="space-y-2.5 border-t border-hairline pt-4 sm:pt-5">
              <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 sm:gap-4 text-[length:var(--text-sm)]">
                <span class="text-ink-muted">{{ currentStage.routeOrigin }}</span>
                <span class="font-medium text-gold">{{ currentStage.routeTarget }}</span>
              </div>
              <p class="text-[length:var(--text-sm)] text-ink-muted leading-relaxed">
                {{ currentStage.routeNote }}
              </p>
            </div>
          </div>

          <!-- 3 Benefit-Led Pillars -->
          <div class="lg:col-span-7 divide-y divide-hairline border-y border-hairline">
            <div
              v-for="pillar in currentStage.pillars"
              :key="pillar.title"
              class="py-6 space-y-1.5"
            >
              <h3 class="font-display font-bold text-[length:var(--text-body)] text-ink">
                {{ pillar.title }}
              </h3>
              <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[60ch]">
                {{ pillar.description }}
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>
