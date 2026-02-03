<script setup lang="ts">
</script>

<template>
  <div class="flex min-h-screen bg-[#0F1419] font-sans text-gray-100">
    <!-- Left Side - News Carousel -->
    <div class="hidden w-1/2 lg:block relative">
      <NewsCarousel />
      <!-- Logo overlay on top left -->
      <!-- Only if we want the logo to be fixed on the image side as well, or we can just have it on the form side. 
           The mock shows "DailyBrief" on the dark side (right).
      -->
    </div>

    <!-- Right Side - Content/Form -->
    <div class="flex w-full flex-col justify-center px-8 lg:w-1/2 lg:px-24 xl:px-32">
        <header class="absolute top-8 right-8 lg:right-12 flex w-full justify-between lg:w-auto lg:block">
            <!-- Mobile Logo visible only on small screens if needed, but design implies right side is main -->
        </header>

        <div class="absolute top-8 left-8 lg:left-auto lg:right-auto flex items-center space-x-2 text-xl font-bold tracking-tight">
             <div class="bg-blue-600 p-1 rounded-sm">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z"></path></svg>
             </div>
             <span>DailyBrief</span>
        </div>

        <div class="absolute top-8 right-8">
            <NuxtLink to="/support" class="text-sm text-gray-400 hover:text-white transition-colors">Help & Support</NuxtLink>
        </div>
        
        <main class="w-full max-w-md mx-auto">
            <slot />
        </main>
    </div>
  </div>
</template>
