<script setup>
import { computed } from 'vue'

const props = defineProps({ recipes: { type: Array, required: true } })
const emit = defineEmits(['close'])

const shoppingItems = computed(() => {
    return props.recipes.flatMap(recipe => recipe.ingredients.map(ingredient => ({
        name: ingredient.name, quantity: ingredient.quantity, unit: ingredient.unit, recipeName: recipe.name, id: `${recipe.id}-${ingredient.name}`
    })))
})
</script>

<template>
    <section class="bg-white border border-stone-200 rounded-2xl p-6 shadow-sm">
        <div class="flex items-center justify-between mb-6">
            <div>
                <p class="text-orange-600 text-sm font-semibold uppercase tracking-wider mb-1">Organiza tus compras</p>
                <h2 class="text-2xl font-bold text-stone-800">Lista de la compra</h2>
            </div>
            <button @click="emit('close')" class="text-stone-400 hover:text-red-500 text-2xl" aria-label="Cerrar lista de la compra">&times;</button>
        </div>
        <div v-if="shoppingItems.length > 0">
            <p class="text-stone-500 text-sm mb-5">{{ shoppingItems.length }} ingredientes de tus recetas favoritas.</p>
            <ul class="space-y-3">
                <li v-for="item in shoppingItems" :key="item.id" class="flex items-center justify-between gap-4 p-3 bg-stone-50 rounded-xl">
                    <div>
                        <p class="font-semibold text-stone-800">{{ item.name }}</p>
                        <p class="text-xs text-stone-500">Para: {{ item.recipeName }}</p>
                    </div>
                    <span class="text-sm font-semibold text-orange-700 whitespace-nowrap">{{ item.quantity }} {{ item.unit }}</span>
                </li>
            </ul>
        </div>
        <div v-else class="text-center py-10">
            <p class="text-4xl mb-3">🛒</p>
                <h3 class="font-bold text-stone-800 mb-2">Tu lista está vacía</h3>
                <p class="text-stone-500 text-sm">Añade recetas a favoritos para generar tu lista de la compra.</p>
        </div>
    </section>
</template>
