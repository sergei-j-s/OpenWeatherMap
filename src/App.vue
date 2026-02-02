<template>
  <n-config-provider :theme="theme">
    <n-global-style />
    <div class="weather-app">
      <n-layout>
        <n-layout-header bordered class="header"
          style="display: flex; align-items: center; justify-content: space-between; line-height: 30px;">
          <div style="width: 40px"></div>
          <n-h1 style="margin: 0; text-align: center;">Прогноз погоды</n-h1>
          <n-switch :value="theme !== null" @update:value="toggleTheme">
            <template #checked-icon>
              <n-icon :component="MoonOutline" />
            </template>
            <template #unchecked-icon>
              <n-icon :component="SunnyOutline" />
            </template>
          </n-switch>
        </n-layout-header>
        <n-layout-content content-style="padding: 24px;">
          <div class="search-bar">
            <n-input-group>
              <n-input v-model:value="searchQuery" placeholder="Поиск по городу..." @keyup.enter="handleSearch"
                clearable />
              <n-button type="primary" @click="handleSearch">
                Найти
              </n-button>
              <!-- <n-button type="info" ghost @click="getLocation" title="Определить местоположение">
                <template #icon>
                  <n-icon><location-icon /></n-icon>
                </template>
              </n-button> -->
            </n-input-group>
          </div>

          <n-alert v-if="error" title="Ошибка" type="error" closable class="error-alert" :on-close="() => error = ''">
            {{ error }}
          </n-alert>

          <div class="weather-card-container">
            <n-spin :show="loading">
              <n-card v-if="weather" class="weather-card">
                <template #header>
                  <div class="card-header">
                    <n-icon size="20" style="margin-right: 8px; vertical-align: middle;">
                      <location-icon />
                    </n-icon>
                    <span>{{ weather?.name }}, {{ weather?.sys?.country }}</span>
                  </div>
                </template>
                <div class="weather-info">
                  <div class="main-info">
                    <img :src="`https://openweathermap.org/img/wn/${weather?.weather[0]?.icon}@2x.png`"
                      :alt="weather?.weather[0]?.description" />
                    <span class="temperature">{{ Math.round(weather?.main?.temp || 0) }}°C</span>
                  </div>
                  <div class="description">
                    {{ weather?.weather[0]?.description }}
                  </div>
                  <div class="details">
                    <n-grid x-gap="12" :cols="2">
                      <n-gi>
                        <div class="detail-item">
                          <n-icon size="16"><water-icon /></n-icon>
                          <span>Влажность: {{ weather?.main?.humidity }}%</span>
                        </div>
                      </n-gi>
                      <n-gi>
                        <div class="detail-item">
                          <n-icon size="16"><speedometer-icon /></n-icon>
                          <span>Ветер: {{ weather?.wind?.speed }} м/с</span>
                        </div>
                      </n-gi>
                    </n-grid>
                  </div>
                </div>
              </n-card>
              <n-empty v-else-if="!loading && !error" description="Нет данных о погоде" />
            </n-spin>
          </div>
        </n-layout-content>
      </n-layout>
    </div>
  </n-config-provider>
</template>

<script lang="ts" setup>
import { ref, onMounted } from 'vue';
import axios from 'axios';
import {
  NConfigProvider,
  NGlobalStyle,
  NLayout,
  NLayoutHeader,
  NLayoutContent,
  NH1,
  NInput,
  NInputGroup,
  NButton,
  NAlert,
  NCard,
  NSpin,
  NEmpty,
  NIcon,
  NGrid,
  NGi,
  NSwitch,
  darkTheme,
  type GlobalTheme
} from 'naive-ui';
import {
  LocationOutline as LocationIcon,
  WaterOutline as WaterIcon,
  SpeedometerOutline as SpeedometerIcon,
  MoonOutline,
  SunnyOutline
} from '@vicons/ionicons5';

interface WeatherData {
  name: string;
  sys: { country: string };
  main: { temp: number; humidity: number };
  weather: { icon: string; description: string }[];
  wind: { speed: number };
}

const searchQuery = ref('');
const theme = ref<GlobalTheme | null>(null);
const weather = ref<WeatherData | null>(null);
const loading = ref(false);
const error = ref('');

const toggleTheme = (value: boolean) => {
  theme.value = value ? darkTheme : null;
};

const API_KEY = process.env.OPENWEATHERMAP_API_KEY || '';
const API_BASE_URL = process.env.OPENWEATHERMAP_API_BASE_URL || 'https://api.openweathermap.org/data/2.5/weather';

const fetchWeatherByCoords = async (lat: number, lon: number) => {
  if (!API_KEY) {
    error.value = 'API ключ отсутствует. Пожалуйста, проверьте файл .env.';
    return;
  }
  loading.value = true;
  error.value = '';
  try {
    const response = await axios.get<WeatherData>(API_BASE_URL, {
      params: {
        lat,
        lon,
        appid: API_KEY,
        units: 'metric',
        lang: 'ru'
      }
    });
    weather.value = response.data;
  } catch (err: any) {
    error.value = 'Не удалось получить данные о погоде: ' + (err.response?.data?.message || err.message);
  } finally {
    loading.value = false;
  }
};

const fetchWeatherByCity = async (city: string) => {
  if (!API_KEY) {
    error.value = 'API ключ отсутствует. Пожалуйста, проверьте файл .env.';
    return;
  }
  loading.value = true;
  error.value = '';
  weather.value = null;
  try {
    const response = await axios.get<WeatherData>(API_BASE_URL, {
      params: {
        q: city,
        appid: API_KEY,
        units: 'metric',
        lang: 'ru'
      }
    });
    weather.value = response.data;
  } catch (err: any) {
    error.value = 'Город не найден или ошибка API: ' + (err.response?.data?.message || err.message);
  } finally {
    loading.value = false;
  }
};

const handleSearch = () => {
  if (searchQuery.value.trim()) {
    fetchWeatherByCity(searchQuery.value);
  }
};

const getLocation = () => {
  if (navigator.geolocation) {
    loading.value = true;
    error.value = '';

    const options = {
      enableHighAccuracy: true,
      timeout: 10000,
      maximumAge: 60000
    };

    const success = (position: GeolocationPosition) => {
      const { latitude, longitude } = position.coords;
      fetchWeatherByCoords(latitude, longitude);
    };

    const handleError = (err: GeolocationPositionError) => {
      if (err.code === err.TIMEOUT && options.enableHighAccuracy) {
        console.warn('High accuracy timeout, trying low accuracy...');
        navigator.geolocation.getCurrentPosition(success, finalError, {
          ...options,
          enableHighAccuracy: false,
          timeout: 10000
        });
        return;
      }
      finalError(err);
    };

    const finalError = (err: GeolocationPositionError) => {
      loading.value = false;
      let errorMessage = 'Ошибка геолокации: ';
      switch (err.code) {
        case err.PERMISSION_DENIED:
          errorMessage += 'Доступ запрещен. Пожалуйста, разрешите доступ к местоположению в настройках браузера.';
          break;
        case err.POSITION_UNAVAILABLE:
          errorMessage += 'Местоположение недоступно.';
          break;
        case err.TIMEOUT:
          errorMessage += 'Время ожидания истекло.';
          break;
        default:
          errorMessage += err.message;
      }
      error.value = errorMessage + ' Пожалуйста, воспользуйтесь поиском вручную.';
      console.error('Geolocation error:', err);
    };

    navigator.geolocation.getCurrentPosition(success, handleError, options);
  } else {
    error.value = 'Геолокация не поддерживается вашим браузером.';
  }
};

onMounted(() => {
  getLocation();
});
</script>
