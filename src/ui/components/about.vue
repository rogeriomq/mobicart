<script setup lang="ts">
import mobicartLogo from '../../assets/mobicart-without-bg.png';

interface TrustCommitment {
  title: string;
  description: string;
}

const commitments: TrustCommitment[] = [
  {
    title: 'Verificação rigorosa de motoristas e veículos',
    description:
      'Cada cadastro e automóvel passa por checagem criteriosa antes de atender passageiros na plataforma.',
  },
  {
    title: 'Qualidade acompanhada a cada corrida',
    description:
      'Avaliações e comentários reais dos passageiros mantêm o padrão de cordialidade, limpeza e direção segura sempre elevado.',
  },
  {
    title: 'Compromisso local com Gurupi',
    description:
      'Operação presente na cidade, com sede no Alto da Boa Vista e suporte humano acessível para quem viaja e para quem dirige.',
  },
];
</script>

<template>
  <section
    aria-labelledby="about-title"
    class="w-full bg-paper text-paper-ink"
  >
    <div class="max-w-6xl mx-auto px-4 sm:px-8 py-14 sm:py-20 lg:py-28 space-y-12 sm:space-y-16 lg:space-y-20">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
        <div class="lg:col-span-5 space-y-6">
          <h2
            id="about-title"
            class="font-display font-extrabold text-[length:var(--text-heading)] leading-[1.12] tracking-[-0.028em] text-paper-ink"
          >
            Sobre nós: confiança construída em cada corrida.
          </h2>
          <div class="pt-1 flex items-center gap-4">
            <div class="rounded-2xl bg-canvas p-3.5 shadow-sm shrink-0">
              <img
                :src="mobicartLogo"
                alt="Escudo oficial da Mobicart"
                class="w-16 h-16 object-contain"
              />
            </div>
            <p class="text-[length:var(--text-sm)] text-paper-muted leading-snug max-w-[28ch]">
              Mobilidade urbana desenvolvida para conectar Gurupi com segurança e respeito.
            </p>
          </div>
        </div>

        <div class="lg:col-span-7 space-y-5 text-[length:var(--text-body)] leading-relaxed text-paper-muted max-w-[62ch]">
          <p>
            A <strong class="font-semibold text-paper-ink">Mobicart</strong> nasceu com um propósito claro: oferecer a você a tranquilidade de entrar em um carro sabendo exatamente com quem está viajando. Conectamos passageiros e motoristas por meio de uma plataforma ágil, intuitiva e pensada para a realidade da nossa cidade.
          </p>
          <p>
            Para nós, segurança não é promessa vaga, é processo diário. Selecionamos motoristas e veículos com rigor, acompanhamos as viagens em tempo real e ouvimos o feedback de cada passageiro para manter a excelência no atendimento. Seja em um trajeto rápido até o trabalho ou em uma viagem mais longa, você conta com pontualidade, conforto e respeito do início ao fim.
          </p>
        </div>
      </div>

      <div class="border-t border-paper-hairline pt-12 sm:pt-14 grid grid-cols-1 md:grid-cols-3 gap-8 md:gap-10">
        <div
          v-for="item in commitments"
          :key="item.title"
          class="space-y-2"
        >
          <h3 class="font-display font-bold text-[length:var(--text-body)] text-accent-deep">
            {{ item.title }}
          </h3>
          <p class="text-[length:var(--text-body)] leading-relaxed text-paper-muted">
            {{ item.description }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
