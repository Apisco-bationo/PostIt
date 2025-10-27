<script>
import axios from "axios";

export default {
  data() {
    return {
      note: null,
      error: null,
      loading: true,
    };
  },
  async created() {
    try {
      const id = this.$route.params.id;
      console.log("ID reçu depuis l’URL :", id);

      const response = await axios.get("https://post-it.epi-bluelock.bj/notes");
      const notes = response.data.notes;

      this.note = notes.find(n => n._id === id);

      if (!this.note) {
        this.error = "Note introuvable";
      }
    } catch (error) {
      if (error.response) {
        this.error = `Erreur API (${error.response.status})`;
      } else {
        this.error = "Impossible de contacter le serveur";
      }
    } finally {
      this.loading = false;
    }
  },
  methods: {
    async deleteNote() {
      if (!confirm("Voulez-vous vraiment supprimer cette note ?")) {
        return;
      }

      try {
        await axios.delete(`https://post-it.epi-bluelock.bj/notes/${this.note._id}`);
        alert("Note supprimée avec succès !");
        this.$router.push("/"); 
      } catch (error) {
        console.error(error);
        this.error = "Échec de la suppression de la note.";
      }
    }
  }
};
</script>


<template>
  <div class="container">
    <!-- Message erreur -->
    <div v-if="error" class="alert alert-danger text-center">{{ error }}</div>

    <!-- Loader -->
    <div v-else-if="loading" class="text-center p-4">
      Chargement des détails...
    </div>

    <!-- Détails de la note -->
    <div v-else-if="note" class="card note-card shadow h-100 border-0">
      <div class="card-body d-flex flex-column">
        <h5 class="card-title fw-bold">{{ note.title }}</h5>
        <p class="card-text flex-grow-1">{{ note.content }}</p>

        <div class="d-flex justify-content-between mt-3">
          <router-link :to="`/edit/${note._id}`" class="btn btn-sm btn-outline-primary">
            Modifier
          </router-link>

          <button @click="deleteNote" class="btn btn-sm btn-outline-danger">
            Supprimer
          </button>
        </div>
      </div>
    </div>
  </div>
</template>
