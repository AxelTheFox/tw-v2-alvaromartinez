<script setup>
const search = defineModel({ type: String, default: '' })
</script>

<template>
    <div class="relative w-full">
        <span class="absolute left-4 top-1/2 -translate-y-1/2 text-xl text-stone-400">⌕</span>
        <input v-model="search" type="text" placeholder="Busca por receta o ingrediente..."
        class="w-full bg-white border border-stone-200 rounded-xl py-4 pl-12 pr-12 text-stone-700 placeholder:text-stone-400 focus:border-orange-400 focus:ring-2
        focus:ring-orange-100 outline-none transition-all"/>
        
        <button v-if="search" @click="search = ''" class="absolute right-4 top-1/2 -translate-y-1/2 text-stone-400 hover:text-orange-600" aria-label="Limpiar búsqueda">✕</button>
    </div>
</template>