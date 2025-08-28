<script setup>
import { ref } from "vue"

const email = ref("")
const password = ref("")
const remember = ref(false)

const handleLogin = () => {
  if (email.value && password.value) {
    alert(`Logging in with Email: ${email.value}, Password: ${password.value}, Remember: ${remember.value}`)
  }
}
</script>
<template>
  <div class="flex h-screen items-center justify-center bg-gray-100">
    <div class="w-full max-w-md bg-white rounded-2xl shadow-lg p-8">
      <h1 class="text-2xl font-bold text-center text-gray-800 mb-6">Welcome Back!</h1>
      <h2 class="text-xl font-semibold text-center text-gray-800 mb-4">Login</h2>

      <form @submit.prevent="handleLogin" class="space-y-4">
        <!-- Email -->
        <div>
          <label class="block text-gray-600 mb-1">Email</label>
          <input 
            type="email" 
            v-model="email" 
            required
            placeholder="Enter your email"
            class="w-full px-4 py-2 border rounded-xl focus:ring focus:ring-blue-300 focus:outline-none"
          />
        </div>

        <!-- Password -->
        <div>
          <label class="block text-gray-600 mb-1">Password</label>
          <input 
            type="password" 
            v-model="password" 
            required
            placeholder="Enter your password"
            class="w-full px-4 py-2 border rounded-xl focus:ring focus:ring-blue-300 focus:outline-none"
          />
        </div>

        <!-- Remember Me & Forgot Password -->
        <div class="flex items-center justify-between text-sm text-gray-600">
          <label class="flex items-center gap-1">
            <input type="checkbox" v-model="remember" class="rounded" />
            Remember me !
          </label>
          <a href="#" class="text-blue-500 hover:underline">Forgot password?</a>
        </div>

        <!-- Submit Button -->
        <button 
          type="submit" 
          class="w-full bg-blue-600 text-white py-2 rounded-xl hover:bg-blue-700 transition"
        >
          Login
        </button>
      </form>

      <p class="mt-6 text-center text-sm text-gray-600">
        Don’t have an account? 
        <a href="#" class="text-blue-500 hover:underline">Sign up</a>
      </p>
    </div>
  </div>
</template>

<style>

body {
  background: linear-gradient(135deg, #e0e7ff 0%, #f8fafc 100%);
  min-height: 200vh;
  font-family: 'Segoe UI', Arial, sans-serif;
}

.bg-gray-100 {
  background-color: #f3f4f6;
}

.bg-white {
  background-color: #fff;
}

.shadow-lg {
  box-shadow: 0 10px 25px rgba(0,0,0,0.08), 0 1.5px 4px rgba(0,0,0,0.06);
}

.rounded-2xl {
  border-radius: 2rem;
}

.p-8 {
  padding: 3%;
}

.max-w-md {
  max-width: 30rem;
}

.w-full {
  width: 100%;
}

.text-2xl {
  font-size: 1.5rem;
}

.font-bold {
  font-weight: bold;
}

.text-center {
  text-align: center;
}

.text-gray-800 {
  color: #1f2937;
}

.mb-6 {
  margin-bottom: 2rem;
}

.space-y-4 > * + * {
  margin-top: 2rem;
}

.block {
  display: block;
}

.text-gray-600 {
  color: #0c0c0c;
}

.mb-1 {
  margin-bottom: 0.50rem;
}

.px-4 {
  padding-left: 1rem;
  padding-right: 1rem;
}

.py-2 {
  padding-top: 0.5rem;
  padding-bottom: 0.5rem;
}

.border {
  border: 1px solid #d1d5db;
}

.rounded-xl {
  border-radius: 0.50rem;
}

.focus\:ring:focus {
  box-shadow: 0 0 0 2px #2c2c29;
}

.focus\:ring-blue-300:focus {
  box-shadow: 0 0 0 2px #2c2c29;
}

.focus\:outline-none:focus {
  outline: none;
}

.flex {
  display: flex;
}

.items-center {
  align-items: center;
}

.justify-center {
  justify-content: center;
}

.text-sm {
  font-size: 0.875rem;
}

.gap-2 {
  gap: 0.75rem;
}

.text-blue-500 {
  color: #3b82f6;
}

.text-blue-500:hover {
  text-decoration: underline;
}

.bg-blue-600 {
  background-color: #2563eb;
}

.text-white {
  color: #fff;
}

.hover\:bg-blue-700:hover {
  background-color: #0b1941;
}

.transition {
  transition: background 0.2s;
}

.mt-6 {
  margin-top: 3rem;
}
</style>