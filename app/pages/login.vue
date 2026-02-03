<script setup lang="ts">
definePageMeta({
  layout: 'auth'
})

const email = ref('')
const password = ref('')
const rememberMe = ref(false)
const showPassword = ref(false)

const handleLogin = () => {
    // Implement login logic here
    console.log('Login attempt:', email.value)
}
</script>

<template>
  <div class="w-full">
    <h1 class="mb-2 text-4xl font-serif text-white">Welcome Back</h1>
    <p class="mb-8 text-gray-400">Sign in to your account to continue</p>
    
    <form @submit.prevent="handleLogin" class="space-y-6">
      <!-- Email Input -->
      <div>
        <label for="email" class="mb-2 block text-sm font-semibold text-gray-200">Email Address</label>
        <input
          id="email"
          v-model="email"
          type="email"
          placeholder="name@example.com"
          class="w-full rounded-lg bg-[#1E2732] border border-transparent px-4 py-3 text-white placeholder-gray-500 transition-colors focus:border-blue-500 focus:outline-none focus:ring-1 focus:ring-blue-500"
          required
        />
      </div>

      <!-- Password Input -->
      <div>
        <div class="mb-2 flex items-center justify-between">
          <label for="password" class="text-sm font-semibold text-gray-200">Password</label>
          <NuxtLink to="/recovery" class="text-sm font-medium text-blue-500 hover:text-blue-400">
            Forgot password?
          </NuxtLink>
        </div>
        <div class="relative">
          <input
            id="password"
            v-model="password"
            :type="showPassword ? 'text' : 'password'"
            placeholder="Enter your password"
            class="w-full rounded-lg bg-[#1E2732] border border-transparent px-4 py-3 text-white placeholder-gray-500 transition-colors focus:border-blue-500 focus:outline-none focus:ring-1 focus:ring-blue-500 pr-10"
            required
          />
          <button
            type="button"
            @click="showPassword = !showPassword"
            class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-300"
          >
             <svg v-if="!showPassword" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M2.036 12.322a1.012 1.012 0 010-.639C3.423 7.51 7.36 4.5 12 4.5c4.638 0 8.573 3.007 9.963 7.178.07.207.07.431 0 .639C20.577 16.49 16.64 19.5 12 19.5c-4.638 0-8.573-3.007-9.963-7.178z" />
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.98 8.223A10.477 10.477 0 001.934 12C3.226 16.338 7.244 19.5 12 19.5c.993 0 1.953-.138 2.863-.395M6.228 6.228A10.45 10.45 0 0112 4.5c4.756 0 8.773 3.162 10.065 7.498a10.523 10.523 0 01-4.293 5.774M6.228 6.228L3 3m3.228 3.228l3.65 3.65m7.894 7.894L21 21m-3.228-3.228l-3.65-3.65m0 0a3 3 0 10-4.243-4.243m4.242 4.242L9.88 9.88" />
            </svg>
          </button>
        </div>
      </div>

      <!-- Remember Me -->
      <div class="flex items-center">
        <input
          id="remember-me"
          v-model="rememberMe"
          type="checkbox"
          class="h-5 w-5 rounded border-gray-600 bg-[#1E2732] text-blue-600 focus:ring-0 focus:ring-offset-0"
        />
        <label for="remember-me" class="ml-2 block text-sm text-gray-300">
          Remember me
        </label>
      </div>

      <!-- Submit Button -->
      <button
        type="submit"
        class="flex w-full items-center justify-center rounded-lg bg-blue-600 px-4 py-3 text-sm font-semibold text-white transition-all hover:bg-blue-500 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 focus:ring-offset-gray-900"
      >
        Sign In
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="ml-2 h-4 w-4">
          <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3" />
        </svg>
      </button>

      <!-- Footer -->
      <div class="text-center text-sm text-gray-400">
        Don't have an account?
        <NuxtLink to="/register" class="font-medium text-blue-500 hover:text-blue-400">Create an account</NuxtLink>
      </div>
    </form>
  </div>
</template>

<style scoped>
/* Custom checkbox style adjustment if needed, but Tailwind forms plugin usually handles this well. 
   Since we don't have the forms plugin explicitly in package.json, standard checkboxes might look standard.
   We can add custom accent color.
*/
input[type="checkbox"] {
  accent-color: #2563EB;
}
</style>
