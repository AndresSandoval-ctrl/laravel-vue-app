<template>
    <div>
        <h1>Laravel + Vue 3 + Composition API</h1>

        <p>{{ message }}</p>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const message = ref('Vue 3 funcionando correctamente')
</script>
