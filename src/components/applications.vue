<template>
  <div class="bg-[#eeebe6] py-2 px-6 md:px-20">
    <section class="max-w-[900px] mx-auto">

      <h1 class="text-4xl md:text-5xl font-semibold text-center mb-16 leading-tight">
        A simple application <br /> process
      </h1>

      <div class="relative">

        <div class="absolute left-1/2 top-0 h-full w-px bg-green-300 -translate-x-1/2 z-0"></div>

        <div class="relative flex items-start mb-12">
          <!-- Left content -->
          <div class="w-1/2 pr-10 text-right">
            <h2 class="text-xl font-bold mb-2">Apply</h2>
            <p class="text-sm text-gray-500 leading-relaxed">
              Share your brand details, values, and the practices you want to highlight
            </p>
          </div>
          <div class="absolute left-1/2 -translate-x-1/2 w-3 h-3 bg-green-400 rotate-45 z-10 mt-1"></div>
          <div class="w-1/2"></div>
        </div>

        <div class="relative flex items-start mb-12">
          <div class="w-1/2"></div>
          <div class="absolute left-1/2 -translate-x-1/2 w-3 h-3 bg-green-400 rotate-45 z-10 mt-1"></div>
          <div class="w-1/2 pl-10 text-left">
            <h2 class="text-xl font-bold mb-2">Submit Materials</h2>
            <p class="text-sm text-gray-500 leading-relaxed">
              Provide supporting information that reflects your commitments and initiatives
            </p>
          </div>
        </div>

       <div class="relative flex items-start mb-12">
          <div class="w-1/2 pr-10 text-right">
            <h2 class="text-xl font-bold mb-2">Review</h2>
            <p class="text-sm text-gray-500 leading-relaxed">
              Each submission is carefully assessed for alignment with the spirit of the mark
            </p>
          </div>
          <div class="absolute left-1/2 -translate-x-1/2 w-3 h-3 bg-green-400 rotate-45 z-10 mt-1"></div>
          <div class="w-1/2"></div>
        </div>

        <div class="relative flex items-start">
          <div class="w-1/2"></div>
          <div class="absolute left-1/2 -translate-x-1/2 w-3 h-3 bg-green-400 rotate-45 z-10 mt-1"></div>
          <div class="w-1/2 pl-10 text-left">
            <h2 class="text-xl font-bold mb-2">Receive the Mark</h2>
            <p class="text-sm text-gray-500 leading-relaxed">
              Approved brands receive recognition and guidance for thoughtful use
            </p>
          </div>
        </div>
        
    </div>
  </section>
  </div>
<div class="w-full overflow-hidden">
  <img 
    src="@/assets/p2.jpg" 
    class="w-full h-screen object-cover object-center"
    alt="">
</div>
<section class="  bg-green-950 text-[#e8efe7] py-14 px-10 ">
  
  <div class="max-w-[1366px] mx-auto px-6">

    <div class="text-center">
      <h1 class="text-3xl md:text-5xl font-semibold">
        Grounded in <span class="italic font-normal">clearer standards</span>
      </h1>

      <p class="mt-4 max-w-2xl mx-auto text-sm md:text-base opacity-80">
        The Earth Day mark reflects a more thoughtful approach to brand building —
        one shaped by awareness, responsibility, and a commitment to better practices over time.
      </p>

      <div class="mt-12 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
        <div v-for="item in features" :key="item.title" class="text-center">
            
          <h3 class="text-sm font-semibold mb-2">
            {{ item.title }}
          </h3>
          <p class="text-xs md:text-sm opacity-70">
            {{ item.desc }}
          </p>
        
        </div>
      </div>
    </div>

    <div class="mt-16 bg-[#5f7f5e] rounded-2xl p-8 md:p-12 text-center max-w-[800px] mx-auto">
      <h2 class="text-2xl md:text-4xl font-semibold">
        Ready to make <span class="italic font-normal">your values</span> more visible?
      </h2>

      <p class="mt-4 text-sm md:text-base opacity-90 max-w-xl mx-auto">
        Apply for the Earth Day mark and present your brand through
        a more credible, considered, and modern lens.
      </p>

      <div class="mt-6 flex flex-col sm:flex-row justify-center gap-4">
        <button class="bg-[#dbe8c8] text-[#1a2a1f] px-6 py-2 rounded-full text-sm font-medium hover:opacity-90 transition">
          Apply Now
        </button>

        <button class="border border-[#dbe8c8] text-[#dbe8c8] px-6 py-2 rounded-full text-sm font-medium hover:bg-[#dbe8c8]/10 transition">
          View Criteria
        </button>
      </div>
    </div>
<div class="overflow-hidden whitespace-nowrap py-6">
  <div class="inline-block animate-scroll">
    <span class="mx-6">Beauty & Wellness</span>
    <span class="mx-6">Fashion & Accessories</span>
    <span class="mx-6">Home & Lifestyle</span>
    <span class="mx-6">Hospitality</span>
    <span class="mx-6">Food & Beverage</span>
    <span class="mx-6">Modern Consumer Brands</span>

    <!-- Repeat for smooth loop -->
    <span class="mx-6">Beauty & Wellness</span>
    <span class="mx-6">Fashion & Accessories</span>
    <span class="mx-6">Home & Lifestyle</span>
    <span class="mx-6">Hospitality</span>
    <span class="mx-6">Food & Beverage</span>
    <span class="mx-6">Modern Consumer Brands</span>
  </div>
</div>
 <div class="flex flex-col justify-between items-center mt-2 md:mt-15">
    <div class=" w-full h-px bg-white -translate-y-1/2 z-0"></div>

    <div class="mx-auto px-4 md:px-0 text-center md:text-left">
      <h1 class="text-5xl md:text-[180px] text-yellow-200 font-bold tracking-wide leading-none">EARTH DAY</h1>
    </div>
    <p class="mt-10">&copy; 2026 Earth Day. All rights reserved</p>
</div>
  </div>
</section>

 
</template>

<script setup>
const features = [
  {
    title: "Environmental Awareness",
    desc: "A visible acknowledgment that impact matters and should be considered with care"
  },
  {
    title: "Transparent Communication",
    desc: "A clearer way to express what your brand stands for and how it chooses to show up"
  },
  {
    title: "Responsible Intention",
    desc: "Recognition for businesses choosing a more thoughtful and long-term path"
  },
  {
    title: "Modern Credibility",
    desc: "A trust signal designed for today’s brand landscape and consumer expectations"
  }
];

</script>
<style>
@keyframes scroll {
  0% { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

.animate-scroll {
  animation: scroll 15s linear infinite;
}
</style>