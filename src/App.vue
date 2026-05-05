<script setup>
import { ref, onMounted } from 'vue'

const forecasts = ref([])
const loading = ref(true)
const error = ref(null)

const fetchWeather = async () => {
  try {
    const response = await fetch('/api/weatherforecast')
    if (!response.ok) {
      throw new Error('Failed to fetch weather data')
    }
    forecasts.value = await response.json()
  } catch (err) {
    error.value = err.message
  } finally {
    loading.value = false
  }
}

onMounted(fetchWeather)
</script>

<template>
  <div id="app">
    <h1>Weather Forecast</h1>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">Error: {{ error }}</div>
    <div v-else>
      <div v-for="forecast in forecasts" :key="forecast.date" class="forecast-item">
        <h3>{{ new Date(forecast.date).toLocaleDateString() }}</h3>
        <p>Temperature: {{ forecast.temperatureC }}°C / {{ forecast.temperatureF }}°F</p>
        <p>Summary: {{ forecast.summary }}</p>
      </div>
    </div>
  </div>
</template>

<style scoped>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.forecast-item {
  margin: 20px auto;
  max-width: 600px;
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 8px;
}
</style>
