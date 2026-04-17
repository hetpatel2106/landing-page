<script setup>
import Applications from '@/components/applications.vue';
import Hero from '@/components/hero.vue';
import Matters from '@/components/matters.vue';
import Navbar from '@/components/Navbar.vue';

</script>

<template>
  <div 
    class="min-h-screen bg-cover bg-center " style="background-image: url(https://images.unsplash.com/photo-1511207538754-e8555f2bc187?q=80&w=627&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D);">
    


<Navbar/>
<Hero/>


</div>

<Matters/>
<Applications/>


</template>
