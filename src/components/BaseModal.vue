<script setup>
import { onMounted, onUnmounted } from 'vue'
const props = defineProps({ show: { type: Boolean, default: false } })
const emit = defineEmits(['close'])

function handleKeydown(event) { if (event.key === 'Escape' && props.show) emit('close') }
onMounted(() => window.addEventListener('keydown', handleKeydown))
onUnmounted(() => window.removeEventListener('keydown', handleKeydown))
</script>

<template>
    <Teleport to="body">
        <Transition enter-active-class="transition-opacity duration-300" enter-from-class="opacity-0" enter-to-class="opacity-100" leave-active-class="transition-opacity duration-200"
        leave-from-class="opacity-100" leave-to-class="opacity-0">
            <div v-if="show" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4" @click.self="emit('close')">
                <div class="bg-white rounded-2xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto" role="dialog" aria-modal="true">
                    <div class="flex items-center justify-between p-6 border-b border-stone-200">
                        <slot name="header"><h2 class="text-xl font-bold text-stone-800">Detalles</h2></slot>
                        <button @click="emit('close')" class="text-stone-400 hover:text-red-500 text-2xl transition-colors" aria-label="Cerrar ventana">&times;</button>
                    </div>
                    <div class="p-6"><slot /></div>
                    <div class="p-6 pt-0"><slot name="footer" /></div>
                </div>
            </div>
        </Transition>
    </Teleport>
</template>
