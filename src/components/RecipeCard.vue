<script setup>
defineProps({ recipe: { type: Object, required: true }, isFavorite: { type: Boolean, default: false} })
const emit = defineEmits(['select', 'toggle-favorite'])
</script>

<template>
    <article class="group bg-white rounded-2xl overflow-hidden border border-stone-200 shadow-sm hover:shadow-lg transition-all duration-300 hover:-translate-y-1">
        <div class="relative overflow-hidden h-56">
            <button @click="emit('toggle-favorite', recipe.id)"
            class="absolute top-4 right-4 z-10 bg-white/90 backdrop-blur-sm w-10 h-10 rounded-full flex items-center justify-center text-2xl shadow-sm hover:scale-110
            transition-transform" :class="isFavorite ? 'text-red-500' : 'text-stone-400'" :aria-label="isFavorite ? 'Quitar de favoritos' : 'Añadir a favoritos'"
            :aria-pressed="isFavorite">{{ isFavorite ? '♥' : '♡' }}</button>
            <img :src="recipe.image" :alt="recipe.name" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500" />
            <span class="absolute top-4 left-4 bg-white/90 backdrop-blur-sm text-stone-700 text-xs font-semibold px-3 py-1.5 rounded-full">{{ recipe.category }}</span>
        </div>
        <div class="p-5">
            <h3 class="text-xl font-bold text-stone-800 mb-3">{{ recipe.name }}</h3>
            <div class="flex items-center justify-between text-sm text-stone-500 mb-5">
                <span class="flex items-center gap-1.5"><span>◷</span>{{ recipe.time }} min</span>
                <span class="px-3 py-1 rounded-full text-xs font-semibold" :class="recipe.difficulty === 'Fácil' ? 'bg-green-100 text-green-700'
                : recipe.difficulty === 'Media' ? 'bg-orange-100 text-orange-700' : 'bg-red-100 text-red-700'">{{ recipe.difficulty }}</span>
            </div>
            <button @click="emit('select', recipe)" class="w-full bg-stone-800 text-white py-3 rounded-xl font-semibold text-sm hover:bg-orange-600 transition-colors duration-300">
                Ver receta
            </button>
        </div>
    </article>
</template>