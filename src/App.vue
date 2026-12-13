<script setup>
import HomePage from './pages/HomePage.vue'
import Background from './components/Background.vue'
</script>

<template>
  <Background />
  <HomePage />
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap');
:root {
  --background: #160A0D;
  --card: #2D1117;
  --accent: #C1123F;
  --highlight: #FF4F81;
  --text: #FFF1F4;
  color: var(--text);
  background: var(--background);
  font-family: 'Manrope', sans-serif;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
}

button,
a {
  font: inherit;
}

a {
  color: inherit;
  text-decoration: none;
}
</style>
