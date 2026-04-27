<script setup>
import { ref, onMounted } from 'vue'

// tempat menyimpan data
const posts = ref([])

// status loading
const loading = ref(true)

// fungsi ambil data dari API
const fetchPosts = async () => {
  try {
    const response = await fetch('https://jsonplaceholder.typicode.com/users')
    const data = await response.json()
    posts.value = data
  } catch (error) {
    console.log('Terjadi error:', error)
  } finally {
    loading.value = false
  }
}

// dijalankan saat halaman pertama kali dibuka
onMounted(() => {
  fetchPosts()
})
</script>

<template>
  <div>
    <h1>Data Posts</h1>

    <!-- jika masih loading -->
    <p v-if="loading">Loading...</p>

    <!-- jika data sudah ada -->
    <ul v-else>
      <li v-for="post in posts" :key="post.id">
       
<a href="#" class="bg-neutral-primary-soft block max-w-sm p-6 border border-default rounded-base shadow-xs hover:bg-neutral-secondary-medium">
    <h5 class="mb-3 text-2xl font-semibold tracking-tight text-heading leading-8">{{ post.name }}</h5>
    <p class="text-body">{{ post.email }}</p>
</a>

      </li> 
    </ul>
  </div>
</template>
