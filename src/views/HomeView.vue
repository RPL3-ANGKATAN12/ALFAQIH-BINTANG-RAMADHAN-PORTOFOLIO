<template>
  <div class="home">
    <section class="hero">
      <div class="hero-content">
        <h1 class="name">ALFAQIH <span class="highlight">BINTANG</span></h1>
        <p class="tagline">Front-end Developer & UI Enthusiast</p>
        <p class="bio">
          Seorang Siswa SMKN 7 Batam Yang Punya Minat Coding
        </p>
        <div class="cta">
          <router-link to="/projects" class="btn btn-primary">Lihat Proyek</router-link>
          <router-link to="/contact" class="btn btn-secondary">Hubungi Saya</router-link>
        </div>
      </div>
      <div class="hero-image">
        <div class="avatar-placeholder">
          <span>😜</span>
        </div>
      </div>
    </section>

    <section class="skills">
      <h2>Keahlian Utama</h2>
      <div class="skills-grid">
        <div class="skill-card">HTML</div>
        <div class="skill-card">CSS</div>
        <div class="skill-card">PHP</div>
        <div class="skill-card">LARAVEL</div>
      
      </div>
    </section>
  </div>
</template>

<style scoped>
.home {
  animation: fadeIn 0.5s ease;
}

.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 3rem;
  flex-wrap: wrap;
  margin-bottom: 4rem;
}

.hero-content {
  flex: 1;
}

.name {
  font-size: 3rem;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 0.5rem;
}

.highlight {
  color: #3b82f6;
}

.tagline {
  font-size: 1.25rem;
  color: #4b5563;
  margin-bottom: 1rem;
}

.bio {
  color: #4b5563;
  max-width: 500px;
  margin-bottom: 2rem;
}

.cta {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  border-radius: 2rem;
  text-decoration: none;
  font-weight: 500;
  transition: all 0.2s ease;
}

.btn-primary {
  background-color: #1a1a1a;
  color: white;
}

.btn-primary:hover {
  background-color: #3b82f6;
  transform: translateY(-2px);
}

.btn-secondary {
  background-color: transparent;
  color: #1a1a1a;
  border: 1px solid #d1d5db;
}

.btn-secondary:hover {
  border-color: #3b82f6;
  color: #3b82f6;
}

.hero-image {
  flex: 0.5;
  display: flex;
  justify-content: center;
}

.avatar-placeholder {
  width: 200px;
  height: 200px;
  background: linear-gradient(135deg, #3b82f6, #1e3a8a);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 5rem;
  box-shadow: 0 20px 25px -5px rgba(0,0,0,0.1);
}

.skills {
  margin-top: 2rem;
}

.skills h2 {
  font-size: 1.875rem;
  font-weight: 600;
  margin-bottom: 2rem;
  text-align: center;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: 1rem;
}

.skill-card {
  background: white;
  padding: 1rem;
  text-align: center;
  border-radius: 1rem;
  box-shadow: 0 1px 3px rgba(0,0,0,0.05);
  border: 1px solid #eaeaea;
  transition: transform 0.2s, box-shadow 0.2s;
}

.skill-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.05);
  border-color: #3b82f6;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  .hero {
    flex-direction: column-reverse;
    text-align: center;
  }
  .cta {
    justify-content: center;
  }
  .bio {
    max-width: 100%;
  }
}
</style>