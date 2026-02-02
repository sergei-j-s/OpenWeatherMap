# Weather App (Vue 3 + TypeScript + Webpack)

Приложение для отображения текущей погоды, использующее API OpenWeatherMap.

## Особенности
- Автоматическое определение местоположения.
- Поиск погоды по названию города.
- Отображение температуры, влажности, скорости ветра и описания погоды.
- Адаптивный дизайн (десктоп и мобильные устройства).
- Тёмная и светлая темы (через Naive UI).

![Пример работы](./example.jpg)

## Технологический стек
- **Vue 3** (Composition API)
- **TypeScript**
- **Webpack 5**
- **Axios** (для API запросов)
- **Naive UI** (UI компоненты)
- **Dotenv** (для управления секретами)

## Требования
- **Node.js**: v16.x или выше
- **npm**: v7.x или выше

## Установка и запуск

### 1. Клонирование репозитория
```bash
git clone https://github.com/sergei-j-s/OpenWeatherMap.git
cd OpenWeatherMap
```

### 2. Установка зависимостей
npm install
```

### 3. Настройка окружения
Создайте файл `.env` в корневом каталоге на основе `.env.local`:
```bash
cp .env.local .env
```
Откройте файл `.env` и добавьте ваш API ключ от OpenWeatherMap:
OPENWEATHERMAP_API_KEY=ВАШ_API_КЛЮЧ
OPENWEATHERMAP_API_BASE_URL='https://api.openweathermap.org/data/2.5/weather'
```

### 4. Запуск в режиме разработки
Для запуска сервера разработки с горячей перезагрузкой (HMR):
```bash
npm run dev
```
После запуска приложение будет доступно по адресу [http://localhost:9000](http://localhost:9000).

### 5. Сборка для продакшн
Для создания оптимизированной сборки выполните:
```bash
npm run build
```
Готовые файлы будут находиться в папке `dist/`.

## Сборка и Favicon
В проекте настроено копирование `favicon.ico` в итоговую сборку через `HtmlWebpackPlugin`. Это гарантирует наличие иконки сайта после деплоя в папке `dist`.

## API
Для работы используется [OpenWeatherMap API](https://openweathermap.org/api). Вам необходимо зарегистрироваться и получить бесплатный API ключ.
