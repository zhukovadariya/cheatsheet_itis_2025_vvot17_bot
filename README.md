# Telegram Bot for OS Exam Questions

Telegram бот для подготовки к экзамену по операционным системам с использованием Yandex Cloud AI сервисов.

## Функциональность

- **Ответы на вопросы** - генерация ответов через YandexGPT
- **Распознавание фото** - обработка вопросов с изображений через YandexVision  
- **Команды бота** - `/start`, `/help`
- **Обработка ошибок** - корректные ответы на некорректные запросы

## Архитектура
Telegram → Yandex Cloud Functions → YandexGPT/YandexVision → Ответ пользователю

**Используемые сервисы Yandex Cloud:**
- Cloud Functions - хостинг кода бота
- YandexGPT - генерация ответов
- YandexVision - распознавание текста с фото
- Object Storage - хранение инструкций
- IAM - управление доступом

# Инициализация
terraform init

# Развертывание
terraform apply -auto-approve

# Удаление
terraform destroy -auto-approve
