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

Сайт розміщено на GitHub Pages: https://victorklioba.github.io/. Кожна зміна в гілці `main` публікується автоматично (Settings, Pages: гілка `main`, папка `/ (root)`). Адреса залежить від назви репозиторію, тому не перейменовуй його.

Перехід на viktor.klioba.com:

1. У Settings, Pages впиши Custom domain `viktor.klioba.com`. GitHub сам додасть файл `CNAME` у гілку `main`.
2. Одразу після цього додай у DNS домену klioba.com CNAME-запис `viktor` зі значенням `victorklioba.github.io`.
3. Коли домен відкриється, увімкни Enforce HTTPS і заміни `https://victorklioba.github.io/` на `https://viktor.klioba.com/` у метатегах `index.html` і `en/index.html`.

Шрифти Sofia Sans і Sofia Sans Extra Condensed: ліцензія SIL OFL, `assets/fonts/LICENSE.txt`.
