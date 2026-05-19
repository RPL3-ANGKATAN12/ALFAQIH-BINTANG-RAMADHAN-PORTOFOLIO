<template>
  <div class="contact">
    <div class="contact-info">
      <h1>Hubungi Saya</h1>
      <p>Saya selalu terbuka untuk diskusi menarik, kolaborasi proyek, atau sekadar ngobrol santai.</p>
      
      <div class="contact-details">
        <div class="detail-item">
          <span class="emoji">📧</span>
          <div>
            <strong>Email</strong>
            <a href="mailto:bintang@example.com">abr300908@gmail.com</a>
          </div>
        </div>
        <div class="detail-item">
          <span class="emoji">📱</span>
          <div>
            <strong>Telepon</strong>
            <span>081617362003</span>
          </div>
        </div>
        <div class="detail-item">
          <span class="emoji">📍</span>
          <div>
            <strong>Lokasi</strong>
            <span>Batam, Indonesia</span>
          </div>
        </div>
      </div>
      
      <div class="social-links">
        <a href="https://github.com/abr300908-png" target="_blank">GitHub</a>
        <a href="#" target="_blank">LinkedIn</a>
        <a href="https://www.instagram.com/bntgr_24/" target="_blank">Instagram</a>
        <a href="#" target="_blank">Twitter</a>
      </div>
    </div>
    
    <div class="contact-form">
      <form @submit.prevent="handleSubmit">
        <div class="form-group">
          <input type="text" placeholder="Nama lengkap" v-model="form.name" required />
        </div>
        <div class="form-group">
          <input type="email" placeholder="Alamat email" v-model="form.email" required />
        </div>
        <div class="form-group">
          <input type="text" placeholder="Subjek" v-model="form.subject" required />
        </div>
        <div class="form-group">
          <textarea rows="5" placeholder="Tulis pesan Anda di sini..." v-model="form.message" required></textarea>
        </div>
        <button type="submit" class="submit-btn">Kirim Pesan</button>
        <p v-if="submitted" class="success-message">Terima kasih! Pesan Anda telah terkirim.</p>
      </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  name: '',
  email: '',
  subject: '',
  message: ''
})
const submitted = ref(false)

const handleSubmit = () => {
  // Simulasi pengiriman (bisa diintegrasikan dengan API nanti)
  console.log('Form submitted:', form.value)
  submitted.value = true
  setTimeout(() => {
    submitted.value = false
  }, 3000)
  // Reset form
  form.value = { name: '', email: '', subject: '', message: '' }
}
</script>

<style scoped>
.contact {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  animation: fadeIn 0.5s ease;
}

.contact-info h1 {
  font-size: 2.5rem;
  font-weight: 700;
  margin-bottom: 1rem;
}

.contact-info p {
  color: #4b5563;
  margin-bottom: 2rem;
  font-size: 1.125rem;
}

.contact-details {
  margin-bottom: 2rem;
}

.detail-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

.emoji {
  font-size: 1.5rem;
  width: 2rem;
}

.detail-item strong {
  display: block;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.detail-item a, .detail-item span {
  color: #4b5563;
  text-decoration: none;
}

.detail-item a:hover {
  color: #3b82f6;
}

.social-links {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.social-links a {
  text-decoration: none;
  color: #1a1a1a;
  font-weight: 500;
  border-bottom: 1px solid transparent;
  transition: all 0.2s;
}

.social-links a:hover {
  color: #3b82f6;
  border-bottom-color: #3b82f6;
}

.contact-form {
  background: white;
  padding: 2rem;
  border-radius: 1.5rem;
  box-shadow: 0 10px 15px -3px rgba(0,0,0,0.05);
  border: 1px solid #edf2f7;
}

.form-group {
  margin-bottom: 1.25rem;
}

input, textarea {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 1px solid #e2e8f0;
  border-radius: 0.75rem;
  font-family: inherit;
  font-size: 1rem;
  transition: border 0.2s, box-shadow 0.2s;
}

input:focus, textarea:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59,130,246,0.1);
}

.submit-btn {
  background-color: #1a1a1a;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 2rem;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s;
  width: 100%;
}

.submit-btn:hover {
  background-color: #3b82f6;
}

.success-message {
  margin-top: 1rem;
  padding: 0.75rem;
  background-color: #d1fae5;
  color: #065f46;
  border-radius: 0.75rem;
  text-align: center;
  font-size: 0.875rem;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 768px) {
  .contact {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}
</style>