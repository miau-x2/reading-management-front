<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import DashboardPage from './pages/DashboardPage.vue'
import SignUpPage from './pages/SignUpPage.vue'
import LoginPage from './pages/LoginPage.vue'
import DiscoverPage from './pages/DiscoverPage.vue'
import LandingPage from './pages/LandingPage.vue'
import MyLibraryPage from './pages/MyLibraryPage.vue'
import BookDetailPage from './pages/BookDetailPage.vue'
import HomeLoggedInPage from './pages/HomeLoggedInPage.vue'

const routes = {
  landing: LandingPage,
  dashboard: DashboardPage,
  signup: SignUpPage,
  login: LoginPage,
  discover: DiscoverPage,
  library: MyLibraryPage,
  book: BookDetailPage,
  home: HomeLoggedInPage,
}

const getRoute = () => {
  const hash = window.location.hash.replace(/^#\/?/, '')
  return routes[hash] ? hash : 'landing'
}

const currentRoute = ref('landing')

const onHashChange = () => {
  currentRoute.value = getRoute()
}

onMounted(() => {
  if (!window.location.hash) {
    window.location.hash = '#/landing'
  }
  currentRoute.value = getRoute()
  window.addEventListener('hashchange', onHashChange)
})

onBeforeUnmount(() => {
  window.removeEventListener('hashchange', onHashChange)
})

const currentView = computed(() => routes[currentRoute.value] || LandingPage)
</script>

<template>
  <component :is="currentView" />
</template>
