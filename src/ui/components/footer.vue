<script setup lang="ts"></script>

<template>
  <footer class="w-full bg-canvas">
    <div class="max-w-6xl mx-auto px-5 sm:px-8 py-14 sm:py-16 space-y-10">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-8">
        <div class="space-y-2">
          <p class="font-display font-bold text-[length:var(--text-body)] text-ink">
            Mobicart
          </p>
          <p class="text-[length:var(--text-sm)] text-ink-muted tabular-nums">
            MOBI CART · CNPJ 46.518.0001/0001-23 · Contato: +55 (63) 98404-1219
          </p>
        </div>

        <div class="flex items-center gap-6">
          <a
            href="https://www.instagram.com/mobicart.app/"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Instagram da Mobicart"
            class="inline-flex items-center gap-2 text-[length:var(--text-sm)] font-medium text-ink-muted hover:text-amber-warm transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-sm"
          >
            <svg
              aria-hidden="true"
              class="size-5 fill-current"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 0 448 512"
            >
              <path
                d="M224.1 141c-63.6 0-114.9 51.3-114.9 114.9s51.3 114.9 114.9 114.9S339 319.5 339 255.9 287.7 141 224.1 141zm0 189.6c-41.1 0-74.7-33.5-74.7-74.7s33.5-74.7 74.7-74.7 74.7 33.5 74.7 74.7-33.6 74.7-74.7 74.7zm146.4-194.3c0 14.9-12 26.8-26.8 26.8-14.9 0-26.8-12-26.8-26.8s12-26.8 26.8-26.8 26.8 12 26.8 26.8zm76.1 27.2c-1.7-35.9-9.9-67.7-36.2-93.9-26.2-26.2-58-34.4-93.9-36.2-37-2.1-147.9-2.1-184.9 0-35.8 1.7-67.6 9.9-93.9 36.1s-34.4 58-36.2 93.9c-2.1 37-2.1 147.9 0 184.9 1.7 35.9 9.9 67.7 36.2 93.9s58 34.4 93.9 36.2c37 2.1 147.9 2.1 184.9 0 35.9-1.7 67.7-9.9 93.9-36.2 26.2-26.2 34.4-58 36.2-93.9 2.1-37 2.1-147.8 0-184.8zM398.8 388c-7.8 19.6-22.9 34.7-42.6 42.6-29.5 11.7-99.5 9-132.1 9s-102.7 2.6-132.1-9c-19.6-7.8-34.7-22.9-42.6-42.6-11.7-29.5-9-99.5-9-132.1s-2.6-102.7 9-132.1c7.8-19.6 22.9-34.7 42.6-42.6 29.5-11.7 99.5-9 132.1-9s102.7-2.6 132.1 9c19.6 7.8 34.7 22.9 42.6 42.6 11.7 29.5 9 99.5 9 132.1s2.7 102.7-9 132.1z"
              />
            </svg>
            <span>Instagram</span>
          </a>

          <a
            href="mailto:adm@mobicart.com.br"
            aria-label="Enviar e-mail para adm@mobicart.com.br"
            class="inline-flex items-center gap-2 text-[length:var(--text-sm)] font-medium text-ink-muted hover:text-amber-warm transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-sm"
          >
            <svg
              aria-hidden="true"
              class="size-5 fill-current"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 -960 960 960"
            >
              <path
                d="M160-160q-33 0-56.5-23.5T80-240v-480q0-33 23.5-56.5T160-800h640q33 0 56.5 23.5T880-720v480q0 33-23.5 56.5T800-160H160Zm320-280L160-640v400h640v-400L480-440Zm0-80 320-200H160l320 200ZM160-640v-80 480-400Z"
              />
            </svg>
            <span>E-mail</span>
          </a>

          <a
            href="tel:+5563984041219"
            aria-label="Ligar para +55 (63) 98404-1219"
            class="inline-flex items-center gap-2 text-[length:var(--text-sm)] font-medium text-ink-muted hover:text-amber-warm transition-colors duration-200 ease-[cubic-bezier(0.22,1,0.36,1)] focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-accent rounded-sm"
          >
            <svg
              aria-hidden="true"
              class="size-5 fill-current"
              xmlns="http://www.w3.org/2000/svg"
              viewBox="0 -960 960 960"
            >
              <path
                d="M798-120q-125 0-247-54.5T329-329Q229-429 174.5-551T120-798q0-18 12-30t30-12h162q14 0 25 9.5t13 22.5l26 140q2 16-1 27t-11 19l-97 98q20 37 47.5 71.5T387-386q31 31 65 57.5t72 48.5l94-94q9-9 23.5-13.5T670-390l138 28q14 4 23 14.5t9 23.5v162q0 18-12 30t-30 12ZM241-600l66-66-17-94h-89q5 41 14 81t26 79Zm358 358q39 17 79.5 27t81.5 13v-88l-94-19-67 67ZM241-600Zm358 358Z"
              />
            </svg>
            <span>Telefone</span>
          </a>
        </div>
      </div>

      <div class="border-t border-hairline pt-8 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 text-[length:var(--text-sm)] text-ink-muted">
        <p>
          Rua Antônio De Almeida Veras N.476 Qd. 01 Lt. 13, Alto da Boa Vista, CEP 77.425-340, Gurupi - TO.
        </p>
        <p class="shrink-0 tabular-nums">
          © 2026 Mobicart. Todos os direitos reservados.
        </p>
      </div>
    </div>
  </footer>
</template>
