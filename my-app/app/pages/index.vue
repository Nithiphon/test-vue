<template>
       
        <div class="Contai col-6 container rounded-3 mt-5 card text-white border-5 border-secondary p-4">
            
            <Mycode />
            <Mybutton />
    
            <div class="Output mb-4 mt-5 card text-white p-2 border-start border-3 border-0 border-danger">
                <h5 class="fw-bold">Output:</h5>
                <div class="text-center fs-4 fw-bolder">
                    <div class="pb-3">Count: {{ count }}</div>
                    <div class="gap-4 d-flex justify-content-center">
                    <button class="button fw-bolder fs-5 btn btn-success rounded-4 btn-sm m-1 px-5 py-2" @click="count++">+</button>
                    <button class="button fw-bolder fs-5 btn btn-danger  rounded-4 btn-sm m-1 px-5 py-2" @click="count--">-</button>
                    </div>
                </div>
            </div>
    
        </div>
</template>

<style>



.Output {
    background-color: #52616B;
}

.Contai {
    background-color: #1a1a1a;
}

</style>

<script setup>
import { ref, onMounted } from 'vue'
import Mycode from '~/components/Mycode.vue'

const count = ref(0)
</script>