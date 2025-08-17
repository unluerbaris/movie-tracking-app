<script setup>
  import Card from './components/Card.vue'
  import Navbar from './components/Navbar.vue'
  import SearchArea from './components/SearchArea.vue'
</script>

<template>
  <Navbar />
  <SearchArea />
  <div class="p-4">
    <h1 class="text-3xl">Movies</h1>
  </div>
  <div className="flex flex-wrap ">
    <Card 
      title="Star Wars Episode 1" 
      score="70" 
      imageUrl="https://m.media-amazon.com/images/M/MV5BODVhNGIxOGItYWNlMi00YTA0LWI3NTctZmQxZGUwZDEyZWI4XkEyXkFqcGc@._V1_.jpg" 
      releaseDate="May 16, 1999"
    />
    <Card />
  </div>
</template>