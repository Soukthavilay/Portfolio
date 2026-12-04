<template>
  <div class="bg-ink text-bone relative">
    <!-- Scroll progress bar -->
    <div class="fixed top-0 left-0 right-0 h-[2px] z-[100] bg-transparent">
      <div ref="progress" class="h-full bg-gradient-to-r from-blood via-gold to-blood origin-left scale-x-0"></div>
    </div>

    <Header />
    <main>
      <Hero />
      <About />
      <Skills />
      <Frameworks />
      <Projects />
      <Contact />
    </main>
    <Footer />
  </div>
</template>

<script lang="ts">
import { defineComponent, ref, onMounted } from 'vue';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

import Header from './components/Header.vue';
import Hero from './components/Hero.vue';
import About from './components/About.vue';
import Skills from './components/Skills.vue';
import Projects from './components/Project.vue';
import Contact from './components/Contact.vue';
import Footer from './components/Footer.vue';
import Frameworks from './components/Framework.vue';

export default defineComponent({
  components: { Header, Hero, About, Skills, Frameworks, Projects, Contact, Footer },
  setup() {
    const progress = ref<HTMLElement | null>(null);

    onMounted(() => {
      // Progress bar
      ScrollTrigger.create({
        start: 0,
        end: () => document.documentElement.scrollHeight - window.innerHeight,
        onUpdate: (self) => {
          if (progress.value) progress.value.style.transform = `scaleX(${self.progress})`;
        },
      });

      ScrollTrigger.refresh();
    });

    return { progress };
  },
});
</script>

<style scoped>
main { position: relative; }
</style>
