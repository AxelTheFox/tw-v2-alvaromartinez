<script setup>
const props = defineProps({ categories: { type: Array, required: true } })
const selectedCategory = defineModel({ type: String, default: 'Todas' })
</script>

<template>
    <div class="flex flex-wrap gap-2">
        <button v-for="category in ['Todas', ...props.categories]" :key="category" @click="selectedCategory = category"
        class="px-5 py-2.5 rounded-full text-sm font-semibold transition-all duration-200" :class="selectedCategory === category
        ? 'bg-stone-800 text-white shadow-md' : 'bg-white text-stone-600 border border-stone-200 hover:border-orange-400 hover:text-orange-600'">{{ category }}</button>
    </div>
</template>
