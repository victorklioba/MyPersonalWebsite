# Персональний сайт Віктора Кльоби

Статичний сайт без збірки і залежностей: українська версія в `index.html`, англійська в `en/index.html`.

- `style.css`: стилі обох версій
- `assets/`: фото, фонові візерунки, шрифти, картинка для соцмереж (`og.jpg`)

Тексти двох мов редагуються окремо: змінюючи одну версію, онови й другу.

## Перегляд локально

```
python3 -m http.server 8000
```

Відкрий http://localhost:8000.

## Публікація на viktor.klioba.com

Підійде будь-який хостинг статичних файлів: завантаж вміст репозиторію в корінь сайту. Адреса `https://viktor.klioba.com/` вже вказана в метатегах обох сторінок; якщо домен зміниться, заміни її там.

Для GitHub Pages: Settings, Pages, гілка `main`, папка `/ (root)`, потім Custom domain `viktor.klioba.com` і CNAME-запис `viktor` на `victorklioba.github.io` у DNS домену. На безкоштовному плані GitHub Pages працює лише з публічним репозиторієм.

Шрифти Sofia Sans і Sofia Sans Extra Condensed: ліцензія SIL OFL, `assets/fonts/LICENSE.txt`.
