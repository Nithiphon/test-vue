<template>
    <div class="d-flex justify-content-center m-2 mt-5 ">
        <button class="fw-bold fs-5 text-white p-3 px-5 border-4 border-light" :class="outputBackground" @click="count++">
            Count is:{{ count }}</button>
    </div>
    
    
</template>


<script setup>
import { ref, computed } from 'vue'

const count = ref(0)
const countClass = computed(() =>{
    return {
        'text-success': count.value % 2 === 0,
        'text-danger': count.value % 2 !== 0
    }
    })

const outputBackground = computed(() => {
    return count.value % 2 === 0 ? 'btn btn-success' : 'btn btn-danger'
})
</script>