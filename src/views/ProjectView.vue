<template>
  <div class="projects">
    <h1>Proyek Saya</h1>
    <p class="subtitle">Beberapa karya yang telah saya bangun dengan cinta dan kode.</p>
    
    <div class="projects-grid">
      <div class="project-card" v-for="project in projects" :key="project.id">
        <div class="project-icon">{{ project.icon }}</div>
        <h3>{{ project.title }}</h3>
        <p>{{ project.description }}</p>
        <div class="tech-stack">
          <span v-for="tech in project.tech" :key="tech">{{ tech }}</span>
        </div>
        <a :href="project.link" target="_blank" rel="noopener noreferrer" class="project-link">
          Lihat Detail →
        </a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const projects = ref([
  {
    id: 1,
    icon: '🎨',
    title: 'Creative Portfolio',
    description: 'Portfolio interaktif dengan animasi halus dan transisi halaman.',
    tech: ['Vue 3', 'GSAP', 'SCSS'],
    link: '#'
  },
  {
    id: 2,
    icon: '📱',
    title: 'Weather App',
    description: 'Aplikasi cuaca realtime dengan OpenWeather API dan peta interaktif.',
    tech: ['React', 'Tailwind', 'Axios'],
    link: '#'
  },
  {
    id: 3,
    icon: '🛒',
    title: 'E-Commerce Dashboard',
    description: 'Dashboard admin untuk manajemen produk, pesanan, dan pengguna.',
    tech: ['Vue', 'Pinia', 'Chart.js'],
    link: '#'
  },
  {
    id: 4,
    icon: '📝',
    title: 'Task Manager',
    description: 'Aplikasi todo list dengan drag-and-drop dan penyimpanan lokal.',
    tech: ['Vue', 'VueUse', 'IndexedDB'],
    link: '#'
  },
  {
    id: 5,
    icon: '🧠',
    title: 'Quiz Game',
    description: 'Game kuis edukasi dengan leaderboard dan timer.',
    tech: ['React', 'Framer Motion', 'Firebase'],
    link: '#'
  },
  {
    id: 6,
    icon: '🌐',
    title: 'Company Landing Page',
    description: 'Landing page modern untuk startup teknologi.',
    tech: ['HTML/CSS', 'JavaScript', 'Bootstrap'],
    link: '#'
  }
])
</script>

<style scoped>
.projects {
  animation: fadeIn 0.5s ease;
}

h1 {
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 1rem;
}

.subtitle {
  color: #6b7280;
  margin-bottom: 3rem;
  font-size: 1.125rem;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 2rem;
}

.project-card {
  background: white;
  border-radius: 1.5rem;
  padding: 1.5rem;
  box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
  border: 1px solid #f0f0f0;
  transition: all 0.25s ease;
}

.project-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 20px 25px -12px rgba(0,0,0,0.1);
  border-color: #e2e8f0;
}

.project-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
}

.project-card h3 {
  font-size: 1.25rem;
  font-weight: 600;
  margin-bottom: 0.5rem;
}

.project-card p {
  color: #4b5563;
  margin-bottom: 1rem;
  line-height: 1.5;
}

.tech-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tech-stack span {
  background: #f3f4f6;
  padding: 0.25rem 0.75rem;
  border-radius: 1rem;
  font-size: 0.75rem;
  font-weight: 500;
  color: #1f2937;
}

.project-link {
  text-decoration: none;
  font-weight: 500;
  color: #3b82f6;
  transition: color 0.2s;
}

.project-link:hover {
  color: #1e40af;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 640px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>