<template>
  <div id="app">
    <!-- Навигационное меню -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
      <div class="container">
        <router-link class="navbar-brand" to="/">
           VueRouter Space Explorer
        </router-link>
        
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
          <span class="navbar-toggler-icon"></span>
        </button>
        
        <div class="collapse navbar-collapse" id="navbarNav">
          <ul class="navbar-nav ms-auto">
            <li class="nav-item">
              <router-link class="nav-link" to="/">Главная</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/planets">Планеты</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/about">О проекте</router-link>
            </li>
            <li class="nav-item">
              <router-link class="nav-link" to="/dashboard">Панель управления</router-link>
            </li>
          </ul>
          
          <!-- Кнопка авторизации -->
          <button 
            class="btn btn-outline-light ms-3" 
            @click="toggleAuth"
          >
            {{ isAuthenticated ? 'Выйти' : 'Войти' }}
          </button>
        </div>
      </div>
    </nav>

    <!-- Основной контент с анимацией переходов -->
    <main class="container mt-5 pt-5">
      <transition name="fade" mode="out-in">
        <router-view v-slot="{ Component }">
          <component :is="Component" />
        </router-view>
      </transition>
    </main>

    <!-- Футер -->
    <footer class="bg-dark text-white mt-5 py-4">
      <div class="container text-center">
        <p>Vue Router 4 Demo Project &copy; 2023</p>
        <p>
          <router-link to="/" class="text-white me-3">Главная</router-link>
          <router-link to="/planets" class="text-white me-3">Планеты</router-link>
          <router-link to="/about" class="text-white">О проекте</router-link>
        </p>
      </div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isAuthenticated: localStorage.getItem('isAuthenticated') === 'true'
    }
  },
  methods: {
    toggleAuth() {
      this.isAuthenticated = !this.isAuthenticated
      localStorage.setItem('isAuthenticated', this.isAuthenticated)
      
      if (this.isAuthenticated) {
        alert('Вы успешно авторизованы! Теперь доступны защищенные маршруты.')
      } else {
        // Если выходим, перенаправляем на главную
        if (this.$route.meta.requiresAuth) {
          this.$router.push('/')
        }
      }
    }
  },
  watch: {
    '$route'(to) {
      // Проверяем доступ при смене маршрута
      if (to.meta.requiresAuth && !this.isAuthenticated) {
        alert('Этот маршрут требует авторизации!')
      }
    }
  }
}
</script>

<style>
#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
}

/* Анимации переходов */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Стили для активных ссылок */
.router-link-exact-active {
  font-weight: bold;
  color: #42b983 !important;
}

.nav-link.router-link-exact-active {
  color: #42b983 !important;
}
</style>