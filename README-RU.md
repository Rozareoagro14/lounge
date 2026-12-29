# Lounge RU 1.2.0 — тестовая сборка

> Статус ветки: исходный код проверенного патча импортирован (95 файлов). APK здесь не опубликован; повторная сборка после импорта не проводилась.

Основа: [Lounge v1.2.0](https://github.com/Gingerbreadfork/lounge/tree/b0bc4b745c4bf5e2bfa09c1f2b8f83589700d970). Лицензия MIT, copyright (c) 2026 gingerbreadfork.

## Проверенный комплект от 26.12.2026

- Патч `Lounge-RU-test.patch`: 95 файлов, 11 339 добавлений, 14 удалений. SHA-256: `a5970ed2a0a2a15ca65b568668d933cbf0219baadc339ffddf16d73b3898eed8`.
- APK `Lounge-RU-1.2.0-test.apk`: 81 483 287 байт; SHA-256 `3820da21c3f3048ff72400f273bbbaa6f6cd752dda2e704e969b3e64531f6f9e`.
- 46 Android XML-файлов локализации, 35 PO-каталогов; русский язык в Android, Web Companion, Rust-ядре и плагинах; обновлены списки языков, правила множественного числа и отдельные тесты.
- 31 собранный плагин, ARM64 и ARMv7.
- Отдельный debug-пакет `tv.lounge.launcher.ru`, версия 1.2.0, versionCode 38. Категория HOME и установка обновлений отключены; официальный лаунчер не заменяется.
- Журнал предыдущей сборки сообщает успешный assembleDebug. Полная вычитка и тестирование всех экранов не проводились.

## Импорт

На чистой копии указанного коммита выполнить `git apply --check Lounge-RU-test.patch`, затем `git apply Lounge-RU-test.patch`. Проверить diff, исключить секреты и машинные артефакты, собрать и проверить APK. Не добавлять ключи подписи, локальные настройки или журналы с личными данными.

Для upstream Pull Request выделить только локализацию, без переименования пакета, отключения HOME и обновлений. Актуальную основную ветку (1.2.3 на момент проверки) не откатывать; перенос перевода на неё требует отдельной проверки.

## English

Russian localization test build based on upstream v1.2.0. The localization patch has been imported (95 files); the APK has not been published and the imported source has not yet been rebuilt. Upstream contribution should contain localization only, without test-package isolation changes.
