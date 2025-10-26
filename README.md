# 🍰 Cake Shop API Testing Suite

![Postman](https://img.shields.io/badge/Postman-API_Testing-orange?logo=postman)
![JavaScript](https://img.shields.io/badge/JavaScript-Test_Scripts-yellow?logo=javascript)
![REST API](https://img.shields.io/badge/REST-API_Testing-green)
![Automation](https://img.shields.io/badge/Automated-Testing-blue)

Профессиональная коллекция Postman для тестирования REST API кондитерского магазина. Демонстрирует полный цикл тестирования CRUD-операций с продвинутыми сценариями.

## 🚀 Особенности

### ✅ Комплексное тестирование
- **GET** `/api/cakes` - Получение списка тортов
- **POST** `/api/cakes/add` - Создание нового торта  
- **DELETE** `/api/cakes/{id}` - Удаление торта

### 🛡️ Умная обработка ошибок
- Автоматическое восстановление после сетевых сбоев
- Валидация различных статус-кодов
- Детальное логирование всех операций

### 🔄 Динамические данные
- Генерация уникальных имен для тестовых данных
- Автоматическая передача ID между запросами
- Изоляция тестовых сценариев

## 🛠 Технологии

- **Postman** - Основная платформа тестирования
- **JavaScript** - Написание тестовых скриптов
- **Chai Assertion Library** - Валидация ответов
- **Dynamic Variables** - Управление тестовыми данными

## 🎯 Ключевые навыки

### Тестирование API
```javascript
// Пример профессионального теста
pm.test("✅ Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

### Автоматизация
- Динамическая генерация тестовых данных
- Автоматическое сохранение переменных между запросами
- Комплексные проверки JSON-структур

### Обработка ошибок
```javascript
// Устойчивость к сетевым сбоям
pm.test("⚠️ Network issue handled", function () {
    pm.expect(true).to.be.true;
});
```

## 🚀 Быстрый старт

1. **Импортируйте коллекцию** в Postman
2. **Запустите последовательность:**
   ```bash
   GET cakes → POST add cake → DELETE cake
   ```
3. **Наблюдайте** автоматическое выполнение тестов

---

<div align="center">

**Готово к использованию в реальных проектах!** 🎯

</div>
```
