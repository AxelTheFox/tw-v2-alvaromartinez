<script setup>
import { ref, computed } from 'vue'
import Header from './components/Header.vue'
import RecipeGrid from './components/RecipeGrid.vue'
import SearchBar from './components/SearchBar.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import DifficultyFilter from './components/DifficultyFilter.vue'

import recipes from './data/recipes.json'
const searchQuery = ref("")
const selectedCategory = ref("Todas")
const selectedDifficulty = ref("Todas")

const categories = [...new Set(recipes.map(recipe => recipe.category))]
const filteredRecipes = computed(() => {
  return recipes.filter(recipe => {
    const search = searchQuery.value.toLowerCase().trim()
    const matchesSearch = recipe.name.toLowerCase().includes(search) || recipe.ingredients.some(ingredient => ingredient.name.toLowerCase().includes(search))
    const matchesCategory = selectedCategory.value === 'Todas' || recipe.category === selectedCategory.value
    const matchesDifficulty = selectedDifficulty.value === 'Todas' || recipe.difficulty === selectedDifficulty.value
    return matchesSearch && matchesCategory && matchesDifficulty
  })
})

function selectRecipe(recipe) { console.log("Receta seleccionada:", recipe.name) }

</script>

<template>
  <div class="min-h-screen">
    <Header />
    <main class="max-w-7xl mx-auto px-6 py-12">
      <section class="mb-12">
        <p class="text-orange-600 font-semibold text-sm uppercase tracking-widest mb-3">Descubre nuevos sabores</p>
        <h2 class="text-4xl md:text-5xl font-bold text-stone-800 mb-4">¿Qué vamos a cocinar hoy?</h2>
        <p class="text-stone-500 text-lg max-w-2xl">Encuentra inspiración para tus comidas, descubre nuevas recetas y guarda tus platos favoritos.</p>
      </section>
      <section class="mb-8"><SearchBar v-model="searchQuery" /></section>
      <section class="bg-white rounded-2xl border border-stone-200 p-6 mb-10">
        <div class="mb-6">
          <h3 class="font-bold text-stone-800 mb-3">Categorías</h3>
          <CategoryFilter v-model="selectedCategory" :categories="categories" />
        </div>
        <div>
          <h3 class="font-bold text-stone-800 mb-3">Dificultad</h3>
          <DifficultyFilter v-model="selectedDifficulty" />
        </div>
        <div class="flex justify-end mt-5">
          <button @click="searchQuery = ''; selectedCategory = 'Todas'; selectedDifficulty = 'Todas'" 
          class="text-sm font-semibold text-orange-600 hover:text-orange-800 transition-colors">
          Limpiar filtros</button>
        </div>
      </section>
      <RecipeGrid :recipes="filteredRecipes" @select="selectRecipe" />
    </main>
  </div>
</template>
