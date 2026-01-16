<template>
       
        <div class="Contai col-12 col-lg-6 container rounded-3 mt-5 card text-white border-5 border-secondary p-4">
            
            <Mycode />
            <Mybutton />
    
            <div class="Output mb-4 mt-5 card text-white p-2 border-start border-3 border-0 border-danger">
                <h5 class="fw-bold">Output:</h5>
                <div class="text-center fs-4 fw-bolder">
                    <div class="pb-3">Count: <span :class="countClass">{{ count }}</span></div>

                    <div 
                    class=" text-white p-2 mx-5 mb-4 rounded-3"
                    :class="outputBackground">
                    This is:{{ countName }}</div>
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
const countClass = computed(() =>{
    return {
        'text-success': count.value % 2 === 0,
        'text-danger': count.value % 2 !== 0
    }
    })

const countName = computed(() => {
    return count.value % 2 === 0 ? 'เลขคู่' : 'เลขคี่'
})

const outputBackground = computed(() => {
    return count.value % 2 === 0 ? 'bg-success' : 'bg-danger'
})
</script>