<script setup>
import RecipeCard from './RecipeCard.vue'

defineProps({ recipes: { type: Array, required: true }, isFavorite: { type:Function, required: true } })
const emit = defineEmits(['select', 'toggle-favorite'])
</script>

<template>
    <section>
        <div class="flex items-center justify-between mb-6">
            <h3 class="text-xl font-bold text-stone-800">Todas las recetas</h3>
            <span class="text-sm text-stone-500">{{ recipes.length }} recetas</span>
        </div>
        <div v-if="recipes.length > 0" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <RecipeCard v-for="recipe in recipes" :key="recipe.id" :recipe="recipe" :is-favorite="isFavorite(recipe.id)" @select="emit('select', $event)"
            @toggle-favorite="emit('toggle-favorite', $event)" />
        </div>
        <div v-else class="bg-white border border-stone-200 rounded-2xl p-12 text-center">
            <div class="text-5xl mb-4">🍽️</div>
            <h3 class="text-xl font-bold text-stone-800 mb-2">No hay recetas disponibles</h3>
            <p class="text-stone-500">Prueba a buscar otras recetas.</p>
        </div>
    </section>
</template>