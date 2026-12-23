<script setup lang="ts"></script>

<template>
  <footer aria-labelledby="contact-title" class="w-full bg-canvas text-ink">
    <div class="max-w-6xl mx-auto px-4 sm:px-8 py-14 sm:py-20 lg:py-24 space-y-12 sm:space-y-16">
      <!-- Direct Contact Callout -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
        <div class="lg:col-span-6 space-y-5">
          <h2
            id="contact-title"
            class="font-display font-bold text-[length:var(--text-heading)] leading-[1.12] tracking-[-0.028em] text-ink"
          >
            Pronto para se mover com mais segurança pela cidade?
          </h2>
          <p class="text-[length:var(--text-body)] leading-relaxed text-ink-muted max-w-[52ch]">
            Nossa equipe em Gurupi está pronta para tirar dúvidas, atender passageiros e receber novos motoristas parceiros.
          </p>
          <div class="pt-1 sm:pt-2">
            <a
              href="tel:+5563984041219"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 rounded-lg bg-accent hover:bg-accent-hover px-5 sm:px-7 py-3.5 font-display font-semibold text-[length:var(--text-body)] text-white transition-[background-color,transform] duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] active:scale-[0.98] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent tabular-nums"
            >
              <span>Ligar para +55 (63) 98404-1219</span>
            </a>
          </div>
        </div>

        <div class="lg:col-span-6 divide-y divide-hairline border-y border-hairline">
          <a
            href="https://www.instagram.com/mobicart.app/"
            target="_blank"
            rel="noopener noreferrer"
            class="py-5 flex items-center justify-between gap-4 group focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent"
          >
            <div class="space-y-0.5">
              <p class="font-display font-semibold text-[length:var(--text-body)] text-ink group-hover:text-gold transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]">
                Instagram oficial
              </p>
              <p class="text-[length:var(--text-sm)] text-ink-muted">
                @mobicart.app
              </p>
            </div>
            <svg
              aria-hidden="true"
              class="size-5 fill-ink-muted group-hover:fill-gold transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] shrink-0"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 448 512"
            >
              <path
                d="M224.1 141c-63.6 0-114.9 51.3-114.9 114.9s51.3 114.9 114.9 114.9S339 319.5 339 255.9 287.7 141 224.1 141zm0 189.6c-41.1 0-74.7-33.5-74.7-74.7s33.5-74.7 74.7-74.7 74.7 33.5 74.7 74.7-33.6 74.7-74.7 74.7zm146.4-194.3c0 14.9-12 26.8-26.8 26.8-14.9 0-26.8-12-26.8-26.8s12-26.8 26.8-26.8 26.8 12 26.8 26.8zm76.1 27.2c-1.7-35.9-9.9-67.7-36.2-93.9-26.2-26.2-58-34.4-93.9-36.2-37-2.1-147.9-2.1-184.9 0-35.8 1.7-67.6 9.9-93.9 36.1s-34.4 58-36.2 93.9c-2.1 37-2.1 147.9 0 184.9 1.7 35.9 9.9 67.7 36.2 93.9s58 34.4 93.9 36.2c37 2.1 147.9 2.1 184.9 0 35.9-1.7 67.7-9.9 93.9-36.2 26.2-26.2 34.4-58 36.2-93.9 2.1-37 2.1-147.8 0-184.8zM398.8 388c-7.8 19.6-22.9 34.7-42.6 42.6-29.5 11.7-99.5 9-132.1 9s-102.7 2.6-132.1-9c-19.6-7.8-34.7-22.9-42.6-42.6-11.7-29.5-9-99.5-9-132.1s-2.6-102.7 9-132.1c7.8-19.6 22.9-34.7 42.6-42.6 29.5-11.7 99.5-9 132.1-9s102.7-2.6 132.1 9c19.6 7.8 34.7 22.9 42.6 42.6 11.7 29.5 9 99.5 9 132.1s2.7 102.7-9 132.1z"
              />
            </svg>
          </a>

          <a
            href="mailto:adm@mobicart.com.br"
            class="py-5 flex items-center justify-between gap-4 group focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent"
          >
            <div class="space-y-0.5">
              <p class="font-display font-semibold text-[length:var(--text-body)] text-ink group-hover:text-gold transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)]">
                Atendimento por e-mail
              </p>
              <p class="text-[length:var(--text-sm)] text-ink-muted">
                adm@mobicart.com.br
              </p>
            </div>
            <svg
              aria-hidden="true"
              class="size-5 fill-ink-muted group-hover:fill-gold transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] shrink-0"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 -960 960 960"
            >
              <path
                d="M160-160q-33 0-56.5-23.5T80-240v-480q0-33 23.5-56.5T160-800h640q33 0 56.5 23.5T880-720v480q0 33-23.5 56.5T800-160H160Zm320-280L160-640v400h640v-400L480-440Zm0-80 320-200H160l320 200ZM160-640v-80 480-400Z"
              />
            </svg>
          </a>

          <div class="py-5 space-y-0.5">
            <p class="font-display font-semibold text-[length:var(--text-body)] text-ink">
              Sede em Gurupi
            </p>
            <p class="text-[length:var(--text-sm)] text-ink-muted">
              Rua Antônio De Almeida Veras N.476 Qd. 01 Lt. 13, Alto da Boa Vista, CEP 77.425-340, Gurupi - TO.
            </p>
          </div>
        </div>
      </div>

      <!-- Legal Row -->
      <div class="border-t border-hairline pt-8 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 text-[length:var(--text-sm)] text-ink-muted tabular-nums">
        <p>MOBI CART · CNPJ 46.518.0001/0001-23</p>
        <p>© 2026 Mobicart. Todos os direitos reservados.</p>
      </div>
    </div>
  </footer>
</template>
