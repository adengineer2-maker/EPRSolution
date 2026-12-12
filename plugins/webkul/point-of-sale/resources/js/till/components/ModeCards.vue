<script setup>
const mode = defineModel({ default: 'invoice' })

const cards = [
    { value: 'invoice', title: 'Invoice', subtitle: 'New Sale' },
    { value: 'return', title: 'Return', subtitle: 'Stock Return' },
]
</script>

<template>
    <div class="grid flex-none grid-cols-2 gap-2">
        <button
            v-for="card in cards"
            :key="card.value"
            type="button"
            class="flex flex-col items-center rounded-xl border px-3 py-2.5 text-center transition-colors"
            :class="mode === card.value
                ? 'border-primary-600 bg-primary-50 ring-1 ring-primary-600 dark:border-primary-500 dark:bg-primary-500/15'
                : 'border-gray-200 bg-white hover:border-primary-400 dark:border-gray-700 dark:bg-gray-900'"
            @click="mode = card.value"
        >
            <span
                class="text-sm font-semibold"
                :class="mode === card.value ? 'text-primary-700 dark:text-primary-300' : 'text-gray-950 dark:text-white'"
            >{{ card.title }}</span>

            <span class="text-[0.6875rem] text-gray-500 dark:text-gray-400">{{ card.subtitle }}</span>
        </button>
    </div>
</template>