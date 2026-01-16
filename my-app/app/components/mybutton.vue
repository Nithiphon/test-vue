<template>
    <div class="d-flex justify-content-center m-2 mt-5 ">
        <button class="fw-bold fs-5 btn btn-secondary text-white p-3 px-5 border-4 border-light" @click="count++">Count is: {{ count }}</button>
    </div>
    
    
</template>


<script setup>
import { ref, onMounted } from 'vue'

const count = ref(0)
</script>