# ToDo API (Laravel)

REST API для управления задачами (To-Do List).

## Технологии
- PHP 8+
- Laravel
- MySQL

## Установка
1. Склонировать репозиторий
2. Установить зависимости:
   composer install
3. Настроить .env
4. Выполнить миграции:
   php artisan migrate
5. Запустить сервер:
   php artisan serve

## API Эндпоинты
- POST   /api/tasks
- GET    /api/tasks
- GET    /api/tasks/{id}
- PUT    /api/tasks/{id}
- DELETE /api/tasks/{id}
