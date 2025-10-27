<script setup>
import { ref, onMounted } from "vue"
import axios from "axios"
import { useRoute, useRouter } from "vue-router"

const route = useRoute()
const router = useRouter()


const title = ref("")
const content = ref("")
const loading = ref(false)

const noteId = route.params.id


onMounted(async () => {
  const res = await axios.get(`https://post-it.epi-bluelock.bj/notes/${noteId}`)
  title.value = res.data.title
  content.value = res.data.content[0]
})


async function updateNote() {
  loading.value = true
  await axios.put(`https://post-it.epi-bluelock.bj/notes/${noteId}`, {
    title: title.value,
    content: [content.value]
  })
  loading.value = false
  router.push("/")
}
</script>

<template>
  <div class="container mt-5">
    <h1>Modifier la note</h1>

    <form @submit.prevent="updateNote">
      <div class="mb-3">
        <label>Titre</label>
        <input v-model="title" class="form-control" />
      </div>

      <div class="mb-3">
        <label>Contenu</label>
        <textarea v-model="content" class="form-control"></textarea>
      </div>

      <button class="btn btn-success" :disabled="loading">
        {{ loading ? "Mise à jour..." : "Mettre à jour" }}
      </button>
    </form>
  </div>
</template>
