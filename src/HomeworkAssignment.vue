<template>
  <div class="container">
    <h1>Personal Finance Tracker</h1>

    <!-- Add Transaction -->
    <div class="form">
      <input
        v-model="desc"
        type="text"
        placeholder="Description"
      />

      <input
        v-model.number="amount"
        type="number"
        placeholder="Amount"
      />

      <select v-model="type">
        <option value="income">Income</option>
        <option value="expense">Expense</option>
      </select>

      <button @click="addTransaction(desc, amount, type)">
        Add
      </button>
    </div>

    <!-- Filter -->
    <div class="filter">
      <label>Filter:</label>

      <select v-model="filterType">
        <option value="all">All</option>
        <option value="income">Income</option>
        <option value="expense">Expense</option>
      </select>
    </div>

    <!-- Budget -->
    <div>
      <label>Budget Limit:</label>
      <input v-model.number="budgetLimit" type="number" />
    </div>

    <!-- Summary -->
    <div class="summary">
      <h3>Total Income: ${{ totalIncome }}</h3>
      <h3>Total Expenses: ${{ totalExpenses }}</h3>
      <h3>Balance: ${{ balance }}</h3>

      <h3>Status: {{ budgetStatus }}</h3>
    </div>

    <!-- Progress Bar -->
    <div class="progress">
      <div
        class="bar"
        :style="{ width: expensePercentage + '%' }"
      ></div>
    </div>

    <p>{{ expensePercentage.toFixed(0) }}% Used</p>

    <!-- Category Summary -->
    <h3>Category Summary</h3>
    <ul>
      <li
        v-for="(value, key) in categorySummary"
        :key="key"
      >
        {{ key }} : ${{ value }}
      </li>
    </ul>

    <!-- Notifications -->
    <h3>Notifications</h3>
    <ul>
      <li
        v-for="(note, index) in notificationLog"
        :key="index"
      >
        {{ note }}
      </li>
    </ul>

    <!-- Transaction List -->
    <h3>Transactions</h3>

    <table>
      <thead>
        <tr>
          <th>Description</th>
          <th>Amount</th>
          <th>Type</th>
          <th>Date</th>
          <th>Action</th>
        </tr>
      </thead>

      <tbody>
        <tr
          v-for="transaction in filteredTransactions"
          :key="transaction.id"
        >
          <td>{{ transaction.desc }}</td>
          <td>${{ transaction.amount }}</td>
          <td>{{ transaction.type }}</td>
          <td>{{ transaction.date }}</td>
          <td>
            <button
              @click="deleteTransaction(transaction.id)"
            >
              Delete
            </button>
          </td>
        </tr>
      </tbody>
    </table>

    <button class="clear" @click="clearAll">
      Clear All
    </button>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const transactions = ref(
  JSON.parse(localStorage.getItem('transactions')) || []
)

const filterType = ref('all')

const budgetLimit = ref(1000)

const notificationLog = ref([])

const desc = ref('')
const amount = ref(null)
const type = ref('income')

// 1. filteredTransactions
const filteredTransactions = computed(() => {
  if (filterType.value === 'all') {
    return transactions.value
  }

  return transactions.value.filter(
    t => t.type === filterType.value
  )
})

// 2. totalIncome
const totalIncome = computed(() => {
  return transactions.value
    .filter(t => t.type === 'income')
    .reduce((sum, t) => sum + t.amount, 0)
})

// 3. totalExpenses
const totalExpenses = computed(() => {
  return transactions.value
    .filter(t => t.type === 'expense')
    .reduce((sum, t) => sum + t.amount, 0)
})

// 4. balance
const balance = computed(() => {
  return totalIncome.value - totalExpenses.value
})

// 5. isOverBudget
const isOverBudget = computed(() => {
  return totalExpenses.value > budgetLimit.value
})

// 6. expensePercentage
const expensePercentage = computed(() => {
  return Math.min(
    (totalExpenses.value / budgetLimit.value) * 100,
    100
  )
})

// 7. categorySummary
const categorySummary = computed(() => {
  return transactions.value.reduce((acc, t) => {
    acc[t.type] = (acc[t.type] || 0) + t.amount
    return acc
  }, {})
})

// budgetStatus
const budgetStatus = computed(() => {
  return isOverBudget.value
    ? 'Over Budget'
    : 'Within Budget'
})

/* Methods */

function addTransaction(desc, amount, type) {
  if (!desc || amount <= 0) return

  transactions.value.push({
    id: Date.now(),
    desc,
    amount,
    type,
    date: new Date().toLocaleDateString()
  })

  // reset form
  descRef()
}

function descRef() {
  desc.value = ''
  amount.value = null
  type.value = 'income'
}

function deleteTransaction(id) {
  transactions.value =
    transactions.value.filter(
      t => t.id !== id
    )
}

function clearAll() {
  transactions.value = []
}

// Save to localStorage
watch(
  transactions,
  newValue => {
    localStorage.setItem(
      'transactions',
      JSON.stringify(newValue)
    )
  },
  { deep: true }
)

// Negative balance warning
watch(balance, newBalance => {
  if (newBalance < 0) {
    alert('Warning: Balance is negative!')
  }
})

// Over budget notification
watch(isOverBudget, value => {
  if (value) {
    notificationLog.value.push(
      `Budget exceeded on ${new Date().toLocaleString()}`
    )
  }
})
</script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  margin: 0;
  padding: 20px;
}

.container {
  max-width: 800px;
  margin: auto;
  background: white;
  padding: 20px;
  border-radius: 8px;
}

h1,
h3 {
  text-align: center;
}

.form,
.filter {
  display: flex;
  gap: 10px;
  margin-bottom: 15px;
}

input,
select {
  flex: 1;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 8px 15px;
  border: none;
  background: #007bff;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #0056b3;
}

.summary {
  margin: 20px 0;
  padding: 10px;
  background: #f8f9fa;
  border-radius: 5px;
}

.progress {
  width: 100%;
  height: 20px;
  background: #ddd;
  border-radius: 10px;
  overflow: hidden;
}

.bar {
  height: 100%;
  background: green;
}

ul {
  padding-left: 20px;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 15px;
}

th,
td {
  border: 1px solid #ccc;
  padding: 10px;
  text-align: center;
}

th {
  background: #007bff;
  color: white;
}

.clear {
  width: 100%;
  margin-top: 15px;
  background: red;
}

.clear:hover {
  background: darkred;
}

@media (max-width: 768px) {
  .form,
  .filter {
    flex-direction: column;
  }
}
</style>