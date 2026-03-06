---
name: api-integration
description: Интеграция с внешними API (Vapi.ai, Twilio, Airtable, Make.com)
---

# 🔗 API Integration (Интеграция с API)

Этот скилл помогает правильно подключать, настраивать и использовать внешние API-сервисы для проекта голосового ИИ-ассистента ресторана.

## Когда использовать

- Настройка подключения к Vapi.ai, Twilio, Airtable, Make.com
- Проектирование webhook-эндпоинтов
- Работа с авторизацией и API-ключами
- Отладка API-вызовов
- Проектирование структуры данных между сервисами

## Сервисы проекта

### 1. Vapi.ai (Голосовой ИИ)
**Роль**: Мозг и голос ассистента «Кармен»

**Ключевые API-эндпоинты:**
- `POST /assistant` — создание/обновление ассистента
- `POST /phone-number` — привязка телефонного номера
- Webhooks для получения данных из разговоров
- `TransferCall` — переадресация на менеджера

**Настройка:**
```json
{
  "name": "Carmen",
  "model": {
    "provider": "openai",
    "model": "gpt-4",
    "systemPrompt": "Ты хостес ресторана..."
  },
  "voice": {
    "provider": "elevenlabs",
    "voiceId": "...испанский женский голос..."
  },
  "language": "es",
  "endCallMessage": "¡Gracias! ¡Hasta pronto!"
}
```

**Webhook-данные от Vapi:**
```json
{
  "type": "function-call",
  "functionCall": {
    "name": "createReservation",
    "parameters": {
      "customerName": "...",
      "date": "2026-03-15",
      "time": "20:00",
      "partySize": 4,
      "phone": "+34...",
      "specialRequests": "..."
    }
  }
}
```

### 2. Twilio (Телефония + SMS)
**Роль**: Виртуальный номер +34 и SMS-рассылка

**Ключевые API:**
- Покупка номера: `POST /IncomingPhoneNumbers`
- Отправка SMS: `POST /Messages`
- Настройка переадресации входящих на Vapi

**Пример отправки SMS (через Make.com HTTP-модуль):**
```
POST https://api.twilio.com/2010-04-01/Accounts/{SID}/Messages
Body:
  To: +34600123456
  From: +34900123456
  Body: "¡Hola! Le recordamos su reserva hoy a las 20:00. ¡Le esperamos!"
```

**Шаблоны SMS:**
| Тип | Текст |
|-----|-------|
| Подтверждение | "Reserva confirmada: {дата} a las {время}, {кол-во} personas. ¡Le esperamos!" |
| Напоминание | "¡Hola {имя}! Le recordamos su reserva hoy a las {время}. ¡Hasta pronto!" |
| Изменение | "Su reserva ha sido modificada: {дата} a las {время}. Gracias." |
| Отмена | "Su reserva del {дата} ha sido cancelada. Esperamos verle pronto." |

### 3. Airtable (База данных)
**Роль**: Электронный журнал бронирований

**Ключевые API:**
- `POST /v0/{baseId}/{tableId}` — создать запись
- `PATCH /v0/{baseId}/{tableId}/{recordId}` — обновить запись
- `GET /v0/{baseId}/{tableId}?filterByFormula=...` — поиск записей
- `DELETE /v0/{baseId}/{tableId}/{recordId}` — удалить запись

**Формула фильтрации (поиск по телефону):**
```
filterByFormula=AND({Телефон}="+34600123456", {Статус}="Подтверждено")
```

**Формула фильтрации (брони на сегодня):**
```
filterByFormula=AND(IS_SAME({Дата}, TODAY(), 'day'), {SMS отправлено}=FALSE())
```

### 4. Make.com (Связующее звено)
**Роль**: Оркестрация всех сервисов

**Модули:**
- Webhook (триггер) — получает данные от Vapi
- Airtable (Search/Create/Update) — работа с базой
- Twilio (Send SMS) — отправка сообщений
- HTTP (Request) — кастомные вызовы

## Безопасность API-ключей

- **НИКОГДА** не храни API-ключи в коде
- Используй переменные окружения (`env`) или конфигурации Make.com
- Минимальные права: каждый ключ только для нужных действий
- Ротация ключей: обновляй каждые 90 дней

## Обработка ошибок

| HTTP-код | Значение | Действие |
|----------|----------|----------|
| 200 | Успех | Продолжить |
| 400 | Плохой запрос | Проверить данные, уведомить |
| 401 | Не авторизован | Проверить API-ключ |
| 404 | Не найдено | Запись не существует |
| 429 | Лимит запросов | Подождать и повторить |
| 500 | Ошибка сервера | Повторить через 5 сек, макс 3 раза |
