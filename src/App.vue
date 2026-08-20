<script setup lang="ts">
import {ref} from 'vue'

const name1 = ref('')
const name2 = ref('')
const result = ref('')

function calculateLove() {
  result.value = Math.floor(Math.random() * 100) + '%'
  if (name1.value && name2.value) {
    alert(`The love percentage between ${name1.value} and ${name2.value} is ${result.value}`)
  } else {
    alert('Please enter both names')
  }
  if (name1.value === name2.value) {
    alert('You cannot calculate love percentage for the same name')
  }
  if (name1.value == "Dominic" && name2.value == "Remi") {
    alert('Dominic and Remi are a perfect match!')
  }
}
</script>

<template>

  <h1>
    Love Calculator
  </h1>
  <main>
    <div>
      <input type="text" v-model="name1"/>
      <input type="text" v-model="name2"/>
      <button @click="calculateLove">Calculate</button>
    </div>
    <div>
      <p v-if="result">Love Percentage: {{ result }}</p>
    </div>
  </main>
</template>

<style scoped>

</style>
