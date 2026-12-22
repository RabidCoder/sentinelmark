# EventraX · План разработки

[Начать с EX-01](https://github.com/RabidCoder/eventrax/issues/1) · [Открытые задачи по порядку](https://github.com/RabidCoder/eventrax/issues?q=is%3Aissue+is%3Aopen+sort%3Acreated-asc)

**Первая цель — EX-07.** На экране есть имя устройства, кнопка запуска и счётчик. Кадры пока условные. В EX-11 появится первый локальный кадр, в EX-17 — картинка в браузере, в EX-20 — живая передача с одного устройства.

### Первые семь шагов с нуля

Начни с `app/src/main/java/com/eventrax/MainActivity.kt`. На каждом шаге сначала предскажи результат, запусти приложение и объясни разницу. Если сборка не проходит, сохрани первую ошибку и вернись к последнему рабочему состоянию.

| Шаг | Что разобрать | Маленький эксперимент |
| --- | --- | --- |
| EX-01 | [Функции и строки](https://kotlinlang.org/docs/basic-syntax.html) | Поменяй аргумент функции приветствия. Сравни Preview и эмулятор. |
| EX-02 | Компоновка Compose | Поменяй местами текст и кнопку. Найди, что определяет их порядок. |
| EX-03 | [Состояние](https://developer.android.com/develop/ui/compose/state) | Нажми кнопку дважды. Почему подпись вернулась к исходной? |
| EX-04 | Событие и владелец состояния | Покажи два разных состояния одного экрана в Preview. Поверни эмулятор. |
| EX-05 | `enum`, `when`, тесты | Проверь повторный запуск без интерфейса. Какой переход разрешён? |
| EX-06 | [Nullable-типы](https://kotlinlang.org/docs/null-safety.html) | Сравни пустую строку, пробелы и имя с пробелами по краям. |
| EX-07 | [Отмена эффекта](https://developer.android.com/develop/ui/compose/side-effects) | Несколько раз запусти и останови счётчик. Убедись, что он не ускоряется. |

### Границы прототипа

Используем свой стенд и тестовый экран без личных данных. [MediaProjection](https://developer.android.com/media/grow/media-projection) запускается с явным согласием на каждый сеанс, видимой индикацией и доступной остановкой. Если устройство не допускает такой режим, фиксируем ограничение. Для отладки сети сначала отправляем синтетический JPEG. До пилота проверяем разграничение доступа и отзыв разрешений. Запись и архив требуют отдельного решения.

## Как продолжать работу

Бери первую незакрытую задачу по порядку ниже. Изучи ровно то, что нужно для её выполнения, напиши код самостоятельно и проверь результат по последнему пункту в Issue. Укажи номер задачи в коммите. Закрывай задачу после проверки.

Перед паузой оставь комментарий — что получилось, где остановился и что проверить первым при возвращении. При блокировке укажи причину и выбери независимый шаг. Используй вымышленные данные.

Это черновой порядок без сроков. После каждого этапа можно менять следующие задачи, дробить их и переставлять в этом списке. Текущий статус хранится в GitHub Issues.

## Kotlin и первый экран

- [EX-01 · Запустить шаблон и изменить приветствие](https://github.com/RabidCoder/eventrax/issues/1)
- [EX-02 · Собрать статический экран агента](https://github.com/RabidCoder/eventrax/issues/2)
- [EX-03 · Переключать статус одной кнопкой](https://github.com/RabidCoder/eventrax/issues/3)
- [EX-04 · Отделить состояние от отображения](https://github.com/RabidCoder/eventrax/issues/4)
- [EX-05 · Описать состояния сеанса и проверить переходы](https://github.com/RabidCoder/eventrax/issues/5)
- [EX-06 · Добавить проверяемое имя устройства](https://github.com/RabidCoder/eventrax/issues/6)
- [EX-07 · Показать счётчик условных кадров](https://github.com/RabidCoder/eventrax/issues/7)

## A · Локальный кадр

- [EX-08 · Обработать системное согласие и отказ](https://github.com/RabidCoder/eventrax/issues/8)
- [EX-09 · Запустить видимый сервис только после согласия](https://github.com/RabidCoder/eventrax/issues/9)
- [EX-10 · Управлять жизненным циклом MediaProjection](https://github.com/RabidCoder/eventrax/issues/10)
- [EX-11 · Получить один кадр своего тестового экрана](https://github.com/RabidCoder/eventrax/issues/11)
- [EX-12 · Проверить геометрию и получить JPEG в памяти](https://github.com/RabidCoder/eventrax/issues/12)
- [EX-13 · Удерживать частоту без накопления кадров](https://github.com/RabidCoder/eventrax/issues/13)

## A · FastAPI и браузер

- [EX-14 · Описать контракт одного тестового потока](https://github.com/RabidCoder/eventrax/issues/14)
- [EX-15 · Поднять FastAPI и принять синтетический JPEG](https://github.com/RabidCoder/eventrax/issues/15)
- [EX-16 · Выдать последний кадр авторизованному зрителю](https://github.com/RabidCoder/eventrax/issues/16)
- [EX-17 · Показать меняющуюся картинку в браузере](https://github.com/RabidCoder/eventrax/issues/17)

## A · Интеграция

- [EX-18 · Проверить доступ к своему серверу с Android](https://github.com/RabidCoder/eventrax/issues/18)
- [EX-19 · Отправить из Android одну тестовую картинку](https://github.com/RabidCoder/eventrax/issues/19)
- [EX-20 · Провести живой поток от тестового окна до браузера](https://github.com/RabidCoder/eventrax/issues/20)
- [EX-21 · Пережить обрыв и проверить границы сеанса](https://github.com/RabidCoder/eventrax/issues/21)
- [EX-22 · Проверить возможность пилота по классам устройств](https://github.com/RabidCoder/eventrax/issues/22)

## B · Несколько устройств

- [EX-23 · Изолировать устройства на сервере](https://github.com/RabidCoder/eventrax/issues/23)
- [EX-24 · Собрать строку линии и полноэкранный просмотр](https://github.com/RabidCoder/eventrax/issues/24)
- [EX-25 · Измерить нагрузку многопоточного просмотра](https://github.com/RabidCoder/eventrax/issues/25)

## C · Доступ и управление

- [EX-26 · Развести зрителей, администраторов и устройства](https://github.com/RabidCoder/eventrax/issues/26)
- [EX-27 · Редактировать линии и устройства без деплоя](https://github.com/RabidCoder/eventrax/issues/27)

## D · Пилот

- [EX-28 · Провести согласованный пилот на одном устройстве](https://github.com/RabidCoder/eventrax/issues/28)
- [EX-29 · Расширять пилот по одной группе и оформить релиз](https://github.com/RabidCoder/eventrax/issues/29)

## После MVP · События

- [EX-30 · Проверить детектор ошибок на синтетических кадрах](https://github.com/RabidCoder/eventrax/issues/30)
- [EX-31 · Собрать тестовый клип до и после ошибки](https://github.com/RabidCoder/eventrax/issues/31)
- [EX-32 · Отметить простои и системные события](https://github.com/RabidCoder/eventrax/issues/32)
- [EX-33 · Оценить отдельный режим архива и срок хранения](https://github.com/RabidCoder/eventrax/issues/33)
