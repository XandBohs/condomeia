<script setup>
import WhatsAppCTA from './components/ui/WhatsAppCTA.vue'
</script>

<template>
  <main class="relative min-h-screen overflow-hidden px-4 py-6 text-slate-100 sm:px-6 lg:px-8">
    <div class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_top,_rgba(245,185,39,0.18),_transparent_28%),radial-gradient(circle_at_20%_20%,_rgba(14,165,233,0.18),_transparent_24%),linear-gradient(180deg,_rgba(9,15,28,0.2),_rgba(9,15,28,0.9))]" />
    <div class="pointer-events-none absolute -left-12 top-24 h-40 w-40 rounded-[2.25rem] border border-amber-300/25 bg-amber-300/8 [clip-path:polygon(25%_0%,75%_0%,100%_50%,75%_100%,25%_100%,0%_50%)]" />
    <div class="pointer-events-none absolute right-[-3rem] top-16 h-56 w-56 rounded-[2.75rem] border border-sky-300/20 bg-sky-300/5 [clip-path:polygon(25%_0%,75%_0%,100%_50%,75%_100%,25%_100%,0%_50%)]" />
    <div class="pointer-events-none absolute bottom-0 left-1/2 h-72 w-[36rem] -translate-x-1/2 rounded-full bg-amber-300/10 blur-3xl" />

    <section class="relative mx-auto flex min-h-[calc(100vh-3rem)] w-full max-w-6xl flex-col gap-8">
      <header class="animate-rise flex items-center justify-between gap-4 border-b border-white/10 pb-4">
        <div class="flex items-center gap-3">
          <div class="grid h-11 w-11 place-items-center rounded-2xl border border-amber-300/30 bg-white/5 shadow-lg shadow-amber-400/10">
            <img
              src="/logo.png"
              alt="Condomeia"
              class="h-8 w-8"
            />
          </div>
          <div>
            <p class="text-xs font-semibold uppercase tracking-[0.32em] text-amber-300/80">
              Condomeia
            </p>
            <p class="text-sm text-slate-400">Unindo forças em colmeias de concreto</p>
          </div>
        </div>

        <span class="rounded-full border border-white/10 bg-white/5 px-3 py-1 text-xs font-medium text-slate-300">
          MVP em construção
        </span>
      </header>

      <div class="grid flex-1 items-center gap-8 lg:grid-cols-[1.15fr_0.85fr]">
        <section class="flex flex-col gap-8">
          <div class="animate-rise max-w-3xl space-y-5" style="animation-delay: 90ms;">
            <p class="inline-flex items-center gap-2 rounded-full border border-amber-300/20 bg-amber-300/10 px-4 py-2 text-xs font-semibold uppercase tracking-[0.28em] text-amber-200">
              Condominios mais colaborativos
            </p>

            <h1 class="text-4xl font-semibold tracking-tight text-white sm:text-5xl lg:text-6xl">
              Transforme moradores em uma
              <span class="text-amber-300">força coletiva</span>
              organizada.
            </h1>

            <p class="max-w-2xl text-base leading-8 text-slate-300 sm:text-lg">
              Condomeia nasce da fusão entre condominio e colmeia. A proposta e simples:
              trazer a inteligência de uma comunidade que coopera para o centro da vida
              em condominio, com votações, sugestões e reclamações em uma experiência clara,
              mobile-first e feita para evoluir.
            </p>
          </div>

          <div class="animate-rise flex flex-col gap-3 sm:flex-row" style="animation-delay: 150ms;">
            <a
              class="inline-flex items-center justify-center rounded-full bg-amber-300 px-5 py-3 font-semibold text-slate-950 transition hover:bg-amber-200"
              href="#conceito"
            >
              Conhecer o conceito
            </a>
            <a
              class="inline-flex items-center justify-center rounded-full border border-white/12 bg-white/5 px-5 py-3 font-semibold text-white transition hover:border-amber-300/30 hover:bg-white/10"
              href="#solucao"
            >
              Ver a solução
            </a>
          </div>

          <div class="animate-rise grid gap-4 sm:grid-cols-3" style="animation-delay: 210ms;">
            <article class="hex-card">
              <div class="hex-icon amber">
                <svg viewBox="0 0 24 24" aria-hidden="true" class="h-5 w-5">
                  <path d="M4 12h16" />
                  <path d="M7 8.5L12 4l5 4.5V18l-5 2-5-2z" />
                </svg>
              </div>
              <p class="hex-label">Participação</p>
              <p class="hex-value">Votações mais claras</p>
            </article>
            <article class="hex-card">
              <div class="hex-icon sky">
                <svg viewBox="0 0 24 24" aria-hidden="true" class="h-5 w-5">
                  <path d="M4 7.5A2.5 2.5 0 016.5 5h11A2.5 2.5 0 0120 7.5v7A2.5 2.5 0 0117.5 17H10l-4 3v-3H6.5A2.5 2.5 0 014 14.5z" />
                  <path d="M8 9h8M8 12h5" />
                </svg>
              </div>
              <p class="hex-label">Comunidade</p>
              <p class="hex-value">Ideias que circulam</p>
            </article>
            <article class="hex-card">
              <div class="hex-icon smoke">
                <svg viewBox="0 0 24 24" aria-hidden="true" class="h-5 w-5">
                  <path d="M12 3l7 4v10l-7 4-7-4V7z" />
                  <path d="M9 12l2 2 4-5" />
                </svg>
              </div>
              <p class="hex-label">Governança</p>
              <p class="hex-value">Decisões com rastreio</p>
            </article>
          </div>
        </section>

        <aside class="animate-rise grid gap-4" style="animation-delay: 180ms;">
          <article class="rounded-[1.75rem] border border-white/10 bg-slate-950/55 p-5 shadow-2xl shadow-black/35 backdrop-blur">
            <p class="text-xs font-semibold uppercase tracking-[0.3em] text-sky-300/80">A licao das abelhas</p>
            <div class="mt-4 grid gap-4">
              <div class="mini-panel amber">
                <div class="mini-panel-icon">
                  <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M12 3l7 4v10l-7 4-7-4V7z" />
                    <path d="M8.5 10h7M8.5 13h7" />
                  </svg>
                </div>
                <div>
                  <p class="font-semibold text-white">Cada morador conta</p>
                  <p class="mt-2 text-sm leading-6 text-slate-300">
                    Assim como numa colmeia, o valor real esta na cooperação entre as partes.
                  </p>
                </div>
              </div>

              <div class="mini-panel sky">
                <div class="mini-panel-icon">
                  <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M4 7.5A2.5 2.5 0 016.5 5h11A2.5 2.5 0 0120 7.5v7A2.5 2.5 0 0117.5 17H10l-4 3v-3H6.5A2.5 2.5 0 014 14.5z" />
                  </svg>
                </div>
                <div>
                  <p class="font-semibold text-white">O coletivo decide melhor</p>
                  <p class="mt-2 text-sm leading-6 text-slate-300">
                    Votações, sugestões e reclamações centralizam a voz da comunidade.
                  </p>
                </div>
              </div>

              <div class="mini-panel neutral">
                <div class="mini-panel-icon">
                  <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M12 3l7 4v10l-7 4-7-4V7z" />
                    <path d="M9 12l2 2 4-5" />
                  </svg>
                </div>
                <div>
                  <p class="font-semibold text-white">Tecnologia com confiança</p>
                  <p class="mt-2 text-sm leading-6 text-slate-300">
                    Uma base moderna para organizar informação sem perder simplicidade.
                  </p>
                </div>
              </div>
            </div>
          </article>

          <article class="rounded-[1.75rem] border border-amber-300/20 bg-gradient-to-br from-amber-300/15 via-white/5 to-sky-300/10 p-5 shadow-2xl shadow-black/35 backdrop-blur">
            <p class="text-xs font-semibold uppercase tracking-[0.3em] text-amber-200">Identidade visual</p>
            <div class="mt-4 flex items-start gap-4">
              <div class="hive-mark">
                <div class="hive-mark-inner">
                  <svg viewBox="0 0 48 48" aria-hidden="true" class="h-8 w-8">
                    <path d="M24 6l13 7.5v15L24 36l-13-7.5v-15z" />
                    <path d="M16.5 21.5h15M16.5 27h10" />
                  </svg>
                </div>
              </div>
              <div>
                <p class="text-lg font-semibold text-white">Hexagonos, ouro e azul escuro</p>
                <p class="mt-2 text-sm leading-6 text-slate-300">
                  Favos como linguagem de interface, amarelo para energia coletiva e azul
                  escuro para tecnologia, seguranca e base institucional.
                </p>
              </div>
            </div>
          </article>
        </aside>
      </div>

      <section id="conceito" class="grid gap-4 border-t border-white/10 pt-8 md:grid-cols-3">
        <article class="feature-card animate-rise" style="animation-delay: 80ms;">
          <div class="feature-icon amber">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M12 3l7 4v10l-7 4-7-4V7z" />
              <path d="M8 10h8M8 13h5" />
            </svg>
          </div>
          <p class="feature-kicker">Origem do nome</p>
          <h2 class="feature-title">Condominio + colmeia</h2>
          <p class="feature-copy">
            Uma fusão direta entre dois mundos que compartilham a mesma ideia:
            viver junto, colaborar e manter a estrutura funcionando.
          </p>
        </article>

        <article class="feature-card animate-rise" style="animation-delay: 140ms;">
          <div class="feature-icon sky">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M4 7.5A2.5 2.5 0 016.5 5h11A2.5 2.5 0 0120 7.5v7A2.5 2.5 0 0117.5 17H10l-4 3v-3H6.5A2.5 2.5 0 014 14.5z" />
            </svg>
          </div>
          <p class="feature-kicker">Propósito</p>
          <h2 class="feature-title">Centralizar a força coletiva</h2>
          <p class="feature-copy">
            O sistema inspira o morador a participar ativamente da vida do condominio,
            transformando opinião em ação e ação em melhoria.
          </p>
        </article>

        <article class="feature-card animate-rise" style="animation-delay: 200ms;">
          <div class="feature-icon smoke">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M12 3l7 4v10l-7 4-7-4V7z" />
              <path d="M9 12l2 2 4-5" />
            </svg>
          </div>
          <p class="feature-kicker">Resultado</p>
          <h2 class="feature-title">Comunidade mais viva</h2>
          <p class="feature-copy">
            Menos isolamento, mais transparência e uma experiência que valoriza o bem
            comum sem sacrificar a simplicidade.
          </p>
        </article>
      </section>

      <section id="solucao" class="grid gap-4 pb-2 md:grid-cols-[0.95fr_1.05fr]">
        <article class="animate-rise rounded-[1.75rem] border border-white/10 bg-white/5 p-6 backdrop-blur" style="animation-delay: 100ms;">
          <p class="text-xs font-semibold uppercase tracking-[0.3em] text-sky-300/80">O que o Condomeia vai entregar</p>
          <h2 class="mt-3 text-2xl font-semibold text-white">Uma base para decisão compartilhada</h2>
          <ul class="mt-5 space-y-3 text-sm leading-6 text-slate-300">
            <li>Votações para envolver moradores nas decisões do dia a dia.</li>
            <li>Sugestões para capturar ideias com fluxo claro de resposta.</li>
            <li>Reclamações com visibilidade controlada e respeito à privacidade.</li>
            <li>Estrutura pronta para evoluir sem complicar a experiência.</li>
          </ul>
        </article>

        <article class="animate-rise rounded-[1.75rem] border border-amber-300/20 bg-slate-950/60 p-6 shadow-2xl shadow-black/35 backdrop-blur" style="animation-delay: 160ms;">
          <p class="text-xs font-semibold uppercase tracking-[0.3em] text-amber-200">Mensagem da marca</p>
          <blockquote class="mt-4 text-xl leading-9 text-white sm:text-2xl">
            Condomeia: porque viver em comunidade é construir o futuro juntos,
            celula por celula.
          </blockquote>
          <p class="mt-4 max-w-xl text-sm leading-6 text-slate-300">
            Uma plataforma desenhada para condominios que desejam mais colaboração,
            mais clareza e uma interface que faz sentido em qualquer tela.
          </p>
        </article>
      </section>
    </section>
  </main>

  <WhatsAppCTA />
</template>
