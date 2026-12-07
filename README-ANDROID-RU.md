# Slovaq Android wrapper

Это Android-приложение-оболочка для опубликованного сайта Slovaq.

## Как получить APK через GitHub Actions

1. Скопируйте папку `android-app` в корень репозитория Slovaq.
2. Скопируйте `.github/workflows/build-android.yml` в `.github/workflows/` репозитория.
3. Отправьте изменения в GitHub.
4. Откройте вкладку **Actions** → **Build Slovaq Android APK**.
5. Дождитесь зелёного статуса и скачайте артефакт **Slovaq-Android-APK**.

APK будет собираться в облаке GitHub Actions. Для локальной сборки нужен Android Studio/Android SDK и JDK 17.

## Важно
- Приложение открывает опубликованный сайт `https://themyforest-bot.github.io/slovaq/`.
- Поэтому сначала опубликуйте актуальную версию Slovaq на GitHub Pages.
- Для первого запуска и загрузки новых материалов нужен интернет. Кэш сайта может обеспечить часть офлайн-работы после первого посещения.
- Это debug APK для установки и тестирования. Для публикации в Google Play потребуется подписанный release-сборник и настройка ключа подписи.
