<template>
  <div class="app">
    <nav class="navbar">
      <div class="nav-brand">Bintang</div>
      <div class="nav-links">
        <router-link to="/">Home</router-link>
        <router-link to="/projects">Projects</router-link>
        <router-link to="/contact">Contact</router-link>
      </div>
    </nav>
    <main>
      <router-view />
    </main>
    <footer class="footer">
      <p>&copy; 2026 Bintang. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
  background-color: #fafafa;
  color: #1a1a1a;
  line-height: 1.5;
}

.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  border-bottom: 1px solid #eaeaea;
}

.nav-brand {
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.5px;
}

.nav-links {
  display: flex;
  gap: 2rem;
}

.nav-links a {
  text-decoration: none;
  color: #1a1a1a;
  font-weight: 500;
  transition: color 0.2s ease;
}

.nav-links a:hover {
  color: #3b82f6;
}

.nav-links .router-link-active {
  color: #3b82f6;
}

main {
  flex: 1;
  max-width: 1200px;
  width: 100%;
  margin: 2rem auto;
  padding: 0 2rem;
}

.footer {
  text-align: center;
  padding: 2rem;
  border-top: 1px solid #eaeaea;
  color: #6b7280;
  font-size: 0.875rem;
}

@media (max-width: 640px) {
  .navbar {
    flex-direction: column;
    gap: 1rem;
    padding: 1rem;
  }
  .nav-links {
    gap: 1.5rem;
  }
  main {
    padding: 0 1rem;
  }
}
</style>