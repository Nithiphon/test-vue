<template>
       
        <div class="Contai col-6 container rounded-3 mt-5 card text-white border-5 border-secondary p-4">
            <div class=" pb-4">
                <h1 class="fw-bold">Test Vue.js</h1>
                <p class="ps-3">Vue + Nuxt + Bootstrap</p>
            </div>
            <div class="Code card p-1 pb-0">
                <h5 class="fw-bold">Code:</h5>
                <pre><code class="language-markup">{{ vueCode }}</code></pre>
            </div>

            <div class="d-flex justify-content-center m-2 mt-5 ">
                <button class="fw-bold fs-5 btn btn-secondary text-white p-3 px-5 border-4 border-light" @click="count++">Count is: {{ count }}</button>
                </div>
    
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

const count = ref(0)

const vueCode = ref(`<template>
    <div>
        <div>
            <button @click="count++">Count is: {{ count }}</button>
        </div>
        <div>
            <div>Count: {{ count }}</div>
            <button @click="count++">+</button>
            <button @click="count--">-</button>      
        </div>  
    </div>
</template>

<script setup>
import { ref } from 'vue'
const count = ref(0)
<\/script>`)

useHead({
    link: [
        {
            rel: 'stylesheet',
            href: 'https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css'
        },
        {
            rel: 'stylesheet',
            href: 'https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/themes/prism-tomorrow.min.css'
        }
    ],
    script: [
        {
            src: 'https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js'
        },
        {
            src: 'https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/prism.min.js'
        },
        {
            src: 'https://cdnjs.cloudflare.com/ajax/libs/prism/1.29.0/components/prism-markup.min.js'
        }
    ]
})

onMounted(() => {
    if (window.Prism) {
        window.Prism.highlightAll()
    }
})
</script>