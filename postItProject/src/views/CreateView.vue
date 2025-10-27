<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'

const title = ref('')
const content = ref('')
const loading = ref(false)

const router = useRouter()

async function addNote() {
  if (!title.value.trim() || !content.value.trim()) {
    alert('Titre et contenu requis')
    return
  }

  loading.value = true
  try {
    const payload = {
      title: title.value,
      content: [content.value],
    }

    console.log('Payload envoyé :', payload)

    const res = await axios.post('https://post-it.epi-bluelock.bj/notes', payload)
    console.log('Réponse :', res.data)

    router.push('/')
  } catch (err: any) {
    console.error('Erreur :', err.response?.data ?? err.message)
  }
  loading.value = false
}
</script>

<template>
  <div class="untree_co-section">
    <div class="container">
      <div class="row justify-content-center">
        <div class="col-md-10 mb-5">
          <div class="container mt-5">
            <h1 class="mb-4">Ajouter un nouveau post</h1>
            <form @submit.prevent="addNote">
              <div class="mb-3">
                <label for="postTitle" class="form-label">Titre du post</label>
                <input
                  type="text"
                  class="form-control"
                  id="postTitle"
                  placeholder="Entrez le titre ici"
                  v-model="title"
                />
              </div>

              <div class="mb-3">
                <label for="postContent" class="form-label">Contenu du post</label>
                <textarea
                  class="form-control"
                  id="postContent"
                  rows="8"
                  placeholder="Écrivez votre contenu ici..."
                  v-model="content"
                ></textarea>
              </div>

              <button type="submit" class="btn btn-primary" :disabled="loading">
                {{ loading ? 'Envoi...' : 'Ajoutez le post' }}
              </button>
            </form>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
