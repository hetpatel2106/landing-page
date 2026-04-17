<template>
  <div class="bg-[#eeebe6] py-16 md:py-35 px-4 md:px-20">
    
    <section class="max-w-[1366px] mx-auto text-center">
      
      <div class="mb-6">
        <h1 class="text-2xl sm:text-3xl md:text-4xl font-semibold leading-snug">
          Why this Recognition <span class="italic">matters</span>
        </h1>
      </div>

      <div class="mx-0 md:mx-40 px-4 md:px-45">
        <p class="text-sm md:text-lg text-gray-700 leading-relaxed">
          Today's audiences expect more from the brands they choose. They look beyond aesthetics alone and pay closer attention to values, transparency, and long-term intention. The Earth Day badge was created to help businesses communicate that commitment in a way that feels clear, credible, and elevated.
        </p>
      </div>

     
  <div class="bg-[#eeebe6] py-20 px-6 md:px-20">
    <section class="max-w-[1366px] mx-auto">

      <!-- 2x2 Grid with cross lines -->
      <div class="relative grid grid-cols-2 grid-rows-2">

        <!-- Horizontal line -->
        <div class="absolute top-1/2 left-0 w-full h-px bg-green-300 -translate-y-1/2 z-0"></div>

        <!-- Vertical line -->
        <div class="absolute left-1/2 top-0 h-full w-px bg-green-300 -translate-x-1/2 z-0"></div>

        <!-- Center diamond -->
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-10
                    w-4 h-4 bg-green-400 rotate-45">
        </div>

        <div class="flex flex-col items-center text-center px-8 md:px-20 py-16 md:py-24 gap-4">
          <span class="text-3xl md:text-5xl font-medium text-gray-300">[01]</span>
          <h2 class="text-lg md:text-2xl font-bold mt-4">Build Stronger Trust</h2>
          <p class="text-sm md:text-base text-gray-500 leading-relaxed max-w-xs">
            Show customers and partners your brand is committed to thoughtful, responsible practices
          </p>
        </div>

        <div class="flex flex-col items-center text-center px-8 md:px-20 py-16 md:py-24 gap-4">
          <span class="text-3xl md:text-5xl font-medium text-gray-300">[02]</span>
          <h2 class="text-lg md:text-2xl font-bold mt-4">Stand Apart Clearly</h2>
          <p class="text-sm md:text-base text-gray-500 leading-relaxed max-w-xs">
            Differentiate your business through a mark that signals values beyond aesthetics
          </p>
        </div>

        <div class="flex flex-col items-center text-center px-8 md:px-20 py-16 md:py-24 gap-4">
          <span class="text-3xl md:text-5xl font-medium text-gray-300">[03]</span>
          <h2 class="text-lg md:text-2xl font-bold mt-4">Elevate Brand Presence</h2>
          <p class="text-sm md:text-base text-gray-500 leading-relaxed max-w-xs">
            Use the badge across your website, campaigns, and packaging with clarity and intention
          </p>
        </div>

        <div class="flex flex-col items-center text-center px-8 md:px-20 py-16 md:py-24 gap-4">
          <span class="text-3xl md:text-5xl font-medium text-gray-300">[04]</span>
          <h2 class="text-lg md:text-2xl font-bold mt-4">Gain Visible Recognition</h2>
          <p class="text-sm md:text-base text-gray-500 leading-relaxed max-w-xs">
            Join brands choosing to make their values more visible through a considered standard
          </p>
        </div>

      </div>
      </section>
      </div>



      <div class="max-w-[1366px] px-4 md:px-10 ">
        <div
          :style="{ backgroundImage: `url(${bg})` }"
          class="bg-cover bg-center h-auto md:h-140  rounded-4xl"
        >
          <div class="w-full md:w-1/2 space-y-6 text-white px-8 py-16 md:px-2x0 md:py-35">
            <p>[Brand Application]</p>
            <h1 class="text-2xl md:text-4xl">Designed to live across the modern brand world</h1>
            <p class="text-sm md:text-base">From packaging and campaigns to digital touchpoints, Earth Day recognition is made to integrate naturally into the places where brands build trust, visibility, and lasting meaning</p>
            <button class="border border-white px-6 py-3 rounded-full cursor-pointer">
              View Criteria
            </button>
          </div>
        </div>
      </div>



    </section>
  </div>
</template>

<script setup>
import bg from '../assets/p1.png'
</script>