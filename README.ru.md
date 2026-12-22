![EventraX · Мониторинг экранов Android](docs/cover.png)

[English](README.md)　 ·　 [План разработки](docs/ROADMAP.md)　 ·　 [Первый шаг](https://github.com/RabidCoder/eventrax/issues/1)　 ·　 [Открытые задачи](https://github.com/RabidCoder/eventrax/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)

# EventraX · Мониторинг экранов Android

Что увидел оператор на терминале в момент ошибки? Первая цель EventraX — показать одно тестовое окно Android в браузере с разрешения оператора. Позже планируется сохранять короткие фрагменты вокруг события.

> **В разработке** · Kotlin · Jetpack Compose · Android
>
> В репозитории есть стартовое приложение на Kotlin и Jetpack Compose. Передача экрана и сервер FastAPI пока в плане.

## От экрана до браузера

Три проверки помогут понять, где возникла проблема.

| Этап | Что должно получиться |
| --- | --- |
| [Локальный захват](https://github.com/RabidCoder/eventrax/issues/11) | Оператор разрешает показ окна. Телефон получает один кадр. |
| [Просмотр в браузере](https://github.com/RabidCoder/eventrax/issues/17) | Тестовая картинка обновляется в браузере без подключённого телефона. |
| [Прямой эфир](https://github.com/RabidCoder/eventrax/issues/20) | В браузере видны изменения тестового окна. После остановки сеанса передача прекращается. |

**Управление сеансом** — Для каждого запуска нужны явное согласие, видимый индикатор и кнопка остановки. Если связь оборвалась, зритель должен видеть, что кадр устарел.

## Запуск Android-приложения

1. Открой корень репозитория в Android Studio. Выбери JDK 21, установи SDK из [настроек модуля](app/build.gradle.kts) и синхронизируй Gradle.
2. Выбери эмулятор API 36 и запусти конфигурацию `app`.
3. На экране появится **Hello Android!** Поменяй имя, переданное в `Greeting` в [MainActivity.kt](app/src/main/java/com/eventrax/MainActivity.kt), и запусти приложение ещё раз.

---

[Alexander Krechetov](https://github.com/RabidCoder) · [MIT](LICENSE)
