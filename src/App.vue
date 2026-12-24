<script setup>
import Header from './components/Header.vue';
</script>

<template>
  <div class="min-h-screen">
    <Header />
    <main class="max-w-7xl mx-auto px-6 py-12">
      <section class="mb-10">
        <p class="text-orange-600 font-semibold text-sm uppercase tracking-widest mb-3">Descubre nuevos sabores</p>
        <h2 class="text-4xl md:text-5xl font-bold text-stone-800 mb-4">¿Qué vamos a cocinar hoy?</h2>
        <p class="text-stone-500 text-lg max-w-2xl">Encuentra inspiración para tus comidas, descubre nuevas recetas y guarda tus platos favoritos.</p>
      </section>
      <section class="bg-white rounded-2xl border border-stone-200 p-8 text-center">
        <div class="text-5xl mb-4">🍽️</div>
          <h3 class="text-xl font-bold text-stone-800 mb-2">¡Bienvenido a tu recetario!</h3>
          <p class="text-stone-500">Próximamente encontrarás aquí todas nuestras recetas.</p>
      </section>
    </main>
  </div>
</template>
