<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const phrases = ['Ficou interessado?', 'Nossa proposta faz sentido para você?']
const isVisible = ref(false)
const displayedText = ref('')
const currentPhraseIndex = ref(0)
const isDeleting = ref(false)

const timers = new Set()

const schedule = (callback, delay) => {
  const timer = window.setTimeout(() => {
    timers.delete(timer)
    callback()
  }, delay)

  timers.add(timer)
  return timer
}

const clearTimers = () => {
  timers.forEach((timer) => window.clearTimeout(timer))
  timers.clear()
}

const runTypewriter = () => {
  const phrase = phrases[currentPhraseIndex.value]
  const typingSpeed = 80
  const erasingSpeed = 40

  if (!isDeleting.value && displayedText.value.length < phrase.length) {
    displayedText.value = phrase.slice(0, displayedText.value.length + 1)
    schedule(runTypewriter, typingSpeed)
    return
  }

  if (!isDeleting.value) {
    schedule(() => {
      isDeleting.value = true
      runTypewriter()
    }, 1500)
    return
  }

  if (displayedText.value.length > 0) {
    displayedText.value = phrase.slice(0, displayedText.value.length - 1)
    schedule(runTypewriter, erasingSpeed)
    return
  }

  isDeleting.value = false
  currentPhraseIndex.value = (currentPhraseIndex.value + 1) % phrases.length
  schedule(runTypewriter, 400)
}

onMounted(() => {
  isVisible.value = true
  runTypewriter()
})

onUnmounted(() => {
  clearTimers()
})
</script>

<template>
  <div class="fixed bottom-6 right-6 z-[9999] flex items-center">
    <div
      class="whatsapp-bubble mr-3 max-w-[12.5rem] rounded-2xl border border-white/10 bg-slate-950/95 px-4 py-3 text-sm leading-6 text-slate-100 shadow-2xl shadow-black/35 backdrop-blur"
      :class="isVisible ? 'opacity-100 translate-x-0' : 'pointer-events-none opacity-0 translate-x-2'"
      aria-hidden="true"
    >
      <p class="font-medium text-white">
        {{ displayedText }}<span class="whatsapp-cursor" aria-hidden="true">|</span>
      </p>
    </div>

    <a
      class="whatsapp-hex flex h-14 w-14 items-center justify-center bg-[#25D366] text-white shadow-lg shadow-black/25 transition-transform duration-200 hover:scale-105 active:scale-95 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-[#25D366]"
      href="https://wa.me/47988377047"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fale conosco no WhatsApp"
    >
      <svg viewBox="0 0 24 24" aria-hidden="true" class="h-7 w-7 fill-current">
        <path
          d="M20.52 3.48A11.8 11.8 0 0 0 12.05 0C5.52 0 .23 5.29.23 11.82c0 2.08.54 4.1 1.56 5.88L0 24l6.45-1.69a11.8 11.8 0 0 0 5.6 1.42h.01c6.53 0 11.82-5.29 11.82-11.82 0-3.16-1.23-6.14-3.36-8.43ZM12.06 21.6h-.01a9.8 9.8 0 0 1-5-1.37l-.36-.21-3.83 1 1.02-3.73-.23-.38a9.8 9.8 0 0 1-1.5-5.19c0-5.4 4.4-9.8 9.82-9.8a9.75 9.75 0 0 1 6.95 2.88 9.75 9.75 0 0 1 2.87 6.93c0 5.42-4.4 9.8-9.73 9.8Zm5.64-7.27c-.31-.16-1.85-.92-2.13-1.02-.29-.1-.5-.16-.71.15-.2.31-.81 1.02-.99 1.23-.18.2-.36.23-.67.08-.31-.16-1.3-.48-2.47-1.54a9.26 9.26 0 0 1-1.7-2.09c-.18-.31-.02-.48.14-.64.15-.15.31-.36.47-.54.16-.18.2-.31.31-.52.1-.2.05-.39-.03-.55-.08-.16-.71-1.7-.97-2.33-.26-.61-.52-.52-.71-.53h-.61c-.2 0-.52.08-.8.39-.28.31-1.07 1.04-1.07 2.54 0 1.5 1.09 2.95 1.25 3.15.16.2 2.17 3.3 5.25 4.63.73.31 1.3.5 1.74.64.73.23 1.39.2 1.91.12.58-.09 1.85-.76 2.11-1.49.26-.73.26-1.35.18-1.49-.08-.15-.28-.23-.59-.39Z"
        />
      </svg>
    </a>
  </div>
</template>

<style scoped>
.whatsapp-hex {
  clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
}

.whatsapp-bubble {
  position: relative;
  transition:
    opacity 220ms ease,
    transform 220ms ease;
}

.whatsapp-bubble::after {
  content: '';
  position: absolute;
  right: -5px;
  top: 50%;
  height: 10px;
  width: 10px;
  transform: translateY(-50%) rotate(45deg);
  border-right: 1px solid rgba(255, 255, 255, 0.1);
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  background: rgba(2, 6, 23, 0.95);
}

.whatsapp-cursor {
  display: inline-block;
  margin-left: 0.05em;
  animation: cursor-blink 1s step-end infinite;
}

@keyframes cursor-blink {
  0%, 49% {
    opacity: 1;
  }
  50%, 100% {
    opacity: 0;
  }
}

@media (prefers-reduced-motion: reduce) {
  .whatsapp-bubble,
  .whatsapp-cursor {
    transition: none;
    animation: none;
  }
}
</style>
