<div align="center">

<img src="assets/main.png" alt="AhillesVPN" width="100%" />

# 🛡 AhillesVPN

**VPN-сервис «под ключ»: панель Marzban с нодами + Telegram-бот для автоматической продажи подписок.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![aiogram](https://img.shields.io/badge/aiogram-3.x-2CA5E0?logo=telegram&logoColor=white)
![Marzban](https://img.shields.io/badge/Marzban-panel%20%2B%20nodes-7B68EE)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## 📖 О проекте

**AhillesVPN** — это собственный VPN-сервис, собранный с нуля — от серверной инфраструктуры до автоматизации продаж. Пользователь сам выбирает тариф, оплачивает и за пару секунд получает рабочую ссылку-подписку — без участия владельца.

Проект состоит из двух частей:

1. **Инфраструктура** — панель Marzban с нодами на нескольких серверах (протоколы VLESS и Trojan).
2. **Telegram-бот** — автоматизация продаж, оплат и выдачи доступа поверх этой панели.

---

## ✨ Возможности

| | Функция |
|---|---|
| 🛒 | Продажа подписок: тарифы **30 / 90 / 180 дней** |
| 🎁 | Бесплатный пробный доступ (3 дня, разово) |
| 💳 | Оплата через **CryptoBot** (крипта) и **Telegram Stars** |
| 👥 | Реферальная программа — 20% с оплат на баланс |
| 🏷 | Промокоды со скидками |
| 🔁 | Автопродление подписки |
| 📲 | Поддержка **VLESS + Trojan**, авто-выдача через Marzban API |
| 👤 | Личный кабинет: подписка, баланс, рефералы |
| ℹ️ | Инструкция по подключению + ссылки на приложения + FAQ |
| 🔐 | Админ-панель: статистика, промокоды, рассылка, управление пользователями |

---

## 🖼 Скриншоты

### Telegram-бот

<div align="center">
  <img src="assets/telegram.png" alt="Интерфейс бота" width="70%" />
</div>

### Панель Marzban

<div align="center">
  <img src="assets/marzban.png" alt="Панель Marzban" width="100%" />
</div>

---

## 🏗 Архитектура

```
Пользователь → Telegram-бот → Marzban API → Панель Marzban → Ноды (VLESS / Trojan)
                  ↓
             Оплата (CryptoBot / Telegram Stars)
```

- **Бот** принимает оплату и через Marzban API создаёт/продлевает пользователя.
- **Панель** выдаёт ссылку-подписку, которая работает на любой ноде.
- **Ноды** на отдельных серверах — распределение нагрузки и выбор локаций.

---


## 🧩 Стек

- **Backend:** Python 3.12, [aiogram 3](https://docs.aiogram.dev/), SQLAlchemy (async), aiohttp
- **Инфраструктура:** Marzban, Xray (VLESS/Trojan), ноды, Linux, Docker
- **Оплаты:** CryptoBot (Crypto Pay API), Telegram Stars
- **База:** SQLite (по умолчанию) или PostgreSQL

---

## 📝 Лицензия

Проект распространяется под лицензией MIT.

<div align="center">

— Сделано с ❤️ для AhillesVPN —

</div>
