<template>
  <div>
    <nav class="flex w-full max-w-[1366px] mx-auto items-center justify-between px-6 md:px-16 py-5 text-white">

      <ul class="hidden md:flex gap-10 font-medium text-teal-100 text-2xl">
        <li class="cursor-pointer hover:text-green-400">About</li>
        <li class="cursor-pointer hover:text-green-400">Why Apply</li>
        <li class="cursor-pointer hover:text-green-400">Criteria</li>
        <li class="cursor-pointer hover:text-green-400">Process</li>
        <li class="cursor-pointer hover:text-green-400">Contact</li>
      </ul>

      <button class="hidden md:flex items-center gap-2 bg-green-500 hover:bg-green-700 px-6 py-2 rounded-xl text-lg cursor-pointer font-semibold transition-colors">
        Apply Now
      </button>

      <div class="md:hidden ">
        <button @click="isMenuOpen = true" class="text-white text-2xl">☰</button>
      </div>
    </nav>

    <div
      v-if="isMenuOpen"
      class="fixed inset-0 z-50 bg-white flex flex-col px-8 py-6 md:hidden transition-all duration-300"
    >
      <!-- Close Button -->
      <div class="flex justify-end">
        <button
          @click="isMenuOpen = false"
          class="text-gray-600 text-4xl font-light hover:text-green-500 transition-colors leading-none"
        >
          ✕
        </button>
      </div>

      <ul class="flex flex-col mt-10 divide-y divide-gray-100">
        <li
          v-for="item in navItems"
          :key="item"
          @click="isMenuOpen = false"
          class="text-gray-800 text-2xl font-semibold py-5 cursor-pointer hover:text-green-500 hover:pl-3 transition-all duration-200"
        >
          {{ item }}
        </li>
      </ul>

      <div class="mt-auto pb-4">
        <button
          @click="isMenuOpen = false"
          class="w-full bg-green-500 hover:bg-green-600 active:bg-green-700 text-white py-4 rounded-xl text-xl font-semibold transition-colors"
        >
          Apply Now
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)
const navItems = ['About', 'Why Apply', 'Criteria', 'Process', 'Contact']
</script>