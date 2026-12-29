# Happy New Year — GitHub Pages

Праздничная страница: танцующий человечек (модель GLB с анимацией вшита прямо в `index.html`) на заснеженной поляне с ёлками, подарками и снегом.

## Деплой на GitHub Pages

1. Создай пустой публичный репозиторий на GitHub, например `newyear` (без README).
2. В папке проекта выполни:
   ```bash
   git remote add origin https://github.com/<твой-логин>/newyear.git
   git push -u origin main
   ```
3. В репозитории: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, папка `/ (root)` → Save**.
4. Через 1–2 минуты сайт будет доступен по адресу:
   `https://<твой-логин>.github.io/newyear/`

## Зависимости

`index.html` самодостаточен (модель внутри), но three.js подгружается с CDN `cdn.jsdelivr.net`, поэтому при показе нужен интернет.
