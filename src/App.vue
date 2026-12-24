<script setup>
import { ref, computed, watch } from 'vue'
import Header from './components/Header.vue'
import RecipeGrid from './components/RecipeGrid.vue'
import SearchBar from './components/SearchBar.vue'
import CategoryFilter from './components/CategoryFilter.vue'
import DifficultyFilter from './components/DifficultyFilter.vue'
import RecipeModal from './components/RecipeModal.vue'
import ShoppingList from './components/ShoppingList.vue'

import recipes from './data/recipes.json'
const searchQuery = ref("")
const selectedCategory = ref("Todas")
const selectedDifficulty = ref("Todas")
const showFavorites = ref(false)
const selectedRecipe = ref(null)
const showShoppingList = ref(false)

function loadFavorites() {
  try {
    const savedFavorites = localStorage.getItem('favoriteRecipes')
    return savedFavorites ? JSON.parse(savedFavorites) : []
  } catch {
    return []
  }
}

const favoriteIds = ref(loadFavorites())
watch(favoriteIds, (newFavorites) => localStorage.setItem('favoriteRecipes', JSON.stringify(newFavorites)), { deep: true })
function isFavorite(recipeId) { return favoriteIds.value.includes(recipeId) }
function toggleFavorite(recipeId) {
  if (isFavorite(recipeId)) favoriteIds.value = favoriteIds.value.filter(id => id !== recipeId)
  else favoriteIds.value.push(recipeId)
}

const categories = [...new Set(recipes.map(recipe => recipe.category))]
const filteredRecipes = computed(() => {
  return recipes.filter(recipe => {
    const search = searchQuery.value.toLowerCase().trim()
    const matchesSearch = recipe.name.toLowerCase().includes(search) || recipe.ingredients.some(ingredient => ingredient.name.toLowerCase().includes(search))
    const matchesCategory = selectedCategory.value === 'Todas' || recipe.category === selectedCategory.value
    const matchesDifficulty = selectedDifficulty.value === 'Todas' || recipe.difficulty === selectedDifficulty.value
    const matchesFavorite = !showFavorites.value || favoriteIds.value.includes(recipe.id)
    return matchesSearch && matchesCategory && matchesDifficulty && matchesFavorite
  })
})

const favoriteRecipes = computed(() => { return recipes.filter(recipe => favoriteIds.value.includes(recipe.id)) })

function selectRecipe(recipe) { selectedRecipe.value = recipe }
function closeRecipeModal() { selectedRecipe.value = null }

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
          <div class="flex flex-wrap items-center justify-between gap-4 mt-6 pt-5 border-t border-stone-100">
            <button @click="showFavorites = !showFavorites" class="px-5 py-2.5 rounded-xl font-semibold text-sm transition-all" :class="showFavorites? 'bg-red-500 text-white'
              : 'bg-white border border-stone-200 text-stone-600 hover:border-red-400 hover:text-red-500'">{{ showFavorites ? '♥ Ver todas las recetas' : '♡ Ver solo favoritas' }}
            </button>
            <button @click="showShoppingList = !showShoppingList" class="px-5 py-2.5 rounded-xl font-semibold text-sm bg-orange-600 text-white hover:bg-orange-700 transition-colors">
              🛒 {{ showShoppingList ? 'Ocultar lista' : 'Lista de la compra' }}
            </button>
            <span class="text-sm text-stone-500">{{ favoriteIds.length }} recetas favoritas</span>
            <button @click="searchQuery = ''; selectedCategory = 'Todas'; selectedDifficulty = 'Todas'" 
            class="text-sm font-semibold text-orange-600 hover:text-orange-800 transition-colors">
            Limpiar filtros</button>
          </div>
        </div>
      </section>
      <RecipeGrid :recipes="filteredRecipes" :is-favorite="isFavorite" @select="selectRecipe" @toggle-favorite="toggleFavorite" />
      <RecipeModal :show="selectedRecipe !== null" :recipe="selectedRecipe" @close="closeRecipeModal" />
      <section v-if="showShoppingList" class="mt-10">
        <ShoppingList v-if="showShoppingList" :recipes="favoriteRecipes" @close="showShoppingList = false" />
      </section>
    </main>
  </div>
</template>
