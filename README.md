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

## Публікація

Зараз сайт розміщено на GitHub Pages: https://victorklioba.github.io/MyPersonalWebsite/. Кожна зміна в гілці `main` публікується автоматично (Settings, Pages: гілка `main`, папка `/ (root)`).

Перехід на viktor.klioba.com:

1. Додай у DNS домену CNAME-запис `viktor` зі значенням `victorklioba.github.io`.
2. У Settings, Pages впиши Custom domain `viktor.klioba.com` і увімкни Enforce HTTPS.
3. Заміни `https://victorklioba.github.io/MyPersonalWebsite/` на `https://viktor.klioba.com/` у метатегах `index.html` і `en/index.html`.

Шрифти Sofia Sans і Sofia Sans Extra Condensed: ліцензія SIL OFL, `assets/fonts/LICENSE.txt`.
