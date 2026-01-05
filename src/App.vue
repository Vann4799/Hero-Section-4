<script setup lang="ts">
import GyroidChrome from './components/GyroidChrome.vue'
</script>

<template>
  <div class="app-container">
    <GyroidChrome />
    
    <main class="hero">
      <div class="hero-content">
        <h1 class="title">NEURAL<span class="highlight">CHROME</span></h1>
        <p class="subtitle">A triply periodic minimal surface exploration.</p>
        <div class="cta-container">
          <button class="cta-button">EXPLORE NETWORK</button>
        </div>
      </div>
    </main>


  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@400;700;900&display=swap');

:root {
  font-family: 'Outfit', 'Inter', system-ui, -apple-system, sans-serif;
  color: #fff;
  margin: 0;
  overflow: hidden;
}

body {
  margin: 0;
}

.app-container {
  width: 100vw;
  height: 100vh;
  position: relative;
}

.hero {
  position: absolute;
  top: 0;
  left: -9%;
  width: 100%;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
}

.hero-content {
  text-align: center;
  z-index: 10;
  width: 100%;
}

.title {
  font-family: 'Outfit', sans-serif;
  font-size: clamp(4rem, 10vw, 8rem);
  font-weight: 900;
  letter-spacing: -0.02em;
  margin: 0;
  background: linear-gradient(180deg, #fff 30%, #888 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  text-transform: uppercase;
}

.highlight {
  color: #fff;
  -webkit-text-fill-color: #fff;
}

.subtitle {
  font-size: 1.2rem;
  font-weight: 300;
  letter-spacing: 0.2em;
  opacity: 0.6;
  margin-top: 1rem;
  text-transform: uppercase;
}

.cta-container {
  margin-top: 3rem;
  pointer-events: auto;
}

.cta-button {
  background: transparent;
  border: 1px solid rgba(255, 255, 255, 0.2);
  color: #fff;
  padding: 1rem 2rem;
  font-size: 0.9rem;
  letter-spacing: 0.2em;
  cursor: pointer;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
}

.cta-button:hover {
  background: #fff;
  color: #000;
  border-color: #fff;
}


</style>
