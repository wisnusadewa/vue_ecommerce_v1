<script setup lang="ts">
import { Motion } from 'motion-v'
import { Search, ShoppingBag, Mail, Plus, ArrowRight, ShoppingCart } from 'lucide-vue-next'
import ProductLabel from './common/ProductLabel.vue'
</script>

<template>
  <div
    class="min-h-screen w-full flex items-center justify-center p-3 sm:p-4 md:p-8 overflow-hidden bg-[#050505]"
  >
    <!-- Background Ambient Glow -->
    <div class="fixed inset-0 pointer-events-none">
      <div
        class="absolute top-[-10%] left-[-10%] w-[40%] h-[40%] bg-orange-500/10 blur-[120px] rounded-full"
      />
      <div
        class="absolute bottom-[-10%] right-[-10%] w-[40%] h-[40%] bg-blue-500/10 blur-[120px] rounded-full"
      />
    </div>

    <Motion
      :initial="{ opacity: 0, scale: 0.95 }"
      :animate="{ opacity: 1, scale: 1 }"
      :transition="{ duration: 0.8, ease: 'easeOut' }"
      class="relative w-full max-w-6xl aspect-[16/10] sm:aspect-[16/9] md:aspect-[16/9] bg-white rounded-[20px] sm:rounded-[30px] md:rounded-[40px] overflow-hidden shadow-2xl flex flex-col"
    >
      <!-- Main Content Area (Dark Inner) -->
      <div
        class="absolute inset-[8px] sm:inset-[10px] md:inset-[12px] bg-[#0a0a0a] rounded-[20px] sm:rounded-[26px] md:rounded-[32px] overflow-hidden flex flex-col"
      >
        <!-- Header -->
        <header class="relative z-30 flex items-center justify-between p-3 sm:p-5 md:p-8">
          <Motion
            :initial="{ x: -20, opacity: 0 }"
            :animate="{ x: 0, opacity: 1 }"
            class="flex items-center gap-1.5 sm:gap-2"
          >
            <div
              class="w-6 h-6 sm:w-7 sm:h-7 md:w-8 md:h-8 bg-white rounded-lg flex items-center justify-center"
            >
              <div class="w-3 h-3 sm:w-3.5 sm:h-3.5 md:w-4 md:h-4 bg-black rounded-sm rotate-45" />
            </div>
            <span
              class="text-base text-white sm:text-lg md:text-xl font-black tracking-tighter italic"
              >Beanwear.labs</span
            >
          </Motion>

          <div class="flex items-center gap-2 sm:gap-3 md:gap-4">
            <button
              class="w-8 h-8 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-white/10 transition-colors"
            >
              <Search :size="16" />
            </button>
            <button
              class="w-8 h-8 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full border border-white/10 flex items-center justify-center hover:bg-white/10 transition-colors"
            >
              <ShoppingBag :size="16" />
            </button>
            <RouterLink to="/products" custom v-slot="{ navigate }">
              <button
                @click="navigate"
                class="hidden sm:inline-flex cursor-pointer px-4 py-2.5 sm:px-5 sm:py-3 md:px-6 md:py-4 rounded-full bg-white text-black text-[10px] sm:text-xs font-bold uppercase tracking-widest items-center gap-1.5 sm:gap-2 hover:bg-gray-200 transition-colors"
              >
                <ShoppingCart :size="14" />
                <span class="hidden md:inline">our products</span>
              </button>
            </RouterLink>
          </div>
        </header>

        <!-- Hero Image Section -->
        <div class="relative flex-1 flex items-center justify-center">
          <Motion
            :initial="{ opacity: 0, y: 40 }"
            :animate="{ opacity: 1, y: 0 }"
            :transition="{ delay: 0.3, duration: 1 }"
            class="relative h-full w-full flex items-center justify-center"
          >
            <img
              src="https://picsum.photos/seed/cyberpunk-fashion/1200/800"
              alt="Cyberpunk Fashion"
              class="h-full w-full object-cover opacity-60 mix-blend-luminosity"
              referrerPolicy="no-referrer"
            />
            <div
              class="absolute inset-0 bg-gradient-to-t from-[#0a0a0a] via-transparent to-transparent"
            />

            <!-- Product Labels -->
            <ProductLabel x="25%" y="35%" label="NEUROVIDE MX-1" price="230" side="left" />
            <ProductLabel x="70%" y="45%" label="VOIDBLADE" price="120" />
            <ProductLabel x="75%" y="65%" label="SHADOW CIRCUIT JACKET" price="450" />
          </Motion>

          <!-- Main Typography -->
          <div
            class="absolute bottom-8 sm:bottom-10 md:bottom-12 left-3 sm:left-8 md:left-12 z-30 max-w-xl"
          >
            <Motion
              :initial="{ y: 40, opacity: 0 }"
              :animate="{ y: 0, opacity: 1 }"
              :transition="{ delay: 0.5, duration: 0.8 }"
              class="text-3xl sm:text-5xl md:text-6xl lg:text-7xl font-black leading-[0.9] tracking-tighter uppercase italic"
            >
              <h1>
                Future <br />
                Fashion, <br />
                Redefined.
              </h1>
            </Motion>
          </div>
        </div>
      </div>

      <!-- Inset Card (Bottom Right) with Concave Frame Effect -->
      <div
        class="absolute bottom-[8px] sm:bottom-[10px] md:bottom-[12px] right-[8px] sm:right-[10px] md:right-[12px] z-40 flex items-end justify-end"
      >
        <!-- Concave Corner 1 (Top-Right Junction) -->
        <!-- <div
          class="absolute -top-4 sm:-top-6 md:-top-8 right-0 w-4 h-4 sm:w-6 sm:h-6 md:w-8 md:h-8 bg-white overflow-hidden"
        >
          <div class="w-full h-full bg-[#0a0a0a] rounded-br-full" />
        </div> -->

        <!-- Concave Corner 2 (Bottom-Left Junction) -->
        <!-- <div
          class="absolute bottom-0 -left-4 sm:-left-6 md:-left-8 w-4 h-4 sm:w-6 sm:h-6 md:w-8 md:h-8 bg-white overflow-hidden"
        >
          <div class="w-full h-full bg-[#0a0a0a] rounded-br-full" />
        </div> -->

        <!-- The Card Itself -->
        <Motion
          :initial="{ opacity: 0, scale: 0.9 }"
          :animate="{ opacity: 1, scale: 1 }"
          :transition="{ delay: 0.7, duration: 0.5 }"
          class="relative w-35 sm:w-45 md:w-55 h-35 sm:h-41.25 md:h-47.5 bg-white rounded-tl-[20px] sm:rounded-tl-[30px] rounded-br-[15px] sm:rounded-br-[30px] md:rounded-tl-[40px] p-2 sm:p-2.5 md:p-3 flex flex-col gap-2 sm:gap-2.5 md:gap-3 shadow-[-10px_-10px_30px_rgba(0,0,0,0.3)]"
        >
          <div
            class="relative flex-1 rounded-[12px] sm:rounded-[18px] md:rounded-3xl overflow-hidden group cursor-pointer"
          >
            <img
              src="https://picsum.photos/seed/cyber-red/400/400"
              alt="Crimson Phantom"
              class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
              referrerPolicy="no-referrer"
            />
            <div
              class="absolute inset-0 bg-black/10 group-hover:bg-transparent transition-colors"
            />
          </div>

          <div class="flex items-center justify-between px-1.5 sm:px-2 md:px-2 pb-0.5 sm:pb-1">
            <div class="flex flex-col">
              <span
                class="text-[7px] sm:text-[8px] md:text-[9px] uppercase font-bold text-black/40 tracking-widest"
                >Crimson Phantom</span
              >
              <span class="text-[11px] sm:text-[12px] md:text-[14px] font-black text-black"
                >$450</span
              >
            </div>
            <button
              class="w-7 h-7 sm:w-8 sm:h-8 md:w-9 md:h-9 rounded-full bg-black text-white flex items-center justify-center hover:scale-110 transition-transform active:scale-95"
            >
              <Plus :size="14" />
            </button>
          </div>
        </Motion>
      </div>

      <!-- Outer Frame Details -->
      <div
        class="absolute top-6 left-1/2 -translate-x-1/2 w-12 h-1 bg-gray-200 rounded-full opacity-20"
      />
    </Motion>

    <!-- Footer / Social -->
    <Motion
      :initial="{ opacity: 0 }"
      :animate="{ opacity: 1 }"
      :transition="{ delay: 1.2 }"
      class="fixed bottom-4 sm:bottom-6 md:bottom-8 left-1/2 -translate-x-1/2 flex items-center gap-2 sm:gap-3 md:gap-4 px-4 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-full glass-panel"
    >
      <div
        class="w-5 h-5 sm:w-6 sm:h-6 md:w-6 md:h-6 rounded-full overflow-hidden border border-white/20"
      >
        <img
          src="https://picsum.photos/seed/avatar/100/100"
          alt="Avatar"
          referrerPolicy="no-referrer"
        />
      </div>
      <span
        class="text-[9px] sm:text-[10px] md:text-[10px] uppercase tracking-widest font-bold text-white/60"
        >Follow for more</span
      >
      <ArrowRight :size="12" class="text-white/40" />
    </Motion>
  </div>
</template>
