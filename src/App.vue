<script setup lang="ts">
import { ref, computed, watch } from 'vue'

type TxType = 'income' | 'expense'
interface Transaction {
  id: number
  desc: string
  amount: number
  type: TxType
  date: string
  category?: string
}

const STORAGE_KEY = 'finance:transactions'

const transactions = ref<Transaction[]>(()=> {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    return raw ? JSON.parse(raw) as Transaction[] : []
  } catch {
    return []
  }
})

const filterType = ref<'all' | TxType>('all')
const budgetLimit = ref(1000)
const notificationLog = ref<string[]>([])

const nextId = () => Date.now() + Math.floor(Math.random() * 1000)

function addTransaction(desc: string, amount: number, type: TxType, category = '') {
  if (!desc || !amount) return
  transactions.value.unshift({
    id: nextId(),
    desc,
    amount: Math.abs(amount),
    type,
    date: new Date().toISOString(),
    category,
  })
}

function deleteTransaction(id: number) {
  transactions.value = transactions.value.filter(t => t.id !== id)
}

function clearAll() {
  transactions.value = []
}

const filteredTransactions = computed(() => {
  if (filterType.value === 'all') return transactions.value
  return transactions.value.filter(t => t.type === filterType.value)
})

const totalIncome = computed(() => transactions.value
  .filter(t => t.type === 'income')
  .reduce((s, t) => s + t.amount, 0))

const totalExpenses = computed(() => transactions.value
  .filter(t => t.type === 'expense')
  .reduce((s, t) => s + t.amount, 0))

const balance = computed(() => totalIncome.value - totalExpenses.value)

const isOverBudget = computed(() => totalExpenses.value > budgetLimit.value)

const expensePercentage = computed(() => {
  if (budgetLimit.value <= 0) return 0
  return Math.min(100, Math.round((totalExpenses.value / budgetLimit.value) * 100))
})

const categorySummary = computed(() => {
  const map = new Map<string, number>()
  for (const t of transactions.value) {
    const key = t.category || 'Uncategorized'
    map.set(key, (map.get(key) || 0) + (t.type === 'expense' ? t.amount : -t.amount))
  }
  return Array.from(map.entries()).map(([category, total]) => ({ category, total }))
})

const budgetStatus = computed(() => {
  if (balance.value >= budgetLimit.value) return 'Healthy'
  if (isOverBudget.value) return 'Over Budget'
  if (balance.value < 0) return 'Negative'
  return 'OK'
})

watch(transactions, (nv) => {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(nv)) } catch {}
}, { deep: true })

watch(balance, (b) => {
  if (b < 0) notificationLog.value.push(`Warning: balance is negative (${b})`)
})

watch(isOverBudget, (v) => {
  if (v) notificationLog.value.push('You are over your budget limit')
})

// small helper for the form
const formDesc = ref('')
const formAmount = ref<number | null>(null)
const formType = ref<TxType>('expense')
const formCategory = ref('')

function submitForm() {
  if (!formDesc.value || !formAmount.value) return
  addTransaction(formDesc.value, formAmount.value, formType.value, formCategory.value)
  formDesc.value = ''
  formAmount.value = null
  formCategory.value = ''
}
</script>

<template>
  <div class="container">
    <h1>Personal Finance Tracker</h1>

    <section class="controls">
      <div>
        <label>Filter:</label>
        <select v-model="filterType">
          <option value="all">All</option>
          <option value="income">Income</option>
          <option value="expense">Expense</option>
        </select>
      </div>
      <div>
        <label>Budget limit:</label>
        <input type="number" v-model.number="budgetLimit" />
      </div>
    </section>

    <section class="add">
      <h2>Add Transaction</h2>
      <input placeholder="Description" v-model="formDesc" />
      <input placeholder="Amount" type="number" v-model.number="formAmount" />
      <input placeholder="Category" v-model="formCategory" />
      <select v-model="formType">
        <option value="expense">Expense</option>
        <option value="income">Income</option>
      </select>
      <button @click="submitForm">Add</button>
      <button @click="clearAll">Clear All</button>
    </section>

    <section class="summary">
      <div>Total Income: <strong>{{ totalIncome }}</strong></div>
      <div>Total Expenses: <strong>{{ totalExpenses }}</strong></div>
      <div>Balance: <strong>{{ balance }}</strong></div>
      <div>Expense % of Budget: <strong>{{ expensePercentage }}%</strong></div>
      <div>Budget Status: <strong>{{ budgetStatus }}</strong></div>
      <div class="progress">
        <div class="bar" :style="{ width: expensePercentage + '%', background: expensePercentage>100 ? '#e74c3c' : '#2ecc71' }"></div>
      </div>
    </section>

    <section class="transactions">
      <h2>Transactions ({{ filteredTransactions.length }})</h2>
      <ul>
        <li v-for="t in filteredTransactions" :key="t.id">
          <div class="left">
            <div class="desc">{{ t.desc }}</div>
            <div class="meta">{{ new Date(t.date).toLocaleString() }} • {{ t.category || '—' }}</div>
          </div>
          <div class="right">
            <div :class="['amount', t.type]">{{ t.type === 'expense' ? '-' : '+' }}{{ t.amount }}</div>
            <button @click="deleteTransaction(t.id)">Delete</button>
          </div>
        </li>
      </ul>
    </section>

    <section class="notifications" v-if="notificationLog.length">
      <h3>Notifications</h3>
      <ul>
        <li v-for="(n, i) in notificationLog" :key="i">{{ n }}</li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
.container{max-width:900px;margin:20px auto;padding:16px;font-family:system-ui,Segoe UI,Roboto}
.controls{display:flex;gap:16px;align-items:center;margin-bottom:12px}
.add input, .add select{margin-right:8px}
.summary{margin:12px 0}
.progress{height:12px;background:#eee;border-radius:6px;overflow:hidden;margin-top:6px}
.bar{height:100%}
.transactions ul{list-style:none;padding:0}
.transactions li{display:flex;justify-content:space-between;padding:8px;border-bottom:1px solid #eee}
.amount.income{color:#2ecc71}
.amount.expense{color:#e74c3c}
.notifications{margin-top:12px;background:#fff8e1;padding:8px;border-radius:4px}
</style>


