<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const scrolled = ref(false)
const mobileOpen = ref(false)

const handleScroll = () => {
  scrolled.value = window.scrollY > 50
}

onMounted(() => window.addEventListener('scroll', handleScroll))
onUnmounted(() => window.removeEventListener('scroll', handleScroll))

const navLinks = [
  { path: '/', label: 'Home' },
  { path: '/about', label: 'About' },
  { path: '/services', label: 'Services' },
  { path: '/gallery', label: 'Gallery' },
]
</script>

<template>
  <nav :class="[
    'fixed top-0 left-0 right-0 z-50 transition-all duration-500',
    scrolled ? 'bg-[#FAF7F2]/95 backdrop-blur-sm shadow-sm py-3' : 'bg-transparent py-5'
  ]">
    <div class="max-w-6xl mx-auto px-6 flex items-center justify-between">
      <!-- Logo -->
      <RouterLink to="/" class="flex items-center gap-2 group">
        <img src="/logo_black.png" alt="Logo" class="w-10 h-10 object-cover" />
        <div class="flex flex-col items-start">
          <span
            class="font-['Cormorant_Garamond'] text-2xl font-light tracking-[0.15em] text-[#000000] leading-none">Blessing</span>
          <span class="font-['Jost'] text-[9px] tracking-[0.35em] uppercase text-[#C9A96E]">
            Organizer Official</span>
        </div>
      </RouterLink>

      <!-- Desktop Nav -->
      <div class="hidden md:flex items-center gap-8">
        <RouterLink v-for="link in navLinks" :key="link.path" :to="link.path" :class="[
          'font-[\'Jost\'] text-xs tracking-[0.2em] uppercase transition-colors duration-300 relative group',
          route.path === link.path ? 'text-[#9B5A4A]' : 'text-[#6B6560] hover:text-[#9B5A4A]'
        ]">
          {{ link.label }}
          <span :class="[
            'absolute -bottom-1 left-0 h-px bg-[#C9A96E] transition-all duration-300',
            route.path === link.path ? 'w-full' : 'w-0 group-hover:w-full'
          ]"></span>
        </RouterLink>

        <a href="https://wa.me/628567751993" target="_blank"
          class="ml-4 px-6 py-2.5 border border-[#C9A96E] text-[#9B5A4A] font-['Jost'] text-xs tracking-[0.2em] uppercase hover:bg-[#9B5A4A] hover:text-white hover:border-[#9B5A4A] transition-all duration-300">
          Book Now
        </a>
      </div>

      <!-- Mobile Hamburger -->
      <button @click="mobileOpen = !mobileOpen" class="md:hidden flex flex-col gap-1.5 p-2">
        <span
          :class="['block w-6 h-px bg-[#9B5A4A] transition-all duration-300', mobileOpen ? 'rotate-45 translate-y-2.5' : '']"></span>
        <span
          :class="['block w-6 h-px bg-[#9B5A4A] transition-all duration-300', mobileOpen ? 'opacity-0' : '']"></span>
        <span
          :class="['block w-6 h-px bg-[#9B5A4A] transition-all duration-300', mobileOpen ? '-rotate-45 -translate-y-2.5' : '']"></span>
      </button>
    </div>

    <!-- Mobile Menu -->
    <Transition name="mobile-menu">
      <div v-if="mobileOpen" class="md:hidden bg-[#FAF7F2] border-t border-[#E8D5B0] px-6 py-6 flex flex-col gap-5">
        <RouterLink v-for="link in navLinks" :key="link.path" :to="link.path" @click="mobileOpen = false"
          class="font-['Jost'] text-sm tracking-[0.2em] uppercase text-[#6B6560] hover:text-[#9B5A4A] transition-colors">
          {{ link.label }}
        </RouterLink>
      </div>
    </Transition>
  </nav>
</template>

<style scoped>
.mobile-menu-enter-active,
.mobile-menu-leave-active {
  transition: opacity 0.3s, transform 0.3s;
}

.mobile-menu-enter-from,
.mobile-menu-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}
</style>
