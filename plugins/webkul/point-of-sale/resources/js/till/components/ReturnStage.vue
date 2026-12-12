<script setup>
import { inject, computed, onMounted, onBeforeUnmount, watch } from 'vue'

const emit = defineEmits(['picked'])

const till = inject('till')

const state = till.state

const orders = computed(() => (state.history ?? []).filter((order) => order.state !== 'cancel' && order.state !== 'draft'))

const selected = computed(() => state.historySelected)

const lines = computed(() => selected.value?.lines ?? [])

const stopGuard = watch(
    () => state.historyOpen,
    (open) => {
        if (open) {
            state.historyOpen = false
        }
    },
    { flush: 'sync' },
)

onMounted(() => {
    state.historySearch = ''
    state.historyPage = 1
    state.historySelected = null

    till.openHistory()
})

onBeforeUnmount(() => {
    stopGuard()

    state.historySelected = null
    state.refundLines = {}
    state.refundActiveLine = null
    state.refundBuffer = ''
    state.refundError = null
})

function search() {
    state.historyPage = 1

    till.refreshHistory()
}

function formatDate(value) {
    if (!value) {
        return ''
    }

    const date = new Date(value)

    return Number.isNaN(date.getTime()) ? value : date.toLocaleDateString()
}

function step(lineId, delta) {
    const entry = state.refundLines[lineId]

    if (!entry) {
        return
    }

    till.setRefundQty(lineId, (Number(entry.qty) || 0) + delta)
}

function refundAll() {
    for (const [lineId, entry] of Object.entries(state.refundLines)) {
        till.setRefundQty(lineId, entry.refundable)
    }
}

function backToList() {
    state.historySelected = null
    state.refundLines = {}
    state.refundActiveLine = null
    state.refundError = null
}

async function confirmReturn() {
    await till.submitRefund()

    if (till.activeOrder?.refunded_order_id) {
        emit('picked')
    }
}
</script>

<template>
    <div class="flex min-h-0 flex-auto flex-col gap-3 overflow-hidden rounded-xl border border-gray-200 bg-white p-3 dark:border-gray-700 dark:bg-gray-900">
        <template v-if="!selected">
            <div class="flex flex-none items-center gap-2">
                <input
                    v-model="state.historySearch"
                    type="search"
                    placeholder="Search customer, invoice or date"
                    class="h-10 min-w-0 flex-1 rounded-lg border border-gray-200 bg-white px-3 text-sm text-gray-950 placeholder:text-gray-400 focus:border-primary-500 focus:outline-none dark:border-gray-700 dark:bg-gray-900 dark:text-white"
                    @keyup.enter="search()"
                >

                <button
                    type="button"
                    class="h-10 flex-none rounded-lg bg-primary-600 px-3 text-sm font-semibold text-white hover:bg-primary-700"
                    @click="search()"
                >
                    Search
                </button>
            </div>

            <div class="flex min-h-0 flex-auto flex-col gap-2 overflow-y-auto">
                <button
                    v-for="order in orders"
                    :key="order.id"
                    type="button"
                    class="flex flex-none items-center gap-3 rounded-xl border border-gray-200 bg-white px-4 py-3 text-start transition-colors hover:border-primary-400 dark:border-gray-700 dark:bg-gray-900"
                    @click="till.selectHistoryOrder(order)"
                >
                    <span class="min-w-0 flex-1">
                        <span class="flex items-center gap-2">
                            <span class="truncate text-sm font-semibold text-gray-950 dark:text-white">{{ order.partner?.name ?? 'Walk-in' }}</span>

                            <span
                                v-if="order.is_invoiced"
                                class="flex-none rounded bg-primary-100 px-1.5 py-0.5 text-[0.625rem] font-bold uppercase text-primary-700 dark:bg-primary-500/20 dark:text-primary-300"
                            >Invoice</span>
                        </span>

                        <span class="block truncate font-mono text-xs text-gray-500 dark:text-gray-400">
                            {{ order.reference }} &middot; {{ formatDate(order.ordered_at) }}
                        </span>
                    </span>

                    <span class="flex-none font-mono text-sm font-semibold tabular-nums text-gray-950 dark:text-white">
                        {{ till.money(order.amount_total) }}
                    </span>
                </button>

                <p v-if="!orders.length" class="p-4 text-center text-sm text-gray-500 dark:text-gray-400">
                    {{ state.historyLoading ? '...' : till.t('history.empty') }}
                </p>
            </div>

            <div class="flex flex-none items-center justify-between text-xs text-gray-500 dark:text-gray-400">
                <button
                    type="button"
                    class="rounded-lg border border-gray-200 px-3 py-1.5 disabled:opacity-40 dark:border-gray-700"
                    :disabled="state.historyPage <= 1"
                    @click="till.goToHistoryPage(state.historyPage - 1)"
                >
                    &larr;
                </button>

                <span class="font-mono tabular-nums">{{ state.historyPage }}/{{ Math.max(state.historyLastPage, 1) }}</span>

                <button
                    type="button"
                    class="rounded-lg border border-gray-200 px-3 py-1.5 disabled:opacity-40 dark:border-gray-700"
                    :disabled="state.historyPage >= state.historyLastPage"
                    @click="till.goToHistoryPage(state.historyPage + 1)"
                >
                    &rarr;
                </button>
            </div>
        </template>

        <template v-else>
            <div class="flex flex-none items-center gap-2">
                <button
                    type="button"
                    class="flex-none rounded-lg border border-gray-200 bg-white px-3 py-1.5 text-xs font-semibold text-gray-950 hover:border-gray-300 dark:border-gray-700 dark:bg-gray-900 dark:text-white"
                    @click="backToList()"
                >
                    &larr; Invoices
                </button>

                <div class="min-w-0 flex-1 text-end">
                    <p class="truncate text-sm font-semibold text-gray-950 dark:text-white">{{ selected.partner?.name ?? 'Walk-in' }}</p>
                    <p class="truncate font-mono text-xs text-gray-500 dark:text-gray-400">{{ selected.reference }}</p>
                </div>
            </div>

            <div class="flex min-h-0 flex-auto flex-col overflow-y-auto rounded-lg border border-gray-100 dark:border-gray-800">
                <div
                    v-for="line in lines"
                    :key="line.id"
                    class="flex items-center gap-2 border-b border-gray-100 px-3 py-2.5 dark:border-gray-800"
                    :class="state.refundLines[line.id] ? '' : 'opacity-50'"
                >
                    <span class="min-w-0 flex-1">
                        <span class="block truncate text-sm font-medium text-gray-950 dark:text-white">{{ line.full_product_name }}</span>

                        <span class="block font-mono text-xs tabular-nums text-gray-500 dark:text-gray-400">
                            {{ line.qty + 0 }} &times; {{ till.money(line.price_unit) }}
                            <template v-if="state.refundLines[line.id]"> &middot; max {{ state.refundLines[line.id].refundable }}</template>
                        </span>
                    </span>

                    <template v-if="state.refundLines[line.id]">
                        <button
                            type="button"
                            class="flex size-8 flex-none items-center justify-center rounded-lg border border-gray-200 text-lg text-gray-600 hover:bg-gray-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
                            @click="step(line.id, -1)"
                        >&minus;</button>

                        <span class="w-8 flex-none text-center font-mono text-sm font-semibold tabular-nums text-gray-950 dark:text-white">
                            {{ state.refundLines[line.id].qty }}
                        </span>

                        <button
                            type="button"
                            class="flex size-8 flex-none items-center justify-center rounded-lg border border-gray-200 text-lg text-gray-600 hover:bg-gray-50 dark:border-gray-700 dark:text-gray-300 dark:hover:bg-gray-800"
                            @click="step(line.id, 1)"
                        >+</button>
                    </template>

                    <span v-else class="flex-none text-xs text-gray-500 dark:text-gray-400">Returned</span>
                </div>
            </div>

            <p v-if="state.refundError" class="flex-none text-sm text-danger-600 dark:text-danger-400">{{ state.refundError }}</p>

            <div class="flex flex-none gap-2">
                <button
                    v-if="till.canRefundSelected()"
                    type="button"
                    class="flex-none rounded-lg border border-gray-200 bg-white px-3 text-sm font-medium text-gray-600 hover:bg-gray-50 dark:border-gray-700 dark:bg-gray-900 dark:text-gray-300"
                    @click="refundAll()"
                >
                    Select all
                </button>

                <button
                    type="button"
                    class="flex min-h-11 flex-1 items-center justify-center rounded-lg bg-primary-600 text-sm font-semibold text-white hover:bg-primary-700 disabled:bg-gray-200 disabled:text-gray-400 dark:disabled:bg-gray-800"
                    :disabled="till.refundTotalQty() <= 0 || state.historyBusyId === selected.id"
                    @click="confirmReturn()"
                >
                    Confirm Return
                    <span v-if="till.refundTotalQty() > 0" class="ms-2 font-mono tabular-nums">&middot; {{ till.refundTotalQty() }}</span>
                </button>
            </div>
        </template>
    </div>
</template>