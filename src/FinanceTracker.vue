<template>
  <div class="finance-tracker">
    <header class="tracker-header">
      <h1>Finance Tracker</h1>
      <p>Track incomes, expenses, and your budget in one place.</p>
    </header>

    <section class="tracker-controls">
      <form @submit.prevent="addTransaction">
        <div class="field-row">
          <label>Description</label>
          <input v-model="newDescription" type="text" placeholder="e.g. Groceries" required />
        </div>

        <div class="field-row">
          <label>Amount</label>
          <input v-model.number="newAmount" type="number" step="0.01" placeholder="0.00" required />
        </div>

        <div class="field-row">
          <label>Type</label>
          <select v-model="newType">
            <option value="income">Income</option>
            <option value="expense">Expense</option>
          </select>
        </div>

        <button type="submit" class="primary-btn">Add Transaction</button>
      </form>

      <div class="budget-row">
        <label>Budget Limit</label>
        <input v-model.number="budgetLimit" type="number" min="0" step="1" />
      </div>

      <div class="filter-row">
        <label>Filter</label>
        <select v-model="filterType">
          <option value="all">All</option>
          <option value="income">Income</option>
          <option value="expense">Expense</option>
        </select>
      </div>
    </section>

    <section class="summary-panel">
      <div class="summary-card">
        <span>Total Income</span>
        <strong>{{ formattedCurrency(totalIncome) }}</strong>
      </div>
      <div class="summary-card">
        <span>Total Expenses</span>
        <strong>{{ formattedCurrency(totalExpenses) }}</strong>
      </div>
      <div class="summary-card">
        <span>Balance</span>
        <strong :class="{ negative: balance < 0 }">{{ formattedCurrency(balance) }}</strong>
      </div>
      <div class="summary-card">
        <span>Budget Status</span>
        <strong>{{ budgetStatus }}</strong>
      </div>
    </section>

    <section class="transactions-section">
      <h2>Transactions</h2>
      <div v-if="filteredTransactions.length === 0" class="empty-state">
        No transactions yet. Add one above to begin.
      </div>
      <ul class="transaction-list">
        <li v-for="transaction in filteredTransactions" :key="transaction.id" :class="transaction.type">
          <div>
            <p class="desc">{{ transaction.desc }}</p>
            <p class="meta">{{ transaction.type }} • {{ transaction.date }}</p>
          </div>
          <div class="amount-row">
            <span>{{ formattedCurrency(transaction.amount) }}</span>
            <button @click="deleteTransaction(transaction.id)" aria-label="Delete transaction">×</button>
          </div>
        </li>
      </ul>
      <button @click="clearAll" class="secondary-btn" :disabled="transactions.length === 0">Clear All</button>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, ref, watch } from 'vue'

type TransactionType = 'income' | 'expense'

type Transaction = {
  id: number
  desc: string
  amount: number
  type: TransactionType
  date: string
}

const STORAGE_KEY = 'finance-tracker-transactions'

const transactions = ref<Transaction[]>([])
const filterType = ref<'all' | TransactionType>('all')
const budgetLimit = ref(1000)
const newDescription = ref('')
const newAmount = ref<number | null>(null)
const newType = ref<TransactionType>('income')

const loadTransactions = () => {
  const saved = localStorage.getItem(STORAGE_KEY)
  if (saved) {
    try {
      transactions.value = JSON.parse(saved)
    } catch {
      transactions.value = []
    }
  }
}

const saveTransactions = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(transactions.value))
}

const filteredTransactions = computed(() => {
  if (filterType.value === 'all') {
    return transactions.value
  }
  return transactions.value.filter((tx) => tx.type === filterType.value)
})

const totalIncome = computed(() => {
  return transactions.value
    .filter((tx) => tx.type === 'income')
    .reduce((sum, tx) => sum + tx.amount, 0)
})

const totalExpenses = computed(() => {
  return transactions.value
    .filter((tx) => tx.type === 'expense')
    .reduce((sum, tx) => sum + tx.amount, 0)
})

const balance = computed(() => totalIncome.value - totalExpenses.value)

const isOverBudget = computed(() => totalExpenses.value > budgetLimit.value)

const expensePercentage = computed(() => {
  if (budgetLimit.value <= 0) return 0
  return Math.min(100, Math.round((totalExpenses.value / budgetLimit.value) * 100))
})

const budgetStatus = computed(() => {
  if (isOverBudget.value) {
    return `Over budget by ${formattedCurrency(totalExpenses.value - budgetLimit.value)}`
  }
  return `${expensePercentage.value}% of budget used`
})

const addTransaction = () => {
  if (!newDescription.value || !newAmount.value) return

  transactions.value.unshift({
    id: Date.now(),
    desc: newDescription.value.trim(),
    amount: newAmount.value,
    type: newType.value,
    date: new Date().toLocaleDateString(),
  })

  newDescription.value = ''
  newAmount.value = null
  newType.value = 'income'
}

const deleteTransaction = (id: number) => {
  transactions.value = transactions.value.filter((tx) => tx.id !== id)
}

const clearAll = () => {
  transactions.value = []
}

const formattedCurrency = (value: number) => {
  return value.toLocaleString(undefined, {
    style: 'currency',
    currency: 'USD',
    minimumFractionDigits: 2,
  })
}

watch(transactions, saveTransactions, { deep: true })
watch(balance, (newBalance) => {
  if (newBalance < 0) {
    console.warn('Balance is negative. Review your expenses.')
  }
})

onMounted(loadTransactions)
</script>

<style scoped>
.finance-tracker {
  max-width: 900px;
  margin: 0 auto;
  padding: 1.5rem;
  color: #1f2937;
}

.tracker-header {
  margin-bottom: 1rem;
}

.tracker-header h1 {
  margin: 0 0 0.25rem;
  font-size: 2rem;
}

.tracker-header p {
  margin: 0;
  color: #4b5563;
}

.tracker-controls,
.summary-panel,
.transactions-section {
  background: #ffffff;
  border-radius: 1rem;
  padding: 1rem 1.25rem;
  box-shadow: 0 2px 12px rgba(15, 23, 42, 0.06);
  margin-bottom: 1rem;
}

.field-row,
.budget-row,
.filter-row {
  display: grid;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.field-row label,
.budget-row label,
.filter-row label {
  font-weight: 600;
}

.field-row input,
.budget-row input,
.filter-row select,
.field-row select {
  border: 1px solid #d1d5db;
  border-radius: 0.75rem;
  padding: 0.75rem 0.9rem;
  font-size: 0.95rem;
}

.primary-btn,
.secondary-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.8rem 1rem;
  border: none;
  border-radius: 0.9rem;
  cursor: pointer;
}

.primary-btn {
  background: #2563eb;
  color: white;
}

.secondary-btn {
  background: #e5e7eb;
  color: #111827;
}

.summary-panel {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1rem;
}

.summary-card {
  padding: 1rem;
  border-radius: 1rem;
  background: #f8fafc;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.summary-card strong {
  font-size: 1.2rem;
}

.summary-card .negative {
  color: #dc2626;
}

.transaction-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 0.75rem;
}

.transaction-list li {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border-radius: 1rem;
  background: #f8fafc;
}

.transaction-list li.income {
  border-left: 4px solid #16a34a;
}

.transaction-list li.expense {
  border-left: 4px solid #dc2626;
}

.desc {
  margin: 0 0 0.25rem;
  font-weight: 600;
}

.meta {
  margin: 0;
  color: #6b7280;
  font-size: 0.9rem;
}

.amount-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.amount-row button {
  border: none;
  background: transparent;
  font-size: 1.25rem;
  color: #6b7280;
  cursor: pointer;
}

.empty-state {
  color: #6b7280;
  padding: 1rem 0;
}
</style>
