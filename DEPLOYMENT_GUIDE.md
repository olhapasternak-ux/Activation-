# 📦 XILO Activation - Deployment Guide (Cloudflare Pages)

## 🎯 Покрокова інструкція: GitHub → Cloudflare Pages

### Крок 1️⃣: Завантажити проєкт на GitHub

1. **Створи новий репозиторій на GitHub:**
   - Йди на https://github.com/new
   - Repository name: `xilo-activation` (або будь-яка назва)
   - Обери: **Public** або **Private**
   - **НЕ** додавай README, .gitignore (вони вже є в проєкті)
   - Натисни "Create repository"

2. **Завантаж файли проєкту:**
   
   **Варіант A: Через GitHub Desktop (найпростіше):**
   - Відкрий GitHub Desktop
   - File → Add Local Repository
   - Обери папку `xilo-deploy`
   - Publish repository

   **Варіант B: Через командний рядок:**
   ```bash
   cd xilo-deploy
   git init
   git add .
   git commit -m "Initial commit: XILO activation prototype"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/xilo-activation.git
   git push -u origin main
   ```
   ⚠️ Заміни `YOUR_USERNAME` на своє ім'я користувача GitHub!

### Крок 2️⃣: Задеплоїти на Cloudflare Pages

1. **Йди на Cloudflare Dashboard:**
   - Відкрий https://dash.cloudflare.com
   - Натисни "Workers & Pages" в лівому меню
   - Натисни "Create application"
   - Обери "Pages" → "Connect to Git"

2. **Підключи GitHub:**
   - Натисни "Connect GitHub"
   - Авторизуй Cloudflare
   - Обери свій репозиторій `xilo-activation`
   - Натисни "Begin setup"

3. **⚠️ ВАЖЛИВІ НАЛАШТУВАННЯ (Build settings):**
   ```
   Framework preset:     Next.js
   Build command:        npm run build
   Build output directory: out
   ```
   
   **Або вручну:**
   ```
   Production branch:    main
   Build command:        npm run build
   Build output directory: out
   Root directory:       /
   ```

4. **Environment Variables (опціонально):**
   - Можна залишити порожнім

5. **Натисни "Save and Deploy"** 🚀

6. **Готово!** 🎉
   - Через 2-3 хвилини Cloudflare покаже посилання
   - Наприклад: `https://xilo-activation.pages.dev`
   - Тепер можеш поділитися цим посиланням!

---

## 🔧 Якщо виникла помилка "Could not detect static files"

**Це означає, що Build Settings налаштовані неправильно!**

Виправлення:
1. Йди в свій проєкт на Cloudflare
2. Settings → Builds & deployments
3. Перевір:
   - Build command: `npm run build`
   - Build output directory: `out`
4. Retry deployment

---

## 🔄 Як оновити проєкт після змін

1. **Внеси зміни** в файл `app/page.jsx`
2. **Закомміть і запуш:**
   ```bash
   git add .
   git commit -m "Update design"
   git push
   ```
3. **Cloudflare автоматично задеплоїть нову версію!** ✨

---

## 🆘 Troubleshooting

### Проблема: "Could not detect static files"
**Рішення:**
- Переконайся, що Build output directory: `out` (не `dist` і не `.next`)
- Build command має бути: `npm run build`

### Проблема: "Build failed" - Module not found
**Рішення:**
- Cloudflare іноді кешує залежності
- Йди в Settings → Clear build cache
- Retry deployment

### Проблема: Білий екран після deploy
**Рішення:**
- Перевір browser console (F12)
- Можливо треба додати `trailingSlash: true` в next.config.js (вже додано!)

### Проблема: Git push не працює
- Переконайся, що ти в правильній папці: `cd xilo-deploy`
- Перевір remote: `git remote -v`
- Якщо remote неправильний: `git remote set-url origin ТВОЄ_ПОСИЛАННЯ`

---

## 📱 Локальний запуск (опціонально)

Якщо хочеш перевірити перед deploy:

```bash
cd xilo-deploy
npm install
npm run build    # Створює папку /out
npm run dev      # Або для розробки
```

Відкрий http://localhost:3000

---

## ✅ Що входить в проєкт

```
xilo-deploy/
├── app/
│   ├── page.jsx       # Головний компонент
│   └── layout.jsx     # Next.js layout
├── package.json       # Залежності
├── next.config.js     # Конфігурація (output: 'export')
├── wrangler.toml      # Cloudflare конфіг
├── .gitignore         # Ігноровані файли
└── README.md          # Документація
```

---

## 🎨 Що можна змінювати

- **Кольори:** В `app/page.jsx` → константа `C`
- **Тексти:** Прямо в JSX коді
- **Логіка:** В функціях компонента

Після змін — просто git push, і Cloudflare оновить автоматично!

---

## 🔗 Корисні посилання

- Cloudflare Pages Docs: https://developers.cloudflare.com/pages
- Next.js Static Export: https://nextjs.org/docs/app/building-your-application/deploying/static-exports

---

**Потрібна допомога?** Запитуй! 💬

