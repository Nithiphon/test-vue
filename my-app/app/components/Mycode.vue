
<template>
    <div >
            <div class=" pb-4">
                <h1 class="fw-bold">Test Vue.js</h1>
                <p class="ps-3">Vue + Nuxt + Bootstrap</p>
            </div>
            <div class="Code card p-1 pb-0">
                <h5 class="fw-bold">Code:</h5>
                <pre><code class="language-markup">{{ vueCode }}</code></pre>
            </div>
    </div>
</template>
<script setup>
import { ref, onMounted } from 'vue'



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
import { ref, computed } from 'vue'

const count = ref(0)

const countClass = computed(() =>{
    return {
        'text-success': count.value % 2 === 0,
        'text-danger': count.value % 2 !== 0
    }
})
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