<img src="assets/hero-ru.svg" width="100%" alt="Volfheim — Windows, сети и Android">

[English](README.md) &nbsp; · &nbsp; **Русский**

Пишу и поддерживаю утилиты для Windows на **Python и C#**. Ещё работаю с локальными сетями и разрабатываю модули для Android. Здесь собрал свои проекты, исходники и релизы.

## [Binity](https://github.com/Volfheim/Binity)

[v3.4.2](https://github.com/Volfheim/Binity/releases/tag/v3.4.2) · Python · PyQt6 · Windows API · [Скачать&nbsp;↗](https://github.com/Volfheim/Binity/releases/latest)

Корзину можно убрать с рабочего стола и всё равно видеть, как она заполняется. В трее Windows у Binity для этого пять значков. Наведи курсор, чтобы узнать размер, или открой корзину двойным щелчком.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/binity-ru-light.png">
  <img src="assets/binity-ru.png" width="100%" alt="Меню трея, настройки, подтверждение очистки и окно «О программе» в Binity 3.4.2">
</picture>

Binity проверяет состояние корзины в фоне. Если запустить обновление во время очистки, программа дождётся её завершения и только потом установит новую версию.

## [V-Link](https://github.com/Volfheim/V-Link)

[v2.4.10](https://github.com/Volfheim/V-Link/releases/tag/v2.4.10) · Python · PyQt6 · aiohttp · [Скачать&nbsp;↗](https://github.com/Volfheim/V-Link/releases/latest)

Перетащи папку проекта в окно V-Link, чтобы отправить её на другой ПК с сохранением структуры каталогов. Чтобы передать фото с телефона или забрать документ, отсканируй QR-код. На телефоне достаточно браузера.

<img src="assets/v-link-ru.png" width="100%" alt="Окно V-Link на ПК и список файлов в браузере телефона с демонстрационными данными">

<sub>Окно Windows и страница в браузере телефона. Устройства, файлы и ход передачи показаны на примере.</sub>

## [Smart Audio Switcher](https://github.com/Volfheim/SmartAudioSwitcher)

[v3.1.3](https://github.com/Volfheim/SmartAudioSwitcher/releases/tag/v3.1.3) · C# · WPF · Core Audio · [Скачать&nbsp;↗](https://github.com/Volfheim/SmartAudioSwitcher/releases/latest)

Для звонков — наушники, для фильмов — колонки. Каждому устройству можно назначить горячие клавиши или настроить переключение звука по активному приложению. Отдельная комбинация отключает микрофон.

<details>
<summary>Показать устройства, горячие клавиши и правила для приложений</summary>

![Настройки Smart Audio Switcher с примерами устройств и горячих клавиш](assets/smart-audio-switcher.png)

</details>

## Сети и Android

### [Overseer Network](https://github.com/Volfheim/OverseerNetwork)

Локальная панель показывает серверы на 3D-глобусе. Можно проверить нагрузку на процессор и расход памяти, а перед перезапуском службы — просмотреть план действий.

<details>
<summary>Посмотреть глобус с 18 демонстрационными узлами</summary>

![Глобус Overseer Network с демонстрационными узлами](assets/overseer.gif)

</details>

### Модули Magisk

- **[VPN To Hotspot](https://github.com/Volfheim/vpn-to-hotspot)** · [v1.5](https://github.com/Volfheim/vpn-to-hotspot/releases/tag/v1.5) направляет IPv4-трафик подключённых устройств через VPN на телефоне. Раздача по USB проверена. Для Wi-Fi ещё нужна сквозная проверка на реальном устройстве.
- **[AI Unlock](https://github.com/Volfheim/AI_Unlock)** · [v4.5](https://github.com/Volfheim/AI_Unlock/releases/tag/v4.5) по запросу обновляет `hosts` для доступа к ИИ-сервисам и блокировки рекламы. Проверяет данные и сохраняет резервную копию.

## Вклад в другие проекты

Для [imperative-dots](https://github.com/ilyamiro/imperative-dots) я предложил переключение языка и русский перевод оболочки Quickshell, включая даты и уведомления.

[PR #66](https://github.com/ilyamiro/imperative-dots/pull/66) остаётся открытым. Авторы архивировали репозиторий, не включив эти изменения. [Мой форк ↗](https://github.com/Volfheim/imperative-dots)

---

Нашёл ошибку? Открой issue в репозитории проекта. Укажи версию программы и шаги, которые помогут повторить проблему.
