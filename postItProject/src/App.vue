<script setup lang="ts">
import { RouterLink } from 'vue-router';


</script>
<template>
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark shadow">
    <div class="container-fluid">
      <a class="navbar-brand fw-bold" href="#">📌 PostIt</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><router-link class="nav-link active" to="/">Accueil</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="/create">Mes Notes</router-link></li>
          <li class="nav-item"><router-link class="nav-link" to="#">Paramètres</router-link></li>
        </ul>
      </div>
    </div>
    </nav>
  <RouterView />
    <footer class="bg-dark text-white text-center py-3 mt-auto">
    <p class="mb-0 small">© 2025 PostIt | Créé par Manetti</p>
  </footer>
</template>

