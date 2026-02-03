<script setup lang="ts">
definePageMeta({
  layout: 'auth'
})

const email = ref('')
const emailSent = ref(false)

const handleRecovery = () => {
    // Implement recovery logic here
    console.log('Recovery email sent to:', email.value)
    emailSent.value = true
}
</script>

<template>
  <div class="w-full">
    <div v-if="!emailSent">
      <h1 class="mb-2 text-4xl font-serif text-white">Reset Password</h1>
      <p class="mb-8 text-gray-400">Enter your email address and we'll send you instructions to reset your password.</p>
      
      <form @submit.prevent="handleRecovery" class="space-y-6">
        <!-- Email Input -->
        <div>
          <label for="recovery-email" class="mb-2 block text-sm font-semibold text-gray-200">Email Address</label>
          <input
            id="recovery-email"
            v-model="email"
            type="email"
            placeholder="name@example.com"
            class="w-full rounded-lg bg-[#1E2732] border border-transparent px-4 py-3 text-white placeholder-gray-500 transition-colors focus:border-blue-500 focus:outline-none focus:ring-1 focus:ring-blue-500"
            required
          />
        </div>

        <!-- Submit Button -->
        <button
          type="submit"
          class="flex w-full items-center justify-center rounded-lg bg-blue-600 px-4 py-3 text-sm font-semibold text-white transition-all hover:bg-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-gray-900"
        >
          Send Recovery Email
        </button>

        <!-- Back to Login -->
        <div class="text-center text-sm">
          <NuxtLink to="/login" class="flex items-center justify-center font-medium text-gray-400 hover:text-white transition-colors">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="mr-2 h-4 w-4">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.5 19.5L3 12m0 0l7.5-7.5M3 12h18" />
            </svg>
            Back to Sign In
          </NuxtLink>
        </div>
      </form>
    </div>

    <!-- Success State -->
    <div v-else class="text-center">
        <div class="mx-auto mb-6 flex h-16 w-16 items-center justify-center rounded-full bg-green-900/30">
             <svg class="h-8 w-8 text-green-500" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
        </div>
        <h2 class="mb-4 text-2xl font-serif text-white">Check your email</h2>
        <p class="mb-8 text-gray-400">
            We've sent password reset instructions to <span class="text-white font-medium">{{ email }}</span>.
        </p>
        <button
          @click="emailSent = false; email = ''"
          class="w-full rounded-lg border border-gray-600 px-4 py-3 text-sm font-semibold text-white transition-all hover:bg-gray-800"
        >
          Try another email
        </button>
        <div class="mt-6">
           <NuxtLink to="/login" class="font-medium text-blue-500 hover:text-blue-400">Skip, I remembered my password</NuxtLink>
        </div>
    </div>
  </div>
</template>
