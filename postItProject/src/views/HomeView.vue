<script>
import { RouterLink } from "vue-router";
import axios from "axios";

export default {
  data() {
    return {
      notes: [],
      error: null,
      searchQuery: "", 
    };
  },
  computed: {
    filteredNotes() {
      if (!this.searchQuery.trim()) {
        return this.notes;
      }
      const q = this.searchQuery.toLowerCase();
      return this.notes.filter(
        (n) =>
          n.title.toLowerCase().includes(q) ||
          (Array.isArray(n.content)
            ? n.content.join(" ").toLowerCase().includes(q)
            : String(n.content).toLowerCase().includes(q))
      );
    },
  },
  async created() {
    try {
      const response = await axios.get("https://post-it.epi-bluelock.bj/notes");
      console.log("Réponse API :", response.data);

      if (Array.isArray(response.data)) {
        this.notes = response.data;
      } else if (response.data.notes) {
        this.notes = response.data.notes;
      } else if (response.data.data) {
        this.notes = response.data.data;
      }
    } catch (error) {
      this.error = "Erreur lors de la récupération des données";
      console.error("Erreur Axios:", error);
    }
  },
};
</script>

<template>
  <!-- BARRE D’ACTIONS -->
  <div class="container py-4">
    <div
      class="d-flex flex-column flex-md-row justify-content-between align-items-center mb-4 gap-3"
    >
      <router-link to="/create" class="btn btn-success px-4">
        ➕ Nouvelle Note
      </router-link>
      <input
        type="text"
        v-model="searchQuery"
        class="form-control shadow-sm w-100 w-md-50"
        placeholder="🔍 Rechercher une note..."
      />
    </div>

    <!-- GRID DES NOTES -->
    <div class="row g-4">
      <div
        class="col-12 col-sm-6 col-lg-4"
        v-for="request in filteredNotes"
        :key="request._id || request.id"
      >
        <div class="card note-card shadow h-100 border-0">
          <div class="card-body d-flex flex-column">
            <h5 class="card-title fw-bold">{{ request.title }}</h5>
            <p class="card-text flex-grow-1">
              {{ Array.isArray(request.content) ? request.content.join(" ") : request.content }}
            </p>
            <div class="d-flex justify-content-between mt-3">
              <RouterLink
                :to="`/detail/${request._id}`"
                class="btn btn-sm btn-outline-primary"
              >
                Détails
              </RouterLink>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
