<script setup>
import { ref, watch } from 'vue'
import BaseModal from './BaseModal.vue'

const props = defineProps({ show: { type: Boolean, default: false }, recipe: { type: Object, default: null } })
const emit = defineEmits(['close'])
const servings = ref(2)

watch(() => props.recipe, (newRecipe) => { if (newRecipe) servings.value = newRecipe.servings }, { immediate: true })

function calculateQuantity(quantity) {
    if (!props.recipe) return quantity
    const result = quantity * servings.value / props.recipe.servings
    return Number(result.toFixed(2))
}
</script>

<template>
    <BaseModal :show="show" @close="emit('close')">
        <template #header>
            <div v-if="recipe">
                <p class="text-sm text-orange-600 font-semibold mb-1">{{ recipe.category }}</p>
                <h2 class="text-xl font-bold text-stone-800">{{ recipe.name }}</h2>
            </div>
        </template>
        <div v-if="recipe" class="space-y-6">
            <img :src="recipe.image" :alt="recipe.name" class="w-full h-64 object-cover rounded-xl" />
            <div class="grid grid-cols-2 gap-4">
                <div class="bg-stone-50 rounded-xl p-4">
                    <p class="text-sm text-stone-500 mb-1">Tiempo</p><p class="font-bold text-stone-800">◷ {{ recipe.time }} minutos</p>
                </div>
                <div class="bg-stone-50 rounded-xl p-4">
                    <p class="text-sm text-stone-500 mb-1">Dificultad</p><p class="font-bold text-stone-800">{{ recipe.difficulty }}</p>
                </div>
            </div>
            <section>
                <h3 class="text-lg font-bold text-stone-800 mb-3">Ingredientes</h3>
                <div class="flex items-center justify-between bg-orange-50 rounded-xl p-4 mb-5">
                    <span class="font-semibold text-stone-700">Número de raciones</span>
                        <div class="flex items-center gap-3">
                            <button @click="servings = Math.max(1, servings - 1)" class="w-9 h-9 rounded-full bg-white text-stone-700 font-bold shadow-sm hover:bg-orange-100"
                            aria-label="Reducir raciones">−</button>
                            <span class="font-bold text-lg text-stone-800 min-w-6 text-center">{{ servings }}</span>
                            <button @click="servings++" class="w-9 h-9 rounded-full bg-white text-stone-700 font-bold shadow-sm hover:bg-orange-100"
                            aria-label="Aumentar raciones">+</button>
                        </div>
                </div>
                <ul class="space-y-3">
                    <li v-for="ingredient in recipe.ingredients" :key="ingredient.name" class="flex items-center gap-3 text-stone-600">
                        <span class="w-2 h-2 rounded-full bg-orange-500"></span>
                        <span>{{ calculateQuantity(ingredient.quantity) }} {{ ingredient.unit }} de {{ ingredient.name }}</span>
                    </li>
                </ul>
            </section>
            <section>
                <h3 class="text-lg font-bold text-stone-800 mb-3">Preparación</h3>
                <ol class="space-y-4">
                    <li v-for="(step, index) in recipe.steps" :key="index" class="flex gap-3">
                        <span class="flex-shrink-0 w-8 h-8 rounded-full bg-orange-100 text-orange-700 font-bold flex items-center justify-center">{{ index + 1 }}</span>
                        <p class="text-stone-600 leading-relaxed pt-1">{{ step }}</p>
                    </li>
                </ol>
            </section>
        </div>
    </BaseModal>
</template>
