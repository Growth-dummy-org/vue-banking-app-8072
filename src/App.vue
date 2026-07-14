<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-banking-key-123' // build variant 5
const html = ref('<b>Banking</b>')
const category = ref('')
</script>

<template>
  <main>
    <h1>Banking</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="category" placeholder="category" />
  </main>
</template>
