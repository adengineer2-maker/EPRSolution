<script setup>
import { inject, computed, ref } from 'vue'

const emit = defineEmits(['picked'])

const till = inject('till')

const state = till.state

const results = computed(() => till.searchPartners(state.customerSearch).slice(0, 50))

const creating = ref(false)

const draft = ref({ name: '', email: '', phone: '' })

function heldOrderFor(partnerId) {
    return till.parkedOrders.find((order) => order.partner_id === partnerId && order.lines.length) ?? null
}

function initials(name) {
    return String(name ?? '')
        .split(' ')
        .filter(Boolean)
        .slice(0, 2)
        .map((part) => part.charAt(0).toUpperCase())
        .join('')
}

function pick(partnerId) {
    const held = partnerId ? heldOrderFor(partnerId) : null

    if (held) {
        till.selectOrder(held.uuid)
    } else {
        till.selectCustomer(partnerId)
    }

    till.closeCustomers()

    emit('picked')
}

function startCreating() {
    draft.value = { name: state.customerSearch.trim(), email: '', phone: '' }

    creating.value = true
}

function saveCustomer() {
    const partner = till.createCustomer(draft.value)

    if (!partner) {
        return
    }

    creating.value = false

    till.closeCustomers()

    emit('picked')
}
</script>

<template>
    <div class="flex min-h-0 flex-auto flex-col gap-3 overflow-hidden rounded-xl border border-gray-200 bg-white p-3 dark:border-gray-700 dark:bg-gray-900">
        <div class="grid flex-none grid-cols-2 gap-2">
            <div class="flex flex-col items-center rounded-xl border border-primary-600 bg-primary-50 px-3 py-2.5 text-center ring-1 ring-primary-600 dark:border-primary-500 dark:bg-primary-500/15">
                <span class="text-sm font-semibold text-primary-700 dark:text-primary-300">Invoice</span>
                <span class="text-[0.6875rem] text-gray-500 dark:text-gray-400">New Sale</span>
            </div>

            <div
                class="flex cursor-not-allowed flex-col items-center rounded-xl border border-gray-200 px-3 py-2.5 text-center opacity-50 dark:border-gray-700"
                title="Coming in the next step"
            >
                <span class="text-sm font-semibold text-gray-950 dark:text-white">Return</span>
                <span class="text-[0.6875rem] text-gray-500 dark:text-gray-400">Stock Return</span>
            </div>
        </div>

        <div class="flex flex-none items-center gap-2">
            <input
                v-model="state.customerSearch"
                type="search"
                :placeholder="till.t('customers.search')"
                class="h-10 min-w-0 flex-1 rounded-lg border border-gray-200 bg-white px-3 text-sm text-gray-950 placeholder:text-gray-400 focus:border-primary-500 focus:outline-none dark:border-gray-700 dark:bg-gray-900 dark:text-white"
            >

            <button
                type="button"
                class="h-10 flex-none rounded-lg bg-primary-600 px-3 text-sm font-semibold text-white hover:bg-primary-700"
                @click="startCreating()"
            >
                + Add New
            </button>
        </div>

        <div v-if="creating" class="flex flex-none flex-col gap-2 rounded-lg border border-gray-200 p-3 dark:border-gray-700">
            <input
                v-model="draft.name"
                type="text"
                :placeholder="till.t('customers.create.fields.name')"
                class="rounded-lg border border-gray-200 bg-white px-3 py-2 text-sm text-gray-950 placeholder:text-gray-400 focus:border-primary-500 focus:outline-none dark:border-gray-700 dark:bg-gray-900 dark:text-white"
            >

            <input
                v-model="draft.email"
                type="email"
                :placeholder="till.t('customers.create.fields.email')"
                class="rounded-lg border border-gray-200 bg-white px-3 py-2 text-sm text-gray-950 placeholder:text-gray-400 focus:border-primary-500 focus:outline-none dark:border-gray-700 dark:bg-gray-900 dark:text-white"
            >

            <input
                v-model="draft.phone"
                type="tel"
                :placeholder="till.t('customers.create.fields.phone')"
                class="rounded-lg border border-gray-200 bg-white px-3 py-2 text-sm text-gray-950 placeholder:text-gray-400 focus:border-primary-500 focus:outline-none dark:border-gray-700 dark:bg-gray-900 dark:text-white"
            >

            <div class="flex gap-2">
                <button
                    type="button"
                    class="flex-1 rounded-lg border border-gray-200 px-3 py-2 text-sm text-gray-600 hover:bg-gray-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
                    @click="creating = false"
                >
                    {{ till.t('common.cancel') }}
                </button>

                <button
                    type="button"
                    class="flex-1 rounded-lg bg-primary-600 px-3 py-2 text-sm font-semibold text-white hover:bg-primary-700 disabled:bg-gray-200 disabled:text-gray-400 dark:disabled:bg-gray-800"
                    :disabled="!draft.name.trim()"
                    @click="saveCustomer()"
                >
                    {{ till.t('common.save') }}
                </button>
            </div>
        </div>

        <div class="flex min-h-0 flex-auto flex-col gap-2 overflow-y-auto">
            <button
                type="button"
                class="flex flex-none items-center gap-3 rounded-xl border border-primary-300 bg-primary-50 px-4 py-3 text-start transition-colors hover:border-primary-500 dark:border-primary-500/50 dark:bg-primary-500/10"
                @click="pick(null)"
            >
                <span class="flex size-10 flex-none items-center justify-center rounded-lg bg-primary-600 text-sm font-bold text-white">W</span>

                <span class="min-w-0">
                    <span class="block text-sm font-bold uppercase tracking-wide text-gray-950 dark:text-white">Walk-in Customer</span>
                    <span class="block text-xs text-gray-500 dark:text-gray-400">Quick retail billing without account</span>
                </span>
            </button>

            <button
                v-for="partner in results"
                :key="partner.id"
                type="button"
                class="flex flex-none items-center gap-3 rounded-xl border border-gray-200 bg-white px-4 py-3 text-start transition-colors hover:border-primary-400 dark:border-gray-700 dark:bg-gray-900"
                @click="pick(partner.id)"
            >
                <span class="flex size-10 flex-none items-center justify-center rounded-lg bg-primary-100 text-sm font-bold text-primary-700 dark:bg-primary-500/20 dark:text-primary-300">
                    {{ initials(partner.name) }}
                </span>

                <span class="min-w-0 flex-1">
                    <span class="block truncate text-sm font-semibold text-gray-950 dark:text-white">{{ partner.name }}</span>
                    <span class="block truncate text-xs text-gray-500 dark:text-gray-400">{{ partner.phone ?? partner.email }}</span>
                </span>

                <span
                    v-if="heldOrderFor(partner.id)"
                    class="flex-none rounded-md bg-warning-100 px-2 py-0.5 text-[0.6875rem] font-semibold text-warning-700 dark:bg-warning-500/20 dark:text-warning-300"
                >
                    On Hold
                </span>
            </button>

            <p v-if="!results.length" class="p-4 text-center text-sm text-gray-500 dark:text-gray-400">
                {{ till.t('customers.no-match') }}
            </p>
        </div>
    </div>
</template>