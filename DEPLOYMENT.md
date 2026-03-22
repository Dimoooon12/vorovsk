# 🔒 Республика Воровск — Инструкция по развёртыванию

Этот пакет содержит полностью готовый сайт Воровска для развёртывания на любом хостинге.

## 📋 Содержимое пакета

```
deployment/
├── public/                    # Статические файлы (HTML, CSS, JS)
│   ├── index.html            # Главная страница
│   └── assets/               # Оптимизированные CSS и JS
├── index.js                  # Node.js сервер (опционально)
├── package.json              # Зависимости проекта
├── pnpm-lock.yaml           # Точные версии зависимостей
└── DEPLOYMENT.md            # Этот файл
```

## 🚀 Способы развёртывания

### 1️⃣ **Статический хостинг (Netlify, Vercel, GitHub Pages)**

Это самый простой способ. Сайт полностью статический.

**Шаги:**
1. Загрузите папку `public/` на хостинг
2. Установите корневую папку как `public/`
3. Готово! Сайт будет работать

**Примеры:**
- **Netlify:** Перетащите папку `public/` в интерфейс
- **Vercel:** Подключите репозиторий, установите `public` как корень
- **GitHub Pages:** Загрузите `public/` в ветку `gh-pages`

---

### 2️⃣ **Node.js хостинг (Railway, Render, Heroku)**

Если вы хотите использовать встроенный Node.js сервер.

**Шаги:**
1. Загрузите все файлы на хостинг
2. Установите переменные окружения (если нужны)
3. Запустите команду:
   ```bash
   npm install
   node dist/index.js
   ```
4. Сервер запустится на порту 3000

**Пример для Railway:**
```bash
# В корне проекта
npm install
npm start
```

---

### 3️⃣ **Традиционный хостинг (Beget, Timeweb, Hostinger)**

Для хостингов с поддержкой только статических файлов.

**Шаги:**
1. Подключитесь по FTP/SFTP
2. Загрузите содержимое папки `public/` в корневую папку сайта (обычно `public_html/`)
3. Готово!

**Структура на хостинге:**
```
public_html/
├── index.html
├── assets/
│   ├── index-*.css
│   └── index-*.js
└── [другие файлы]
```

---

### 4️⃣ **Docker (для продвинутых)**

Создайте файл `Dockerfile`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile
COPY . .
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Запуск:
```bash
docker build -t vorovsk .
docker run -p 3000:3000 vorovsk
```

---

## ⚙️ Конфигурация

### Переменные окружения

Если вам нужны дополнительные переменные, создайте `.env` файл:

```env
PORT=3000
NODE_ENV=production
```

### Изменение портов

Отредактируйте `index.js`:

```javascript
const port = process.env.PORT || 3000;
```

---

## 🔧 Установка зависимостей

### Вариант 1: npm (стандартный)
```bash
npm install
```

### Вариант 2: pnpm (быстрее)
```bash
npm install -g pnpm
pnpm install
```

### Вариант 3: yarn
```bash
yarn install
```

---

## 📦 Оптимизация для хостинга

### Размер файлов
- **index.html**: ~368 KB (gzip: 106 KB)
- **CSS**: ~122 KB (gzip: 19 KB)
- **JavaScript**: ~754 KB (gzip: 216 KB)

Все файлы уже оптимизированы и минифицированы.

### Кэширование
Все файлы в папке `assets/` имеют хеши в названиях и могут кэшироваться на 1 год.

### Рекомендации для хостинга
- Включите gzip сжатие
- Установите кэширование на 1 год для файлов в `assets/`
- Установите кэширование на 0 для `index.html`

---

## 🌐 Примеры для популярных хостингов

### Netlify
```bash
# netlify.toml
[build]
  command = "npm run build"
  publish = "dist/public"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Vercel
```bash
# vercel.json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist/public",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### GitHub Pages
```bash
# .github/workflows/deploy.yml
name: Deploy
on: [push]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - run: npm install && npm run build
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist/public
```

---

## 🐛 Решение проблем

### Сайт не загружается
- Проверьте, что все файлы загружены
- Убедитесь, что `index.html` находится в корне

### Стили не применяются
- Проверьте путь к файлам CSS в `index.html`
- Убедитесь, что папка `assets/` загружена

### JavaScript не работает
- Проверьте консоль браузера (F12)
- Убедитесь, что все JS файлы загружены

### Счётчик не работает
- Это нормально, если JavaScript отключен
- Проверьте консоль браузера на ошибки

---

## 📞 Поддержка

Если возникли проблемы:
1. Проверьте, что все файлы загружены
2. Очистите кэш браузера (Ctrl+Shift+Del)
3. Проверьте консоль браузера (F12 → Console)

---

## 📝 Лицензия

Этот проект создан как сатирический портал о вымышленной Республике Воровск.

**Приятного развёртывания! 🔒**
