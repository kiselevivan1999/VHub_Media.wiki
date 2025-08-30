# Схема взаимодействия сервисов (MVP)
<img width="748" height="681" alt="Схема взаимодействия сервисов" src="https://github.com/user-attachments/assets/75743a68-21ec-49ae-925b-0dd28ebfa800" />

## Endpoints (MVP)
### *<u>MediaService</u>*
**POST** /media/catalog/new - добавление нового фильма.\
**DELETE** /media/catalog/delete/{id} - удаление фильма по ID.\
**GET** /media/catalog/{id} - получение фильма по ID.\
**POST** /media/catalog - получение фильмов по фильтру.

**POST** /media/trailers/upload - загрузка видео на сервер.\
**GET** /media/trailers/download/{id} - скачивание видео по ID.\
**DELETE** /media/trailers/delete/{id} - удаление видео по ID.

### *<u>UsersService</u>*
**POST** /users/sign-up - регистрация нового пользователя.\
**POST** /users/auth - авторизация пользователя.\
**POST** /users/recover-password - восстановление пароля.\
**GET** /users/{id} - получение пользователя по ID.\
**GET** /users - получение всех пользователей с заданным фильтром подписки.

**POST** /users/{userId}/subscriptions/create-or-update - cоздание/обновление подписки пользователя.\
**DELETE** /users/{userId}/subscriptions/clear - удаление подписки пользователя.\
**POST** /users/subscriptions/users - получить всех пользователей, у которых подписка удовлетворяет фильтру.

**POST** /users/reviews/new - создание новой рецензии на фильм.\
**DELETE** /users/reviews/delete/{id} - удаление рецензии по ID.\
**POST** /users/reviews/like - поставить лайк на рецензию.

**POST** /users/rights/grant - добавление прав модератора (**только для админа**).\
**POST** /users/rights/revoke - отзыв прав модератора (**только для админа**).

**POST** /users/catalogs/create-custom-catalog - создание кастомного каталога.\
**POST** /users/catalogs/{catalogId}/add-movie - добавить фильм в кастомный каталог.\
**DELETE** /users/catalogs/{catalogId}/delete-movie - удаление фильма из кастомного каталога.\
**DELETE** /users/catalogs/clear/{id} - очищение каталога.\
**DELETE** /users/catalogs/delete/{id} - удаление каталога.

### *<u>NotificationsService</u>*
**POST** notifications/send - рассылка сообщений группе пользователей по фильтру (**только для админа**).

Предполагается два вида уведомлений:
1. Уведомление пользователя о том, что его рецензия понравилась другому пользователю (он поставил лайк).
2. Уведомление пользователя о том, что вышел новый фильм/сериал из его подписки (подписка - набор заданных пользователем
 параметров - жанр, актер, продюсер и т.д., которые учитываются при выходе нового фильма/сериала).