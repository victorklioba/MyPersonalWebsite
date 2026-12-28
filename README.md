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

Сайт розміщено на GitHub Pages за адресою https://viktor.klioba.com/. Кожна зміна в гілці `main` публікується автоматично (Settings, Pages: гілка `main`, папка `/ (root)`).

Домен тримається на двох речах:

- CNAME-запис `viktor` зі значенням `victorklioba.github.io` у DNS домену klioba.com
- файл `CNAME` у корені гілки `main`: його створює GitHub, коли домен вписано в Settings, Pages. Не видаляй його.

Шрифти Sofia Sans і Sofia Sans Extra Condensed: ліцензія SIL OFL, `assets/fonts/LICENSE.txt`.
