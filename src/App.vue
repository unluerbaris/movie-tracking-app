<script setup>
  import { ref, onMounted } from "vue"
  import Card from './components/Card.vue'
  import Navbar from './components/Navbar.vue'
  import SearchArea from './components/SearchArea.vue'
  import { fetchPopularMovies } from "./services/tmdb.js"

  // Fetch popular movies
  const popularMovies = ref([]);
  onMounted(async () => {
    const data = await fetchPopularMovies()
    popularMovies.value = data.results 
  })
</script>

<template>
  <Navbar />
  <SearchArea />
  <div class="p-4">
    <h1 class="text-3xl">Movies</h1>
  </div>
  <div className="flex overflow-x-scroll">
    <Card
      v-for="movie in popularMovies"
      :key="movie.id"
      :title="movie.title"
      :score="movie.vote_average * 10" 
      :imageUrl="`https://image.tmdb.org/t/p/w500${movie.poster_path}`"
      :releaseDate="movie.release_date"
    />
    <Card />
  </div>
</template>