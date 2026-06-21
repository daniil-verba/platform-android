# 📱 Platform for Android

**Официальный Android-клиент для децентрализованного мессенджера Platform.**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9-purple.svg)](https://kotlinlang.org/)
[![Android](https://img.shields.io/badge/Android-API%2031+-green.svg)]()

---

## 🔥 Что это?

Android-приложение для мессенджера Platform, построенного на базе децентрализованной P2P-сети Hivemind.

- 🔒 Сквозное шифрование.
- 🌐 P2P без серверов.
- 📱 Нативный Android-интерфейс.

---

## 🚀 Возможности

| Функция | Статус |
|---------|--------|
| Личные сообщения | ⏳ |
| Групповые чаты | ⏳ |
| Передача файлов | ⏳ |
| Push-уведомления | ⏳ |

---

## 📦 Установка

### Из Google Play (скоро)
```bash
# Скоро
```

### Скачать APK
[Скачать последнюю версию](https://github.com/daniil-verba/platform-android/releases)

### Сборка из исходников
1. Открыть проект в Android Studio.
2. Синхронизировать Gradle.
3. Запустить на эмуляторе или устройстве.

---

## 🔧 Сборка

### Требования
- Android Studio Hedgehog+
- Android SDK 31+
- NDK 25+ (для JNI-вызовов к Hivemind)

### Шаги
```bash
git clone https://github.com/daniil-verba/platform-android.git
cd platform-android
./gradlew assembleDebug
```

---

## 🧠 Архитектура

```
┌─────────────────────────────────────┐
│           Platform UI               │
│      (Kotlin + Jetpack Compose)     │
├─────────────────────────────────────┤
│            JNI Wrapper              │
│   (C++ → Kotlin, Kotlin → C++)     │
├─────────────────────────────────────┤
│          Hivemind Library           │
│         (C++, P2P, DHT, Crypto)    │
└─────────────────────────────────────┘
```

---

## 📄 Лицензия

Platform for Android распространяется под **AGPL v3**.

Коммерческая лицензия доступна для компаний.

Подробности: `daniilverba123@gmail.com`

---

## 📞 Контакты

- **Разработчик**: Daniil Verba
- **GitHub**: [daniil-verba](https://github.com/daniil-verba)
- **Почта**: daniilverba123@gmail.com

---

⭐ **Если проект полезен — поставьте звезду!**
