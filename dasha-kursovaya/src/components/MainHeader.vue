<script setup>
import { ref } from 'vue'

const searchQuery = ref('')

// Данные для карточек
const animals = ref([
  {
    id: 1,
    name: 'Пончик',
    avatar:'../image/ponchik.svg',
    description:
      'Очень ласковый, бывшедомашний котик появился в нашем дворе. Он сильно стрессовал, оказавшись на улице, был пуглив, отказывался от еды. Со временем адаптировался, стал подходить к людям, просил еды и ласки. И я приняла решение взять его домой. Обработан от паразитов, требуется вакцинация',
    collected: '32 067',
    goal: '60 000',
  },
  {
    id: 2,
    name: 'Рыжик',
    avatar: '../image/ryzhik.svg',
    description:
      'От котика отказались из-за того, что заболел и попал на операцию и дорогостоящее лечение. Его хотели оставить в клинике с долгами. Мне стало жаль. Забрала на кураторство. Всё пришлось начать сначала. Ещё больше мы ушли в долги. Лечим швы, некроз на ножке. Но мы стараемся изо всех сил. И Рыжик старается.',
    collected: '314 811',
    goal: '340 000',
  },
  {
    id: 3,
    name: 'Буба',
    avatar: '../image/buba.svg',
    description:
      'Большой, добрый алабай Буба оказался заброшен и заточен в вольере на заводе. Как он выживал там все эти годы, мы не можем сказать. 2 мая Буба переехал в зоогостиницу, где долечивается от микоплазмоза, который заработал из-за жизни в антисанитарии. Прошу вашей помощи на спасение прекрасного, доброго и очень умного пса',
    collected: '20 094',
    goal: '40 000',
  },
  {
    id: 4,
    name: 'Чуя',
    avatar: '../image/chuya.svg',
    description:
      'Кот Чуя, был найден на улице среди бездомных кошек. В итоге набрал целый букет заболеваний: конъюнктивит, воспаление десен, блохи, проблемы с ЖКТ. Но к сожалению, расходы мы уже сами не потянем. Любая сумма может помочь спасти его голубые глаза. Активно ищем помощи для этого котика.',
    collected: '96 715',
    goal: '200 000',
  },
  {
    id: 5,
    name: 'Тея и Котята',
    avatar: '../image/teya.svg',
    description:
      'Кошка-мама вместе с малышами была спасена из страшных условий. В грязной переноске, покрытой изнутри чёрной плесенью. Без еды и воды, в подъезде. Всего четыре котёнка, но они разновозрастные! Как-будто двоих просто засунули в переноску к Тее. Сейчас малыши набирают вес и находятся на карантине в ветклинике.',
    collected: '1 292',
    goal: '85 000',
  },
  {
    id: 6,
    name: 'Боцман',
    avatar: '../image/bocman.svg', 
    description:
      'Мы забрали Боцмана с улицы в плачевном состоянии. Из-за инфекций он уже почти не мог дышать и есть. Мы начали лечение и сдали анализы, к сожалению у Боцмана ВЛК, подозрение на лимфому, микоплазмоз и гемобартонеллез. Для нашей небольшой группы это непосильная ноша, у нас ещё много питомцев. Нам очень нужна помощь.',
    collected: '1 005',
    goal: '60 000',
  },
])

// Сдвигаем ровно на 1 страницу (на 3 карточки вперед)
const isMoved = ref(false)

const nextSlide = () => {
  isMoved.value = true
}

const prevSlide = () => {
  isMoved.value = false
}
</script>

<template>
  <div class="page-wrapper">
    <header class="main-header">
      <div class="logo">
        <img src="../../public/image/Group 79.png" alt="Sputnik" height="69" width="250" />
      </div>

      <nav class="navigation">
        <a href="#" class="header-btn">Стать волонтером</a>
        <a href="#" class="header-btn">Животные</a>
        <a href="#" class="header-btn">Волонтеры</a>
        <a href="#" class="header-btn">Приют</a>

        <div class="header-btn search-container">
          <input v-model="searchQuery" type="text" class="search-input" placeholder="Поиск..." />
        </div>
      </nav>
    </header>

    <section class="hero-section">
      <div class="hero-container">
        <div class="hero-content">
          <h1 class="hero-title">Платформа помощи<br />бездомным животным</h1>
          <p class="hero-subtitle">Новые технологии в сфере благотворительности</p>

          <div class="hero-action-block">
            <a href="#" class="hero-btn-action">Присоединиться</a>
            <span class="hero-stats"> Присоединилось<br />6734 пользователей </span>
          </div>
        </div>

        <div class="hero-image-wrapper">
          <img src="../../public/image/dog.png" alt="Собака" class="hero-dog-img" />
        </div>
      </div>
    </section>

    <section class="help-section">
      <h2 class="help-main-title">Как вы можете помочь:</h2>

      <div class="help-cards">
        <div class="help-card">
          <h3>Стать волонтером</h3>
          <p>
            У Вас уже есть животное, которому хотите помочь. Вам<br />
            понадобится финансовая помощь, но основные действия делаете<br />
            Вы сами
          </p>
          <a href="#" class="more-link">Подробнее</a>
        </div>

        <div class="help-card">
          <h3>Оставить пожертвование</h3>
          <p>
            Вы хотите поддержать животных, которые находятся под кураторством<br />
            волонтеров фонда "Sputnik". Вы поможете нам собрать средства на их<br />
            содержание и лечение
          </p>
          <a href="#" class="more-link">Подробнее</a>
        </div>
      </div>

      <div class="stats-container-radial">
        <div class="stat-item">
          <span class="stat-number-large">900</span>
          <span class="stat-label-large">Животных спасено</span>
        </div>
        <div class="stat-item">
          <span class="stat-number-large">50 746 265,53₽</span>
          <span class="stat-label-large">Собрано средств</span>
        </div>
        <div class="stat-item">
          <span class="stat-number-large">3255</span>
          <span class="stat-label-large">Животных нашли дом</span>
        </div>
      </div>
    </section>

    <section class="urgent-section">
      <div class="urgent-header">
        <h2 class="urgent-main-title">Срочная помощь</h2>

        <div class="slider-controls">
          <button @click="prevSlide" class="slider-arrow" :disabled="!isMoved">‹</button>
          <button @click="nextSlide" class="slider-arrow" :disabled="isMoved">›</button>
        </div>
      </div>

      <div class="urgent-carousel-viewport">
        <div class="urgent-carousel-track" :class="{ 'is-swiped': isMoved }">
          <div v-for="animal in animals" :key="animal.id" class="animal-card">
            <div class="card-header-block">
              <div class="animal-avatar">
                <img :src="animal.avatar" :alt="animal.name" />
              </div>
              <h3 class="animal-name">{{ animal.name }}</h3>
            </div>

            <p class="animal-desc">{{ animal.description }}</p>

            <div class="donation-progress-block">
              <div class="progress-labels">
                <div class="label-collected">
                  <span class="price-num num-blue">{{ animal.collected }}</span>
                  <span class="price-text">Собрано на помощь</span>
                </div>
                <div class="label-goal">
                  <span class="price-num num-white">{{ animal.goal }}</span>
                  <span class="price-text text-white">Цель</span>
                </div>
              </div>
            </div>

            <a href="#" class="btn-help-now" @click.prevent>Помочь сейчас</a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Marmelad&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.page-wrapper {
  width: 100%;
  background-color: #ffffff;
  font-family: 'Marmelad', sans-serif;
}

/* 1. ХЕДЕР */
.main-header {
  width: 100%;
  height: 120px;
  background-color: #bde0ff;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 80px;
}

.navigation {
  display: flex;
  align-items: center;
  gap: 30px;
}

.header-btn {
  width: 255px;
  height: 71px;
  border-radius: 50px;
  background: linear-gradient(to top, #bde0ff 0%, #ffffff 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  color: #000000;
  font-size: 18px;
  border: none;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.08);
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.header-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.15);
}

.search-container {
  position: relative;
  cursor: text;
  padding: 0 25px;
}

.search-input {
  width: 100%;
  height: 100%;
  background: transparent;
  border: none;
  outline: none;
  text-align: center;
  color: #000000;
  font-size: 18px;
  font-family: 'Marmelad', sans-serif;
}

.search-input::placeholder {
  color: #000000;
  opacity: 0.6;
}

/* 2. БАННЕР HERO */
.hero-section {
  width: 100%;
  padding: 40px 140px;
}

.hero-container {
  width: 100%;
  min-height: 540px;
  background: linear-gradient(to top, #5678ff 0%, #ffffff 50%);
  border-radius: 80px;
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  padding: 40px 0px 0px 80px;
  box-shadow: 0 10px 30px rgba(86, 120, 255, 0.15);
  overflow: hidden;
}

.hero-content {
  max-width: 60%;
  display: flex;
  flex-direction: column;
  gap: 20px;
  padding-bottom: 100px;
}

.hero-title {
  font-size: 64px;
  line-height: 1.1;
  color: #000000;
  font-weight: normal;
}

.hero-subtitle {
  font-size: 22px;
  color: #333333;
  margin-bottom: 10px;
}

.hero-action-block {
  display: flex;
  align-items: center;
  gap: 25px;
}

.hero-btn-action {
  width: 255px;
  height: 71px;
  border-radius: 50px;
  background: linear-gradient(to top, #bde0ff 0%, #ffffff 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  color: #000000;
  font-size: 18px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.hero-btn-action:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

.hero-stats {
  font-size: 14px;
  color: #5678ff;
  line-height: 1.3;
}

.hero-image-wrapper {
  width: 45%;
  display: flex;
  justify-content: flex-end;
  align-items: flex-end;
}

.hero-dog-img {
  width: 100%;
  max-width: 500px;
  height: auto;
  object-fit: cover;
  display: block;
  border-radius: 50px 0px 80px 0px;
}

/* 3. СЕКЦИЯ С ОВАЛОМ СТАТИСТИКИ */
.help-section {
  width: 100%;
  padding: 80px 140px;
  background-color: #ffffff;
}

.help-main-title {
  font-size: 64px;
  color: #000000;
  font-weight: normal;
  margin-bottom: 60px;
}

.help-cards {
  display: flex;
  justify-content: space-between;
  gap: 100px;
  margin-bottom: 80px;
  padding-right: 40px;
}

.help-card {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.help-card h3 {
  font-size: 32px;
  color: #000000;
  font-weight: normal;
}

.help-card p {
  font-size: 18px;
  line-height: 1.35;
  color: #000000;
}

.more-link {
  font-size: 18px;
  color: #5678ff;
  text-decoration: none;
}

.more-link:hover {
  text-decoration: underline;
}

.stats-container-radial {
  width: 100%;
  height: 280px;
  background: radial-gradient(ellipse at center, #ffffff 0%, #ffffff 30%, #5678ff 100%);
  border-radius: 140px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 100px;
  box-shadow: 0 12px 40px rgba(86, 120, 255, 0.18);
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 15px;
}

.stat-number-large {
  font-size: 110px;
  color: #000000;
  line-height: 0.9;
  font-weight: normal;
  letter-spacing: -2px;
}

.stat-label-large {
  font-size: 20px;
  color: #000000;
}

/* 4. КАРУСЕЛЬ "СРОЧНАЯ ПОМОЩЬ" */
.urgent-section {
  width: 100%;
  padding: 60px 140px 100px 140px;
  background-color: #ffffff;
}

.urgent-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 50px;
}

.urgent-main-title {
  font-size: 64px;
  color: #e64646;
  font-weight: normal;
}

.slider-controls {
  display: flex;
  gap: 15px;
}

.slider-arrow {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  border: 2px solid #5678ff;
  background: #ffffff;
  color: #5678ff;
  font-size: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all 0.2s ease;
}

.slider-arrow:hover:not(:disabled) {
  background: #5678ff;
  color: #ffffff;
}

.slider-arrow:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

/* Окно просмотра */
.urgent-carousel-viewport {
  width: 100%;
  overflow: hidden;
  padding: 10px 0;
}

/* Лента со всеми 6 карточками */
.urgent-carousel-track {
  display: flex;
  gap: 40px;
  width: 100%;
  transform: translateX(0);
  transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);
}

/* Класс сдвига: сдвигает ровно на ширину трех карточек с отступом */
.urgent-carousel-track.is-swiped {
  transform: translateX(calc(-100% - 40px));
}

/* Карточки */
.animal-card {
  flex: 0 0 calc((100% - 80px) / 3);
  background: #d5e1ff;
  border-radius: 60px;
  padding: 40px 30px;
  display: flex;
  flex-direction: column;
  border: 3px solid transparent;
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.animal-card:hover {
  border-color: #5678ff;
  box-shadow: 0 10px 30px rgba(86, 120, 255, 0.2);
}

.card-header-block {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 25px;
}

.animal-avatar {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  overflow: hidden;
}

.animal-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.animal-name {
  font-size: 36px;
  color: #000000;
  font-weight: normal;
}

.animal-desc {
  font-size: 16px;
  line-height: 1.4;
  color: #000000;
  margin-bottom: 30px;
}

.donation-progress-block {
  margin-top: auto;
  margin-bottom: 30px;
}

.progress-labels {
  display: flex;
  width: 100%;
}

.label-collected {
  width: 55%;
  background-color: #89a9ff;
  padding: 12px 15px;
  display: flex;
  flex-direction: column;
  border-radius: 10px 0 0 10px;
}

.label-goal {
  width: 45%;
  background-color: #5678ff;
  padding: 12px 15px;
  display: flex;
  flex-direction: column;
  border-radius: 0 10px 10px 0;
}

.price-num {
  font-size: 22px;
  line-height: 1.1;
}

.num-blue {
  color: #5678ff;
}

.num-white {
  color: #ffffff;
}

.price-text {
  font-size: 14px;
  color: #000000;
  opacity: 0.8;
  margin-top: 4px;
}

.text-white {
  color: #ffffff !important;
  opacity: 1;
}

.btn-help-now {
  width: 100%;
  height: 65px;
  background: linear-gradient(to top, #bde0ff 0%, #ffffff 100%);
  border-radius: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  color: #000000;
  font-size: 20px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.1s ease;
}

.btn-help-now:active {
  transform: scale(0.97);
}
</style>
