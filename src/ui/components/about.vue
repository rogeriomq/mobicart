<script setup lang="ts">
import mobicartLogo from '../../assets/mobicart-without-bg.png';
</script>

<template>
  <section
    aria-labelledby="about-title"
    class="w-full bg-surface border-y border-hairline"
  >
    <div class="max-w-6xl mx-auto px-5 sm:px-8 py-20 sm:py-28 grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
      <div class="lg:col-span-4 space-y-8 lg:sticky lg:top-28">
        <h2
          id="about-title"
          class="font-display font-bold text-[length:var(--text-heading)] leading-[1.15] tracking-[-0.025em] text-ink"
        >
          Sobre nós
        </h2>
        <div class="pt-2">
          <img
            :src="mobicartLogo"
            alt="Escudo Mobicart"
            class="w-32 sm:w-40 h-auto object-contain opacity-90"
          />
        </div>
      </div>

      <div class="lg:col-span-8 space-y-6 text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[64ch]">
        <p>
          A <strong class="font-semibold text-ink">Mobicart</strong> é uma empresa que se concentra em transporte de passageiros,
          oferecendo uma plataforma eficiente e fácil de usar para conectar motoristas e passageiros. Com a
          <strong class="font-semibold text-ink">Mobicart</strong>, os usuários podem solicitar corridas de maneira rápida e
          segura, escolhendo entre diversas opções de veículos para atender às suas necessidades específicas, seja para
          deslocamentos diários, viagens longas ou transporte de grupos.
        </p>
        <p>
          Nos destacamos pela interface intuitiva do nosso aplicativo, permitindo aos passageiros agendar corridas,
          acompanhar a chegada do motorista em tempo real e realizar pagamentos de forma conveniente e segura. Além disso, o
          sistema oferece ferramentas para motoristas, incluindo gerenciamento de rotas, histórico de corridas e suporte ao
          cliente, garantindo uma experiência otimizada para todos os envolvidos.
        </p>
        <p>
          Comprometida com a segurança e a qualidade do serviço, a <strong class="font-semibold text-ink">Mobicart</strong> implementa rigorosos processos de verificação de
          motoristas e veículos, além de fornecer <strong class="font-semibold text-ink">avaliações e feedback</strong> de passageiros para manter altos padrões de
          atendimento. Seja para uma corrida rápida na cidade ou uma viagem mais longa, a <strong class="font-semibold text-ink">Mobicart</strong> é a solução ideal para
          transporte confiável e eficiente.
        </p>
      </div>
    </div>
  </section>
</template>
