<script setup>
import { ref } from 'vue'
import MainHeader from './components/MainHeader.vue'

// Картинки питомцев
const adoptedAnimals = ref([
  { id: 1, avatar: '/image/adopted1.jpg' },
  { id: 2, avatar: '/image/adopted2.jpg' },
  { id: 3, avatar: '/image/adopted3.jpg' },
  { id: 4, avatar: '/image/adopted4.jpg' },
])

// Данные волонтеров
const volunteers = ref([
  {
    id: 1,
    name: 'Елена Вишневская',
    badge: 'Больше всех пристроила питомцев',
    avatar: '/image/elena.png',
    line1: 'Пристроила питомцев: 37',
    line2: 'Курирует питомцев: 71',
  },
  {
    id: 2,
    name: 'Ярослав Друнов',
    badge: 'Больше всех пожертвовал',
    avatar: '/image/yaroslav.png',
    line1: 'Пожертвовал более 50',
    line2: 'тысяч рублей',
  },
  {
    id: 3,
    name: 'Марина Бутер',
    badge: 'Больше всех вылечила',
    avatar: '/image/marina.png',
    line1: 'Вылечила более 80',
    line2: 'питомцев',
  },
])

const email = ref('')

const handleSubscribe = () => {
  if (email.value) {
    alert(`Спасибо за подписку! Отчеты будут приходить на: ${email.value}`)
    email.value = ''
  }
}
</script>

<template>
  <div class="app-container">
    <MainHeader />

    <section class="volunteers-section">
      <div class="section-container">
        <div class="adopted-block">
          <h2 class="section-title">Нашли хозяина</h2>
          <div class="adopted-gallery">
            <div v-for="animal in adoptedAnimals" :key="animal.id" class="adopted-avatar-wrapper">
              <img :src="animal.avatar" alt="Питомец" class="adopted-avatar" />
            </div>
            <span class="adopted-more">+1523 животных</span>
          </div>
        </div>

        <h2 class="section-title text-center">Самые активные волонтеры</h2>

        <div class="volunteers-grid">
          <div v-for="volunteer in volunteers" :key="volunteer.id" class="volunteer-card">
            <div class="card-top-content">
              <div class="volunteer-avatar-wrapper">
                <img :src="volunteer.avatar" :alt="volunteer.name" class="volunteer-img" />
              </div>
              <h3 class="volunteer-name">{{ volunteer.name }}</h3>
              <span class="volunteer-badge">{{ volunteer.badge }}</span>
            </div>

            <div class="volunteer-stats">
              <p class="stat-line">{{ volunteer.line1 }}</p>
              <p class="stat-line sub-text">{{ volunteer.line2 }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="advantages-section">
      <div class="section-container">
        <h2 class="section-title text-center no-margin-top">Преимущества платформы</h2>

        <div class="advantages-grid">
          <div class="advantage-item">
            <div class="advantage-icon-box">
              <svg viewBox="0 0 24 24" class="inline-svg-icon">
                <path
                  d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z"
                />
              </svg>
            </div>
            <div class="advantage-text">
              <h4 class="advantage-title">Честность</h4>
              <p class="advantage-desc">Все волонтеры верифицированы</p>
            </div>
          </div>

          <div class="advantage-item">
            <div class="advantage-icon-box">
              <svg viewBox="0 0 24 24" class="inline-svg-icon">
                <path
                  d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-9 14l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"
                />
              </svg>
            </div>
            <div class="advantage-text">
              <h4 class="advantage-title">Прозрачность и безопасность</h4>
              <p class="advantage-desc">Все средства под контролем платформы</p>
            </div>
          </div>

          <div class="advantage-item">
            <div class="advantage-icon-box">
              <svg viewBox="0 0 24 24" class="inline-svg-icon">
                <path
                  d="M22 5.72l-4.6-3.86-1.29 1.53 4.6 3.86L22 5.72zM7.88 3.39L6.6 1.86 2 5.71l1.29 1.53 4.59-3.85zM12.5 8H11v6l5.25 3.15.75-1.23-4.5-2.67V8zM12 4c-4.97 0-9 4.03-9 9s4.03 9 9 9 9-4.03 9-9-4.03-9-9-9zm0 16c-3.86 0-7-3.14-7-7s3.14-7 7-7 7 3.14 7 7-3.14 7-7 7z"
                />
              </svg>
            </div>
            <div class="advantage-text">
              <h4 class="advantage-title">Удобство</h4>
              <p class="advantage-desc">Быстрое пожертвование</p>
            </div>
          </div>

          <div class="advantage-item">
            <div class="advantage-icon-box">
              <svg viewBox="0 0 24 24" class="inline-svg-icon">
                <path
                  d="M12 22c1.1 0 2-.9 2-2h-4c0 1.1.89 2 2 2zm6-6v-5c0-3.07-1.64-5.64-4.5-6.32V4c0-.83-.67-1-1.5-1s-1.5.17-1.5 1v.68C7.63 5.36 6 7.92 6 11v5l-2 2v1h16v-1l-2-2zm-2 1H8v-6c0-2.48 1.51-4.5 4-4.5s4 2.02 4 4.5v6z"
                />
              </svg>
            </div>
            <div class="advantage-text">
              <h4 class="advantage-title">Подписка на уведомления</h4>
              <p class="advantage-desc">Будьте в курсе всех новостей</p>
            </div>
          </div>
        </div>

        <div class="subscribe-card">
          <h3 class="subscribe-title">Узнай, на что будут<br />потрачены средства</h3>
          <p class="subscribe-subtitle">Подпишись на ежемесячный отчет</p>

          <form @submit.prevent="handleSubscribe" class="subscribe-form">
            <div class="input-wrapper">
              <input
                v-model="email"
                type="email"
                placeholder="Введите свой email"
                class="subscribe-input"
                required
              />
              <button type="submit" class="subscribe-btn">Подписаться</button>
            </div>
          </form>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Marmelad&display=swap');

.app-container {
  font-family: 'Marmelad', sans-serif;
  width: 100%;
  background-color: #ffffff;
}

/* СЕКЦИЯ ВОЛОНТЕРОВ */
.volunteers-section {
  width: 100%;
  padding: 80px 0 60px 0;
  background: linear-gradient(to top, #bde0ff 0%, #ffffff 100%);
}

.section-container {
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 40px;
}

.section-title {
  font-size: 64px;
  color: #000000;
  font-weight: 400;
  margin: 0;
  letter-spacing: -1px;
}

.text-center {
  text-align: center;
  margin-top: 90px;
  margin-bottom: 60px;
}

.no-margin-top {
  margin-top: 0 !important;
  margin-bottom: 70px;
}

/* КРУГЛЯШКИ ПИТОМЦЕВ */
.adopted-block {
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 50px;
  width: 100%;
}
.adopted-gallery {
  display: flex;
  align-items: center;
  gap: 24px;
}
.adopted-avatar-wrapper {
  width: 110px;
  height: 110px;
  border-radius: 50%;
  overflow: hidden;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.adopted-avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.adopted-more {
  font-size: 14px;
  color: #5678ff;
  margin-left: 10px;
  white-space: nowrap;
}

/* КАРТОЧКИ ВОЛОНТЕРОВ */
.volunteers-grid {
  display: flex;
  justify-content: space-between;
  gap: 30px;
  width: 100%;
}
.volunteer-card {
  flex: 1;
  max-width: 360px;
  background: rgba(255, 255, 255, 0.65);
  backdrop-filter: blur(5px);
  border-radius: 40px;
  padding: 50px 30px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 10px 30px rgba(86, 120, 255, 0.03);
  transition: transform 0.3s ease;
}
.volunteer-card:hover {
  transform: translateY(-5px);
}
.card-top-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  min-height: 340px;
}
.volunteer-avatar-wrapper {
  width: 190px;
  height: 190px;
  border-radius: 50%;
  overflow: hidden;
  margin-bottom: 25px;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
}
.volunteer-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.volunteer-name {
  font-size: 36px;
  color: #000000;
  font-weight: 400;
  margin-bottom: 6px;
  line-height: 1.1;
  text-align: center;
}
.volunteer-badge {
  font-size: 14px;
  color: #5678ff;
  display: inline-block;
  text-align: center;
}
.volunteer-stats {
  width: 100%;
  text-align: center;
  margin-top: auto;
}
.stat-line {
  font-size: 26px;
  line-height: 1.2;
  color: #000000;
  font-weight: 400;
  margin: 0;
}
.sub-text {
  font-size: 24px;
  margin-top: 2px;
}

/* СЕКЦИЯ ПРЕИМУЩЕСТВ (ИСПРАВЛЕНА СЕТКА) */
.advantages-section {
  width: 100%;
  padding: 60px 0 120px 0;
  background-color: #ffffff;
}

.advantages-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr); /* Исправлено: блоки больше не будут сжиматься */
  column-gap: 120px;
  row-gap: 50px;
  margin-bottom: 90px;
}

.advantage-item {
  display: flex;
  align-items: flex-start;
  gap: 20px;
}

.advantage-icon-box {
  width: 44px;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.inline-svg-icon {
  width: 100%;
  height: 100%;
  fill: #5678ff;
}

.advantage-text {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.advantage-title {
  font-size: 28px;
  color: #000000;
  font-weight: 400;
  margin: 0;
  line-height: 1.2;
}

.advantage-desc {
  font-size: 18px;
  color: #666666;
  margin: 0;
}

/* КАРТОЧКА ПОДПИСКИ */
.subscribe-card {
  width: 100%;
  max-width: 900px;
  margin: 0 auto;
  background: linear-gradient(135deg, #bde0ff 0%, #d5e1ff 100%);
  border-radius: 50px;
  padding: 60px 80px;
  box-shadow: 0 15px 35px rgba(86, 120, 255, 0.05);
}

.subscribe-title {
  font-size: 48px;
  color: #000000;
  font-weight: 400;
  margin: 0 0 10px 0;
  line-height: 1.15;
}

.subscribe-subtitle {
  font-size: 20px;
  color: #333333;
  margin: 0 0 40px 0;
}

.subscribe-form {
  width: 100%;
}

.input-wrapper {
  display: flex;
  align-items: center;
  background: #ffffff;
  border-radius: 40px;
  padding: 8px 10px 8px 25px;
  width: 100%;
  max-width: 580px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.02);
}

.subscribe-input {
  flex: 1;
  border: none;
  outline: none;
  font-family: 'Marmelad', sans-serif;
  font-size: 18px;
  color: #000000;
  background: transparent;
}

.subscribe-input::placeholder {
  color: #999999;
}

.subscribe-btn {
  background: #a0bfff;
  color: #000000;
  border: none;
  outline: none;
  font-family: 'Marmelad', sans-serif;
  font-size: 18px;
  padding: 14px 35px;
  border-radius: 30px;
  cursor: pointer;
  transition:
    background 0.2s ease,
    transform 0.1s ease;
}

.subscribe-btn:hover {
  background: #8cafff;
}

.subscribe-btn:active {
  transform: scale(0.98);
}
</style>
