<script setup lang="ts">
const newsItems = [
  {
    id: 1,
    title: 'Global Markets Rally as Tech Sector Rebounds',
    description: 'Investors are optimistic following the latest quarterly reports from major industry leaders, signaling a strong recovery ahead.',
    image: 'https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?q=80&w=2070&auto=format&fit=crop',
    time: '2 hours ago',
    tag: 'MARKET WATCH'
  },
  {
    id: 2,
    title: 'New AI Breakthroughs in Healthcare',
    description: 'Revolutionary algorithms are helping doctors diagnose rare diseases with unprecedented accuracy.',
    image: 'https://images.unsplash.com/photo-1576091160399-112ba8d25d1d?q=80&w=2070&auto=format&fit=crop',
    time: '4 hours ago',
    tag: 'TECHNOLOGY'
  },
  {
    id: 3,
    title: 'Sustainable Energy Goals for 2030',
    description: 'World leaders gather to discuss ambitious targets for reducing carbon emissions and promoting green energy.',
    image: 'https://images.unsplash.com/photo-1473341304170-971dccb5ac1e?q=80&w=2070&auto=format&fit=crop',
    time: '6 hours ago',
    tag: 'ENVIRONMENT'
  }
]

const currentIndex = ref(0)
let intervalId: number | undefined

const nextSlide = () => {
  currentIndex.value = (currentIndex.value + 1) % newsItems.length
}

const setSlide = (index: number) => {
  currentIndex.value = index
  resetInterval()
}

const resetInterval = () => {
  clearInterval(intervalId)
  intervalId = window.setInterval(nextSlide, 5000)
}

onMounted(() => {
  intervalId = window.setInterval(nextSlide, 5000)
})

onUnmounted(() => {
  clearInterval(intervalId)
})
</script>

<template>
  <div class="relative h-full w-full overflow-hidden bg-gray-900 text-white">
    <TransitionGroup name="fade">
      <div
        v-for="(item, index) in newsItems"
        v-show="currentIndex === index"
        :key="item.id"
        class="absolute inset-0 h-full w-full"
      >
        <img
          :src="item.image"
          :alt="item.title"
          class="h-full w-full object-cover opacity-60"
        />
        <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/40 to-transparent"></div>
        
        <div class="absolute bottom-0 left-0 right-0 p-12">
          <div class="mb-4 flex items-center space-x-3">
            <span class="rounded bg-blue-600 px-2 py-1 text-xs font-bold uppercase tracking-wider text-white">
              {{ item.tag }}
            </span>
            <span class="text-sm text-gray-300">{{ item.time }}</span>
          </div>
          
          <h2 class="mb-4 text-4xl font-serif font-medium leading-tight text-white">
            {{ item.title }}
          </h2>
          
          <p class="mb-8 max-w-lg text-lg text-gray-300 leading-relaxed">
            {{ item.description }}
          </p>

          <div class="flex space-x-2">
            <button
              v-for="(_, idx) in newsItems"
              :key="idx"
              @click="setSlide(idx)"
              class="h-1.5 rounded-full transition-all duration-300"
              :class="currentIndex === idx ? 'w-8 bg-white' : 'w-2 bg-white/40 hover:bg-white/60'"
              :aria-label="'Go to slide ' + (idx + 1)"
            ></button>
          </div>
        </div>
      </div>
    </TransitionGroup>
  </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.7s ease-in-out;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>
