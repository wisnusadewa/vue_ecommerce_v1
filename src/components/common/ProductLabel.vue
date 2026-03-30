<script setup lang="ts">
import { Motion } from 'motion-v'

interface Props {
  x: string
  y: string
  label: string
  price: string
  side?: 'left' | 'right'
}

const props = withDefaults(defineProps<Props>(), {
  side: 'right',
})
</script>

<template>
  <Motion
    :initial="{ opacity: 0, scale: 0.8 }"
    :animate="{ opacity: 1, scale: 1 }"
    :transition="{ delay: 1, duration: 0.5 }"
    class="absolute z-20 flex items-center gap-2 sm:gap-3"
    :style="{
      left: x,
      top: y,
      transform: side === 'left' ? 'translateX(-100%)' : 'none',
    }"
  >
    <template v-if="side === 'right'">
      <div
        class="w-1.5 h-1.5 sm:w-2 sm:h-2 rounded-full bg-white shadow-[0_0_10px_rgba(255,255,255,0.8)]"
      />
    </template>
    <div
      :class="`flex flex-col ${side === 'left' ? 'items-end text-right' : 'items-start text-left'}`"
    >
      <span
        class="text-[8px] sm:text-[9px] md:text-[10px] uppercase tracking-[0.2em] text-white/50 font-medium"
      >
        {{ label }}
      </span>
      <span class="text-[10px] sm:text-[11px] md:text-xs font-bold tracking-wider"
        >${{ price }}</span
      >
    </div>
    <template v-if="side === 'left'">
      <div
        class="w-1.5 h-1.5 sm:w-2 sm:h-2 rounded-full bg-white shadow-[0_0_10px_rgba(255,255,255,0.8)]"
      />
    </template>

    <!-- Connector Line -->
    <div
      :class="`absolute top-1/2 h-[1px] bg-white/20 w-8 sm:w-10 md:w-12 ${side === 'right' ? 'left-[-32px] sm:left-[-40px] md:left-[-48px]' : 'right-[-32px] sm:right-[-40px] md:right-[-48px]'}`"
    />
  </Motion>
</template>
