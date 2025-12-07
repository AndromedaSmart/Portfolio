# Портфолио - Андрей Сорокин

Современный портфолио-сайт с информацией о проектах, включая MySportStudy.

## 🚀 Быстрый старт

Просто откройте `index.html` в браузере для локального просмотра.

## 📦 Структура проекта

```
Portfolio/
├── index.html      # Главная страница
├── styles.css      # Стили
├── script.js        # JavaScript функциональность
└── README.md       # Документация
```

## 🌐 Бесплатный хостинг

Этот сайт готов к размещению на любом бесплатном хостинге. Ниже представлены лучшие варианты:

### 1. GitHub Pages (Рекомендуется)

**Преимущества:**
- Полностью бесплатно
- Автоматическое обновление при push
- HTTPS по умолчанию
- Простая настройка

**Инструкция:**

1. Создайте аккаунт на [GitHub](https://github.com) (если еще нет)
2. Создайте новый репозиторий (например, `portfolio`)
3. Загрузите файлы проекта:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/ВАШ_USERNAME/portfolio.git
   git push -u origin main
   ```
4. Перейдите в Settings → Pages
5. Выберите branch `main` и папку `/ (root)`
6. Сохраните изменения
7. Ваш сайт будет доступен по адресу: `https://ВАШ_USERNAME.github.io/portfolio`

### 2. Netlify

**Преимущества:**
- Автоматический деплой из Git
- Бесплатный SSL
- CDN по всему миру
- Простой drag-and-drop деплой

**Инструкция:**

**Вариант A: Drag & Drop**
1. Зайдите на [Netlify](https://www.netlify.com)
2. Зарегистрируйтесь (можно через GitHub)
3. Перетащите папку проекта в область "Deploy"
4. Сайт будет автоматически задеплоен

**Вариант B: Через Git**
1. Подключите репозиторий GitHub
2. Настройки деплоя:
   - Build command: (оставьте пустым)
   - Publish directory: `/` (или оставьте пустым)
3. Нажмите "Deploy site"

### 3. Vercel

**Преимущества:**
- Быстрый деплой
- Автоматический HTTPS
- Интеграция с GitHub

**Инструкция:**

1. Зайдите на [Vercel](https://vercel.com)
2. Зарегистрируйтесь через GitHub
3. Импортируйте репозиторий
4. Настройки:
   - Framework Preset: Other
   - Build Command: (оставьте пустым)
   - Output Directory: `.`
5. Нажмите "Deploy"

### 4. Cloudflare Pages

**Преимущества:**
- Бесплатный CDN
- Быстрая загрузка
- Интеграция с Git

**Инструкция:**

1. Зайдите на [Cloudflare Pages](https://pages.cloudflare.com)
2. Подключите GitHub аккаунт
3. Выберите репозиторий
4. Настройки:
   - Framework preset: None
   - Build command: (оставьте пустым)
   - Build output directory: `.`
5. Нажмите "Save and Deploy"

### 5. Surge.sh

**Преимущества:**
- Простая командная строка
- Мгновенный деплой

**Инструкция:**

```bash
# Установите surge (требуется Node.js)
npm install -g surge

# В папке проекта выполните:
surge

# Следуйте инструкциям:
# - Укажите email
# - Придумайте домен (например: yourname.surge.sh)
```

### 6. Firebase Hosting

**Преимущества:**
- Бесплатный хостинг от Google
- Быстрая загрузка
- Простая настройка

**Инструкция:**

1. Установите Firebase CLI:
   ```bash
   npm install -g firebase-tools
   ```

2. Войдите в Firebase:
   ```bash
   firebase login
   ```

3. Инициализируйте проект:
   ```bash
   firebase init hosting
   ```
   - Выберите существующий проект или создайте новый
   - Public directory: `.`
   - Single-page app: No
   - GitHub Actions: No

4. Деплой:
   ```bash
   firebase deploy
   ```

## 🎨 Кастомизация

### Изменение цветов

Откройте `styles.css` и измените переменные в секции `:root`:

```css
:root {
    --primary-color: #6366f1;    /* Основной цвет */
    --secondary-color: #8b5cf6;  /* Вторичный цвет */
    /* ... другие цвета */
}
```

### Добавление новых проектов

Скопируйте структуру `.project-card` в `index.html` и заполните своими данными.

### Изменение контактной информации

Найдите секцию `#contact` в `index.html` и обновите информацию.

## 📱 Адаптивность

Сайт полностью адаптивен и корректно отображается на:
- Десктопах (1920px+)
- Планшетах (768px - 1024px)
- Мобильных устройствах (320px - 767px)

## 🔧 Технологии

- HTML5
- CSS3 (с CSS переменными)
- Vanilla JavaScript (без зависимостей)
- Google Fonts (Inter)

## 📄 Лицензия

Этот проект создан для личного портфолио.

## 📧 Контакты

- Email: asorokin2002@gmail.com
- Telegram: [@AndromedaSmart](https://t.me/AndromedaSmart)

---

**Рекомендация:** Для начала используйте GitHub Pages - это самый простой и надежный вариант для статических сайтов.
