# Cepesh

Приватный Android-клиент для SSH и Mosh: без аккаунтов, облака и
телеметрии Cepesh. Серверы, ключи и пароли хранятся только на устройстве
(Android Keystore, SQLCipher).

В этом репозитории публикуются **Public-сборки** приложения и ведётся
обратная связь через Issues. Исходный код Cepesh проприетарный и не
распространяется; исходники и лицензии сторонних компонентов — в каждом
релизе и в файлах ниже.

## Установка

1. Откройте [последний релиз](https://github.com/Mariga-Rock/cepesh-releases/releases/latest).
2. Скачайте `app-public-release.apk` на телефон.
3. Разрешите установку из этого источника и установите APK.
4. При желании сверьте sha256 с файлом `app-public-release.apk.sha256` из
   релиза.
5. Откройте Cepesh, добавьте сервер и подключитесь.

Обновления ставятся установкой нового APK поверх старого: релизы подписаны
одним ключом Cepesh. Требования: Android 14+ (minSdk 34), arm64-v8a /
armeabi-v7a.

Публичная сборка рассчитана на русскоязычных пользователей в РФ: регион
проверяется локально при запуске, без сети и телеметрии.

## Возможности Public-сборки

- **SSH** — пароль, публичный ключ (Ed25519 / RSA / ECDSA P-256).
- **Mosh** — нативный клиент, переживает смену сети и долгие паузы
  (на сервере нужен `mosh-server`: `apt install mosh`).
- **Вкладки и split-view** — несколько серверов одновременно.
- **Подсказки и быстрая строка ввода** для TUI-приложений (nano, htop, vim
  и др.).
- **Импорт**: `~/.ssh/config`, `known_hosts`, ConnectBot XML, `.cepesh`.
- **Экспорт**: `.cepesh` (конфиг без секретов), `.cepeshvault`
  (AES-256-GCM + PBKDF2-SHA256, 600 000 итераций), OpenSSH config.
- **Сниппеты**, локальные отчёты о сбоях, подсказка про оптимизацию батареи.
- **Темы**: Tokyo Night и Light Peony бесплатно; остальные темы — в Pro.

## Free и Pro

- **Free:** до 20 серверов, до 5 вкладок, темы Tokyo Night и Light Peony.
- **Pro:** 990 ₽ по раннему тарифу (обычно 1 490 ₽) разово — серверы и
  вкладки без ограничений, все темы Cepesh, ручной порядок серверов,
  бессрочная офлайн-лицензия на одно устройство. Активация уже выданного
  кода: **Настройки → Лицензия**.
- Покупка Pro — на сайте проекта через Robokassa (после запуска сайта
  покупки); условия раннего тарифа, доставка кода и возврат описаны на
  сайте: https://mariga-rock.github.io/ru/cepesh/
- В публичную Pro-лицензию не входят AI-агент, SFTP, локальные туннели
  портов, TOTP-автоподстановка, ENV_VARS и Eternal Terminal.
- Telegram-бот используется только для поддержки и платежи не принимает.

## Приватность и документы

Cepesh не использует аккаунты, облако и телеметрию. Диагностика собирается
локально и отправляется только по вашему действию, после предпросмотра и
редакции секретов. Отчёты о сбоях остаются на устройстве.

- [Условия использования](https://mariga-rock.github.io/ru/cepesh/terms.html)
- [Политика конфиденциальности](https://mariga-rock.github.io/ru/cepesh/privacy.html)
- [Доставка и возврат](https://mariga-rock.github.io/ru/cepesh/refund.html)
- [Сайт проекта](https://mariga-rock.github.io/ru/cepesh/)

## Поддержка

- Telegram-бот [@cepesh_app_bot](https://t.me/cepesh_app_bot) — вопросы, FAQ,
  личные обращения. Обычно отвечает в течение 1–3 рабочих дней; для Pro —
  приоритетно, обычно 1 рабочий день. Это ориентировочные сроки, не SLA.
- [GitHub Issues](https://github.com/Mariga-Rock/cepesh-releases/issues/new/choose) —
  ошибки и идеи по шаблонам. Можно писать по-русски или по-английски.
  Не прикладывайте пароли, ключи, токены и реальные адреса серверов.
- **Уязвимости** — не в Issues: только лично через Telegram, см.
  [SECURITY.md](SECURITY.md). Правила Issues — в
  [CONTRIBUTING.md](CONTRIBUTING.md).

## Лицензия

Cepesh — проприетарное ПО ([LICENSE](LICENSE)). В состав входят сторонние
компоненты под их собственными лицензиями; главный из них — Mosh (GPLv3+ с
исключением OpenSSL). Исходники Mosh и скрипт сборки публикуются в каждом
релизе как `mosh-source.tar.gz`, условия предложения исходников —
[SOURCE_OFFER.md](SOURCE_OFFER.md), тексты лицензий — в `LICENSES/` и
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## English

Cepesh is a private Android SSH/Mosh client — no Cepesh accounts, cloud or
telemetry. This repository hosts Public builds and issue tracking only;
Cepesh's own source code is proprietary.

Download `app-public-release.apk` from the latest release (Android 14+,
arm64-v8a / armeabi-v7a). Free: up to 20 servers and 5 tabs, Tokyo Night
and Light Peony themes. Pro: 990 ₽ early-bird (regular 1,490 ₽) one-time —
unlimited servers and tabs, all Cepesh themes, manual server ordering,
perpetual offline device-bound license. Public builds are intended for
Russian-speaking users in Russia (region is checked locally at startup, no
network or telemetry).

Support: Telegram [@cepesh_app_bot](https://t.me/cepesh_app_bot) or GitHub
Issues. Report vulnerabilities privately via Telegram — see
[SECURITY.md](SECURITY.md). Third-party source and license terms:
[SOURCE_OFFER.md](SOURCE_OFFER.md), `LICENSES/`,
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
