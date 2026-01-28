<template>
  <div class="home">
    <div class="hero-section text-center py-5 mb-5">
      <h1 class="display-4">🚀 Исследователь планет</h1>
      <p class="lead">Добро пожаловать в демонстрацию Vue Router 4!</p>
      <div class="mt-4">
        <router-link to="/planets" class="btn btn-primary btn-lg me-2">
          Исследовать планеты
        </router-link>
        <button @click="goToRandomPlanet" class="btn btn-outline-primary btn-lg">
          Случайная планета
        </button>
      </div>
    </div>

    <div class="row">
      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <div class="card-body text-center">
            <h5 class="card-title">🌍 Динамические маршруты</h5>
            <p class="card-text">Каждая планета имеет свою уникальную страницу с параметрами URL.</p>
            <router-link to="/planets/earth" class="btn btn-outline-success">
              Пример: Планета Земля
            </router-link>
          </div>
        </div>
      </div>
      
      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <div class="card-body text-center">
            <h5 class="card-title">🛡 Навигационные гарды</h5>
            <p class="card-text">Некоторые маршруты защищены и требуют авторизации.</p>
            <router-link to="/dashboard" class="btn btn-outline-warning">
              Панель управления
            </router-link>
          </div>
        </div>
      </div>
      
      <div class="col-md-4 mb-4">
        <div class="card h-100">
          <div class="card-body text-center">
            <h5 class="card-title">🌀 Вложенные маршруты</h5>
            <p class="card-text">Панель управления содержит вложенные представления для навигации.</p>
            <router-link to="/dashboard/stats" class="btn btn-outline-info">
              Статистика
            </router-link>
          </div>
        </div>
      </div>
    </div>

    <div class="mt-5">
      <h3>📚 Что реализовано в этом проекте:</h3>
      <ul class="list-group">
        <li class="list-group-item">✅ Базовая настройка Vue Router 4 с Vue 3</li>
        <li class="list-group-item">✅ Динамические маршруты с параметрами</li>
        <li class="list-group-item">✅ Вложенные маршруты (Nested Routes)</li>
        <li class="list-group-item">✅ Навигационные гарды (авторизация)</li>
        <li class="list-group-item">✅ Отложенная загрузка (Lazy Loading)</li>
        <li class="list-group-item">✅ Плавные переходы между страницами</li>
        <li class="list-group-item">✅ Обработка 404 ошибок</li>
        <li class="list-group-item">✅ Программная навигация</li>
        <li class="list-group-item">✅ Управление поведением прокрутки</li>
      </ul>
    </div>
  </div>
</template>

<script>
export default {
  name: 'HomeView',
  methods: {
    goToRandomPlanet() {
      const planets = ['mercury', 'venus', 'earth', 'mars', 'jupiter', 'saturn', 'uranus', 'neptune']
      const randomPlanet = planets[Math.floor(Math.random() * planets.length)]
      this.$router.push(`/planets/${randomPlanet}`)
    }
  }
}
</script>

<style scoped>
.hero-section {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 15px;
  color: white;
}

.card {
  transition: transform 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
}
</style>