<script setup>
const selectedDifficulty = defineModel({ type: String, default: 'Todas' })
const difficulties = ['Todas', 'Fácil', 'Media', 'Difícil']
</script>

<template>
    <div class="flex flex-wrap gap-2">
        <button v-for="difficulty in difficulties" :key="difficulty" @click="selectedDifficulty = difficulty"
        class="px-4 py-2 rounded-lg text-sm font-semibold transition-all duration-200" :class="selectedDifficulty === difficulty
        ? 'bg-orange-600 text-white' : 'bg-white border border-stone-200 text-stone-600 hover:border-orange-400'">{{ difficulty }}</button>
    </div>
</template>