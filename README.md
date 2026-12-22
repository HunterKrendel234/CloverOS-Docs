# Документация CloverOS

Откройте `index.html` в браузере для локального просмотра. Поиск, стили и подсветка кода работают без сборки и доступа к интернету.

## Публикация на GitHub Pages

1. Создайте на GitHub пустой репозиторий без начальных файлов. Скопируйте его HTTPS-адрес.
2. В терминале откройте папку `CloverOS-Docs` с этим файлом. Замените `REPO_URL` в командах адресом нового репозитория. Включите в публикацию пустой файл `.nojekyll`.

```sh
git init -b main
git add .
git commit -m "Документация CloverOS"
git remote add origin REPO_URL
git push -u origin main
```

3. В репозитории откройте **Settings → Pages**. В разделе **Build and deployment** выберите **Deploy from a branch**, затем ветку `main` и папку `/ (root)`. Нажмите **Save**.
4. Дождитесь публикации и перейдите по адресу сайта в разделе Pages. Проверьте переходы и поиск по `navigate_wait`.

Подробнее в [инструкции GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).
