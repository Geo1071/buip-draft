# ООО «БУИП» — Корпоративный сайт

Полноценный сайт для ООО «БУИП» (Бюро управления инновационными проектами) — производителя газоанализаторов и оборудования для экологического мониторинга.

## Структура сайта

```
buip-site/
├── index.html              # Главная страница (hero, продукты, преимущества, отрасли, CTA)
├── favicon.svg             # Favicon
├── vercel.json             # Конфиг деплоя Vercel
├── css/
│   └── style.css           # Все стили (адаптивные, mobile-first)
├── js/
│   └── main.js             # Мобильное меню, анимации, фильтры, форма
└── pages/
    ├── catalog.html        # Каталог продукции (10+ карточек с ТТХ)
    ├── about.html          # О компании (история, цифры, сертификаты)
    ├── services.html       # Услуги (монтаж, поверка, техподдержка, интеграция)
    ├── contacts.html       # Контакты (форма, адреса, карта)
    └── blog.html           # Блог (6 статей-заглушек, SEO)
```

## Технологии
- Чистый HTML5 / CSS3 / Vanilla JS (без фреймворков)
- Mobile-first, адаптивный дизайн
- SEO: мета-теги, Open Graph, Schema.org
- Цвета: синий (#1a5f9e) + зелёный (#2ca05a) + белый — экологическая тема
- Telegram-кнопка (floating button + CTA)

## Деплой на Vercel

### Способ 1: Vercel CLI
```bash
npm i -g vercel
vercel login
cd buip-site
vercel --yes --prod
```

### Способ 2: GitHub + Vercel
1. Запушить в репозиторий: `git push origin main`
2. Зайти на [vercel.com](https://vercel.com) → New Project → Import от GitHub
3. Выбрать репозиторий `Geo1071/buip-draft` → Deploy

### Способ 3: Drag & Drop
Зайти на [vercel.com/new](https://vercel.com/new) и перетащить папку `buip-site`

## GitHub Push (инструкция)

Токен в задании имеет ограниченные права (`Contents: Read and Write` не задан в fine-grained PAT).
Нужно:
1. Перейти на [github.com/settings/tokens](https://github.com/settings/tokens)
2. Найти токен → Edit → Resource owner → Repository permissions → Contents: **Read and write**
3. Сохранить и повторить пуш:
```bash
git remote set-url origin https://Geo1071:TOKEN@github.com/Geo1071/buip-draft.git
git push origin main
```

## Контакты в сайте
- Телефон РФ: +7(495)103-47-17
- Телефон КЗ: +7(705)812-34-94
- Email: ecoplan71@gmail.com
- Telegram: https://t.me/+77058123494
- Адрес: Москва, Научный парк МГУ | Астана, Казахстан
