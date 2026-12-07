# 🎵 DEEPNIGHT DSP v1.0.5 - Multiplatform Studio Audio Processor

[![Android TV](https://img.shields.io/badge/Platform-Android%20TV-00E5FF?style=for-the-badge&logo=android)](https://github.com/Igor1974/DeepNight-DSP)
[![Linux Desktop](https://img.shields.io/badge/Platform-Linux%20Desktop-FCC624?style=for-the-badge&logo=linux)](https://github.com/Igor1974/DeepNight-DSP)
[![Windows Desktop](https://img.shields.io/badge/Platform-Windows%20Desktop-0078D4?style=for-the-badge&logo=windows)](https://github.com/Igor1974/DeepNight-DSP)
[![Version](https://img.shields.io/badge/Version-1.0.5-10B981?style=for-the-badge)](https://github.com/Igor1974/DeepNight-DSP/releases)
[![License](https://img.shields.io/badge/License-PRO%20Ultimate-FFD600?style=for-the-badge)](https://github.com/Igor1974/DeepNight-DSP)
[![Language](https://img.shields.io/badge/Engine-Pure%20C%2B%2B20-A855F7?style=for-the-badge)](https://github.com/Igor1974/DeepNight-DSP)

> **Автор идеи и концепта**: **`~ИГОРЬ~ (4PDA)`**  
> **Официальный профиль GitHub**: [Igor1974](https://github.com/Igor1974)  
> **Официальные релизы**: [Скачать сборки (Releases)](https://github.com/Igor1974/DeepNight-DSP/releases)

---

![DeepNight DSP Main UI](screenshot.png)

---

## 🆕 Что нового в v1.0.5 (Android)

- **📱 Мгновенная активация PRO с телефона по Wi-Fi (QR-код)**: в окне активации на Android TV, планшетах и автомагнитолах появился QR-код встроенного локального веб-сервера - отсканируйте камерой смартфона, скопируйте ID устройства в одно касание и вставьте ключ без ввода с пульта.
- **🔒 Безопасность локального сервера**: сервер запускается только пока открыто окно активации и автоматически останавливается сразу после закрытия диалога или успешной активации.
- **⌨️ Исправлена клавиатура на Android TV**: устранено самопроизвольное всплытие и мигание экранной клавиатуры поверх QR-кода при открытии окна активации.

---

## 🌟 О программе

**DeepNight DSP** - это высокопроизводительный мультиплатформенный 15-полосный аудиопроцессор студийного класса на базе нативного **C++20 ядра**, разработанный для **Android TV / Планшетов / Автомагнитол**, **Linux Desktop (PipeWire / PulseAudio)** и **Windows Desktop (WASAPI Loopback)**.

Программа кардинально улучшает звучание любых колонок, саундбаров и наушников благодаря субмиллисекундной фильтрации частот в реальном времени.

---

## 🚀 Поддерживаемые Платформы:

| Платформа | Технология обработки | Интерфейс / Режим | Релизный пакет |
| :--- | :--- | :--- | :--- |
| **Android TV / Смарт-ТВ / Планшеты / Авто** | Native C++ NDK Engine | Compose TV UI & Background Service | `DeepNight_DSP_v1.0.5.apk` |
| **Linux Desktop** | PipeWire / PulseAudio Monitor | GTK3 Cosmic GUI & System Daemon (`deepnight-dspd`) | `DeepNight_DSP_v1.0.4-Linux-x86_64.tar.gz` |
| **Windows Desktop** | WASAPI Loopback Engine | Win32 Native App & CLI Utility | `DeepNight_DSP_v1.0.4-Windows-x64.zip` |

---

## 🆓 Что доступно БЕСПЛАТНО и БЕССРОЧНО (FREE-версия):
Даже когда тестовый период истекает, приложение **НЕ заблокируется** и продолжит работать:
1. **Основной переключатель DSP-эффектов** (`DSP Эффекты: Вкл / Выкл`).
2. **Базовый сброс на 0 дБ** (плоская чистая АЧХ).
3. **Автозапуск вместе с системой** при включении ПК или ТВ.
4. **Фоновый защищенный сервис/демон обработки звука**.
5. **Спектроанализатор спектра в реальном времени**.

---

## 👑 Что дает PRO-версия (за 390 ₽ один раз и навсегда):
PRO-лицензия разблокирует профессиональные инструменты точной настройки:
1. **Кастомный набор звуковых пресетов** (*Кино, Музыка, Голос, Ночной, W-Shape, M-Shape*).
2. **Ручная 15-полосная точечная подстройка эквалайзера** (от 20 Гц до 18 кГц с дБ-индикацией).
3. **Усиление суб-баса (Sub-Bass Boost)** и пространственная **3D-стереопанорама (Virtualizer)**.
4. **Регулятор Loudness Gain и точный баланс каналов L/R**.
5. **6 профилей студийной реверберации** (*Small Room, Large Room, Medium Hall, Large Hall, Plate*).
6. **Единая лицензия**: один ключ активации подходит для всех ваших устройств!

---

## 💳 Инструкция по активации PRO:
1. Отсканируйте QR-код оплаты в приложении или перейдите на страницу оплаты **[ЮMoney (390 руб.)](https://yoomoney.ru/to/41001983944189)**.
2. Отправьте ваш **ID устройства** (например: `DSP-LNX-IGOR-MINIPC`, отображается в шапке приложения и на мобильной QR-странице активации) на email: **Deep-Nigth@ya.ru**.
3. На Android TV, планшете или автомагнитоле откройте окно активации, отсканируйте QR-код **"Ввод с телефона"** камерой смартфона и вставьте ключ - он мгновенно передастся по Wi-Fi (также доступен обычный ввод ключа или CLI на ПК: `deepnight-dsp-cli activate <KEY>`).

---

## 📥 Скачать

Готовые релизные пакеты для всех систем доступны в разделе **[Releases](https://github.com/Igor1974/DeepNight-DSP/releases)**:
- 📺 **[Android TV / Tablet / Auto APK (v1.0.5)](https://github.com/Igor1974/DeepNight-DSP/releases/tag/v1.0.5)** (`DeepNight_DSP_v1.0.5.apk`)
- 🪟 **[Windows x64 Release ZIP (v1.0.4)](https://github.com/Igor1974/DeepNight-DSP/releases/tag/v1.0.4)** (`DeepNight_DSP_v1.0.4-Windows-x64.zip`)
- 🐧 **[Linux x86_64 Bundle (v1.0.4)](https://github.com/Igor1974/DeepNight-DSP/releases/tag/v1.0.4)** (`DeepNight_DSP_v1.0.4-Linux-x86_64.tar.gz`)

---

© 2026 **~ИГОРЬ~ (4PDA)** • ALL RIGHTS RESERVED.  
*Копирование, перепродажа и декомпиляция кода запрещены.*
