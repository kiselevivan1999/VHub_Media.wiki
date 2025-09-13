# Схема взаимодействия сервисов (MVP)
<img width="836" height="784" alt="image" src="https://github.com/user-attachments/assets/dae17427-20b7-4250-9507-568468ac452b" />

## Endpoints (MVP)
### *<u>MediaService</u>*
**POST** /media/movies/new - добавление нового фильма.\
**DELETE** /media/movies/delete/{id} - удаление фильма по ID.\
**GET** /media/movies/{id} - получение фильма по ID.\
**POST** /media/movies - получение фильмов по фильтру.

**POST** /media/persons/new - добавление новой персоны .\
**DELETE** /media/persons/delete/{id} - удаление персоны по ID.\
**GET** /media/persons/{id} - получение персоны по ID.\
**POST** /media/persons - получение персон по фильтру.

**POST** /media/trailers/upload - загрузка видео на сервер.\
**GET** /media/trailers/download/{id} - скачивание видео по ID.\
**DELETE** /media/trailers/delete/{id} - удаление видео по ID.

### *<u>AuthService</u>*
**POST** /users/new - создание нового пользователя.\
**POST** /users/recover-password - восстановление пароля.\
**GET** /users/{id} - получение пользователя по ID.\
**GET** /users - получение всех пользователей по фильтру.
**POST** /auth - аутентификация & авторизация пользователя.\
**POST** /auth/refresh-token - обновление токена.\

**POST** /users/rights/grant - предоставление пользователю прав модератора (**только для админа**).\
**POST** /users/rights/revoke - отзыв прав модератора (**только для админа**).

### *<u>UserActivitiesService</u>*
**POST** /user-activities/{userId}/subscriptions/create-or-update - cоздание/обновление подписки пользователя.\
**DELETE** /user-activities/{userId}/subscriptions/clear - удаление подписки пользователя.\
**POST** /user-activities/subscriptions/users - получить всех пользователей, у которых подписка удовлетворяет фильтру.

**POST** /user-activities/reviews/new - создание новой рецензии на фильм.\
**DELETE** /user-activities/reviews/delete/{id} - удаление рецензии по ID.\
**POST** /user-activities/reviews/like - поставить лайк/дизлайк на рецензию.

**POST** /user-activities/catalogs/create-custom-catalog - создание кастомного каталога.\
**POST** /user-activities/catalogs/{catalogId}/add-movie - добавить фильм в кастомный каталог.\
**DELETE** /user-activities/catalogs/{catalogId}/delete-movie - удаление фильма из кастомного каталога.\
**DELETE** /user-activities/catalogs/clear/{id} - очищение каталога.\
**DELETE** /user-activities/catalogs/delete/{id} - удаление каталога.

### *<u>NotificationsService</u>*
**POST** notifications/send - рассылка сообщений группе пользователей по фильтру (**только для админа**).

Предполагается два вида уведомлений:
1. Уведомление пользователя о том, что его рецензия понравилась другому пользователю (он поставил лайк).
2. Уведомление пользователя о том, что вышел новый фильм/сериал из его подписки (подписка - набор заданных пользователем
 параметров - жанр, актер, продюсер и т.д., которые учитываются при выходе нового фильма/сериала).

<img width="906" height="791" alt="image" src="https://github.com/user-attachments/assets/aa67f482-5de6-46f3-837e-1ec92df47013" />

Тип персоны: ["Актер", "Сценарист", "Продюсер", "Режиссёр", "Композитор", "Оператор", "Монтажёр"]\
Жанр: ["Боевик", "Военный", "Детектив", "Детский", "Документальный", "Драма", "Исторический", "Комедия", "Криминал", "Мелодрама", "Мультфильм", "Мюзикл", "Приключения", "Семейный", "Спорт", "Триллер", "Ужасы", "Фантастика", "Фэнтези"]