<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const current = ref('0')
const previous = ref('')
const operator = ref(null)
const history = ref([])
const darkMode = ref(true)
const justCalculated = ref(false)

// INPUT
const append = (val) => {
  if (justCalculated.value) {
    current.value = val
    justCalculated.value = false
    return
  }
  if (val === '.' && current.value.includes('.')) return
  if (current.value === '0' && val !== '.') current.value = val
  else current.value += val
}

// CLEAR
const clear = () => {
  current.value = '0'
  previous.value = ''
  operator.value = null
  justCalculated.value = false
}

// BACKSPACE
const backspace = () => {
  if (current.value.length <= 1 || current.value === 'Error') {
    current.value = '0'
  } else {
    current.value = current.value.slice(0, -1)
  }
}

// TOGGLE SIGN
const toggleSign = () => {
  if (current.value === '0' || current.value === 'Error') return
  current.value = current.value.startsWith('-')
    ? current.value.slice(1)
    : '-' + current.value
}

// OPERATOR
const setOperator = (op) => {
  if (operator.value && !justCalculated.value) {
    calculate(false)
  }
  previous.value = current.value
  operator.value = op
  current.value = '0'
  justCalculated.value = false
}

// CALCULATE
const calculate = (addToHistory = true) => {
  if (!operator.value || previous.value === '') return

  const a = parseFloat(previous.value)
  const b = parseFloat(current.value)
  let result

  switch (operator.value) {
    case '+': result = a + b; break
    case '-': result = a - b; break
    case '×': result = a * b; break
    case '÷': result = b === 0 ? 'Error' : a / b; break
    default: return
  }

  const resultStr = result === 'Error' ? 'Error' : parseFloat(result.toFixed(10)).toString()

  if (addToHistory) {
    const now = new Date()
    const time = now.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' })
    history.value.unshift({
      expr: `${a} ${operator.value} ${b}`,
      result: resultStr,
      time
    })
    if (history.value.length > 20) history.value.pop()
  }

  current.value = resultStr
  previous.value = ''
  operator.value = null
  justCalculated.value = true
}

// SCIENTIFIC
const sqrt = () => {
  const n = parseFloat(current.value)
  current.value = n < 0 ? 'Error' : parseFloat(Math.sqrt(n).toFixed(10)).toString()
  justCalculated.value = true
}

const square = () => {
  current.value = parseFloat(Math.pow(parseFloat(current.value), 2).toFixed(10)).toString()
  justCalculated.value = true
}

const percent = () => {
  current.value = parseFloat((parseFloat(current.value) / 100).toFixed(10)).toString()
  justCalculated.value = true
}

// FORMAT DISPLAY
const formatDisplay = (val) => {
  if (val === 'Error') return 'Error'
  if (val.length > 12) {
    const n = parseFloat(val)
    return isNaN(n) ? val : n.toExponential(4)
  }
  return val
}

// KEYBOARD INPUT
const handleKey = (e) => {
  if (e.key >= '0' && e.key <= '9') append(e.key)
  if (e.key === '.') append('.')
  if (e.key === '+') setOperator('+')
  if (e.key === '-') setOperator('-')
  if (e.key === '*') setOperator('×')
  if (e.key === '/') { e.preventDefault(); setOperator('÷') }
  if (e.key === 'Enter' || e.key === '=') calculate()
  if (e.key === 'Backspace') backspace()
  if (e.key === 'Escape') clear()
  if (e.key === '%') percent()
}

onMounted(() => window.addEventListener('keydown', handleKey))
onUnmounted(() => window.removeEventListener('keydown', handleKey))
</script>

<template>
  <div :class="['app', darkMode ? 'dark' : 'light']">
    <div class="calculator">

      <!-- TOP BAR -->
      <div class="top-bar">
        <span class="app-title">Calc</span>
        <button class="theme-toggle" @click="darkMode = !darkMode" :title="darkMode ? 'Light mode' : 'Dark mode'">
          {{ darkMode ? '☀️' : '🌙' }}
        </button>
      </div>

      <!-- DISPLAY -->
      <div class="display">
        <div class="history-preview">
          <span v-if="previous">{{ previous }}</span>
          <span v-if="operator" class="op-preview">{{ operator }}</span>
        </div>
        <div class="result" :class="{ 'result-small': current.length > 9 }">
          {{ formatDisplay(current) }}
        </div>
      </div>

      <!-- BUTTONS -->
      <div class="grid">
        <!-- Row 1: Utility -->
        <button class="btn utility" @click="clear">AC</button>
        <button class="btn utility" @click="toggleSign">+/−</button>
        <button class="btn utility" @click="percent">%</button>
        <button class="btn operator" @click="setOperator('÷')">÷</button>

        <!-- Row 2 -->
        <button class="btn" @click="append('7')">7</button>
        <button class="btn" @click="append('8')">8</button>
        <button class="btn" @click="append('9')">9</button>
        <button class="btn operator" @click="setOperator('×')">×</button>

        <!-- Row 3 -->
        <button class="btn" @click="append('4')">4</button>
        <button class="btn" @click="append('5')">5</button>
        <button class="btn" @click="append('6')">6</button>
        <button class="btn operator" @click="setOperator('-')">−</button>

        <!-- Row 4 -->
        <button class="btn" @click="append('1')">1</button>
        <button class="btn" @click="append('2')">2</button>
        <button class="btn" @click="append('3')">3</button>
        <button class="btn operator" @click="setOperator('+')">+</button>

        <!-- Row 5 -->
        <button class="btn zero" @click="append('0')">0</button>
        <button class="btn" @click="append('.')">.</button>
        <button class="btn operator equals" @click="calculate()">=</button>
      </div>

      <!-- SCIENTIFIC ROW -->
      <div class="sci-row">
        <button class="btn sci" @click="sqrt">√x</button>
        <button class="btn sci" @click="square">x²</button>
        <button class="btn sci" @click="backspace">⌫</button>
      </div>

      <!-- HISTORY -->
      <div class="history" v-if="history.length > 0">
        <div class="history-header">
          <span>History</span>
          <button class="clear-history" @click="history = []">Clear</button>
        </div>
        <div class="history-list">
          <div class="history-item" v-for="(item, i) in history" :key="i">
            <div class="history-expr">{{ item.expr }}</div>
            <div class="history-right">
              <span class="history-result">= {{ item.result }}</span>
              <span class="history-time">{{ item.time }}</span>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700&family=JetBrains+Mono:wght@300;400;500&display=swap');

*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Syne', sans-serif;
}

/* ===== THEME VARS ===== */
.app.dark {
  --bg: #0d0d0f;
  --calc-bg: #1a1a1f;
  --surface: #252530;
  --surface-hover: #2e2e3a;
  --btn-num: #1f1f28;
  --btn-num-hover: #2a2a38;
  --btn-util: #3a3a48;
  --btn-util-hover: #46465a;
  --btn-op: #e07b30;
  --btn-op-hover: #f08c40;
  --btn-op-active: #c46820;
  --text: #f0f0f5;
  --text-muted: #6b6b80;
  --text-op: #ffffff;
  --display-bg: #111116;
  --history-bg: #111116;
  --border: rgba(255,255,255,0.06);
  --shadow: 0 20px 60px rgba(0,0,0,0.6);
}

.app.light {
  --bg: #e8e8ee;
  --calc-bg: #f2f2f7;
  --surface: #ffffff;
  --surface-hover: #f0f0f5;
  --btn-num: #ffffff;
  --btn-num-hover: #f0f0f8;
  --btn-util: #d0d0da;
  --btn-util-hover: #c0c0cc;
  --btn-op: #e07b30;
  --btn-op-hover: #f08c40;
  --btn-op-active: #c46820;
  --text: #1a1a2e;
  --text-muted: #8888a0;
  --text-op: #ffffff;
  --display-bg: #eaeaf2;
  --history-bg: #eaeaf2;
  --border: rgba(0,0,0,0.08);
  --shadow: 0 20px 60px rgba(0,0,0,0.15);
}

/* ===== LAYOUT ===== */
.app {
  min-height: 100vh;
  background: var(--bg);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  transition: background 0.3s ease;
}

.calculator {
  width: 340px;
  background: var(--calc-bg);
  border-radius: 28px;
  padding: 20px;
  box-shadow: var(--shadow);
  border: 1px solid var(--border);
  transition: background 0.3s ease;
}

/* ===== TOP BAR ===== */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  padding: 0 4px;
}

.app-title {
  font-family: 'Syne', sans-serif;
  font-weight: 700;
  font-size: 13px;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.theme-toggle {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 50%;
  width: 36px;
  height: 36px;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
}

.theme-toggle:hover {
  background: var(--surface-hover);
  transform: scale(1.08);
}

/* ===== DISPLAY ===== */
.display {
  background: var(--display-bg);
  border-radius: 18px;
  padding: 18px 20px 16px;
  margin-bottom: 16px;
  min-height: 90px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  align-items: flex-end;
  border: 1px solid var(--border);
}

.history-preview {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  color: var(--text-muted);
  min-height: 20px;
  margin-bottom: 6px;
  display: flex;
  gap: 6px;
}

.op-preview {
  color: var(--btn-op);
}

.result {
  font-family: 'JetBrains Mono', monospace;
  font-size: 42px;
  font-weight: 400;
  color: var(--text);
  line-height: 1;
  letter-spacing: -0.02em;
  transition: font-size 0.15s ease;
  word-break: break-all;
  text-align: right;
}

.result-small {
  font-size: 28px;
}

/* ===== GRID ===== */
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
}

/* ===== BUTTONS ===== */
.btn {
  height: 68px;
  border: none;
  border-radius: 16px;
  font-family: 'Syne', sans-serif;
  font-size: 20px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.12s ease;
  color: var(--text);
  background: var(--btn-num);
  border: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: center;
  -webkit-tap-highlight-color: transparent;
}

.btn:hover {
  background: var(--btn-num-hover);
  transform: translateY(-1px);
}

.btn:active {
  transform: scale(0.93) translateY(0);
  transition: all 0.06s ease;
}

.btn.utility {
  background: var(--btn-util);
  font-size: 17px;
}

.btn.utility:hover {
  background: var(--btn-util-hover);
}

.btn.operator {
  background: var(--btn-op);
  color: var(--text-op);
  font-size: 22px;
}

.btn.operator:hover {
  background: var(--btn-op-hover);
}

.btn.operator:active {
  background: var(--btn-op-active);
}

.btn.equals {
  background: var(--btn-op);
}

.btn.zero {
  grid-column: span 2;
  border-radius: 34px;
  justify-content: flex-start;
  padding-left: 24px;
}

/* ===== SCIENTIFIC ROW ===== */
.sci-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-top: 10px;
}

.btn.sci {
  height: 48px;
  font-size: 14px;
  font-weight: 600;
  border-radius: 12px;
  background: var(--surface);
  color: var(--text-muted);
  letter-spacing: 0.03em;
}

.btn.sci:hover {
  background: var(--surface-hover);
  color: var(--text);
}

/* ===== HISTORY ===== */
.history {
  margin-top: 14px;
  background: var(--history-bg);
  border-radius: 16px;
  border: 1px solid var(--border);
  overflow: hidden;
}

.history-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px 8px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.clear-history {
  background: none;
  border: none;
  color: var(--btn-op);
  font-family: 'Syne', sans-serif;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
  padding: 2px 6px;
  border-radius: 6px;
  transition: all 0.15s;
}

.clear-history:hover {
  background: rgba(224, 123, 48, 0.12);
}

.history-list {
  max-height: 140px;
  overflow-y: auto;
  padding: 0 8px 8px;
}

.history-list::-webkit-scrollbar {
  width: 3px;
}

.history-list::-webkit-scrollbar-track {
  background: transparent;
}

.history-list::-webkit-scrollbar-thumb {
  background: var(--border);
  border-radius: 3px;
}

.history-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 7px 10px;
  border-radius: 10px;
  transition: background 0.15s;
}

.history-item:hover {
  background: var(--surface);
}

.history-expr {
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px;
  color: var(--text-muted);
}

.history-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 2px;
}

.history-result {
  font-family: 'JetBrains Mono', monospace;
  font-size: 13px;
  font-weight: 500;
  color: var(--text);
}

.history-time {
  font-size: 10px;
  color: var(--text-muted);
  opacity: 0.6;
}
</style>