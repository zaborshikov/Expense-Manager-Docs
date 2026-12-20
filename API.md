# REST API Expense Manager

Примеры рассчитаны на локальный запуск по адресу `http://127.0.0.1:8080`. Фронтенд обращается к `/api` на том же хосте. Для JSON-запросов используйте `Content-Type: application/json`. [Инструкция запуска](INSTALLATION.md)

## Доступность и сессия

| Метод и путь | Доступ | Успешный ответ |
| --- | --- | --- |
| `GET /health` | Публичный | `200`, `{"status":"ok"}`. |
| `POST /api/auth/register` | Публичный | `201`, объект пользователя и cookie сессии. |
| `POST /api/auth/login` | Публичный | `200`, объект пользователя и cookie сессии. |
| `GET /api/auth/me` | Сессия | `200`, объект текущего пользователя. |
| `POST /api/auth/logout` | Публичный | `204`, текущая сессия отозвана при наличии. |

Тело регистрации содержит `name`, `email` и `password`. Имя после удаления пробелов с краёв должно содержать от 1 до 80 символов. Почта нормализуется до нижнего регистра. Минимальная длина пароля — 12 символов, максимальный размер — 72 байта. Для входа передайте `email` и `password`.

Регистрация, вход и `/api/auth/me` возвращают объект следующего вида.

```json
{"id":1,"name":"Анна","email":"anna@example.test"}
```

Регистрация и вход устанавливают cookie `expense_session` на 7 дней с `HttpOnly`, `SameSite=Lax` и путём `/api`. При запуске за HTTPS с `SESSION_COOKIE_SECURE=true` добавляется `Secure`. После выхода сервер удаляет сессию и сбрасывает cookie. Владелец операций определяется по сессии. Если клиент передаёт `X-Expense-Profile`, сервер проверяет его совпадение с ID профиля в сессии.

## Личные API-токены

На компьютере войдите в приложение и откройте **API-токены**. При создании выберите права `read` или `read_write` и сохраните значение, которое показывается один раз. Токен действует 30 дней и может быть отозван.

| Метод и путь | Доступ | Ответ |
| --- | --- | --- |
| `GET /api/auth/tokens` | Сессионная cookie | Список выданных токенов без их значений. |
| `POST /api/auth/tokens` | Сессионная cookie | `201`, метаданные и значение `token`. |
| `DELETE /api/auth/tokens/{id}` | Сессионная cookie | `204`, токен отозван. |

Тело создания имеет вид `{"name":"Мой скрипт","scope":"read_write"}`. По умолчанию устанавливается `read`. Передавайте токен в `Authorization: Bearer <токен>`. `read` разрешает GET и HEAD, `read_write` также разрешает изменение финансовых данных. Маршруты управления токенами и `/api/auth/me` принимают сессию.

## Операции и отчёты веб-интерфейса

Маршруты раздела принимают сессионную cookie или личный Bearer-токен. Для записи нужен токен с правом `read_write`. Суммы указаны в копейках, валюта — `RUB`.

| Метод и путь | Параметры | Успешный ответ |
| --- | --- | --- |
| `GET /api/ui/transactions` | `date_from`, `date_to`, `category`, `wallet_id`, `sort` | `200`, объект с массивом `items` и количеством `count`. |
| `POST /api/ui/transactions` | JSON с полями `category`, `type`, `date`, `amount_minor` и необязательным `wallet_id` | `201`, созданная операция. |
| `PATCH /api/ui/transactions/{id}/category` | JSON `{"category":"transport"}` | `204`, категория изменена. |
| `POST /api/ui/transactions/import` | CSV в теле, `Content-Type: text/csv; charset=utf-8` | `201`, `{"count":1}`. |
| `DELETE /api/ui/transactions/{id}` | ID операции в пути | `204`. |
| `GET /api/ui/balance` | — | `200`, `income_minor`, `expense_minor` и `balance_minor` за всё время. |
| `GET /api/ui/summary` | `date_from`, `date_to` | `200`, массив `items` с полями `type`, `category`, `amount_minor`. |

Границы периода задаются в формате `YYYY-MM-DD` и включаются в выборку. В `category` указывается код категории, например `groceries`. Порядок по умолчанию — от новых операций к старым. Значение `sort=asc` меняет порядок на обратный. При совпадении дат используется ID. Сводка учитывает все категории выбранного периода. `wallet_id` ограничивает реестр выбранным счётом. Категорию операции можно изменить на категорию того же типа.

Пример тела запроса на создание.

```json
{"category":"groceries","type":"expense","date":"2025-12-01","amount_minor":45050}
```

`45050` означает 450,50 ₽. Допустимы суммы от 1 до 1 000 000 000 копеек, типы `income` и `expense`. Используйте текущую дату по Москве или более раннюю. Категория должна соответствовать типу. В ответе UI API поле `id` — строка, а дата возвращается в поле `date`.

Примеры запросов с фильтрацией по периоду.

```text
GET /api/ui/transactions?date_from=2025-12-01&date_to=2025-12-31&category=groceries&sort=asc
GET /api/ui/summary?date_from=2025-12-01&date_to=2025-12-31
```

## Профиль, справочники и общий API операций

| Метод и путь | Ответ и поведение |
| --- | --- |
| `GET /api/profiles`, `GET /api/profiles/{id}` | `200`, текущий профиль в массиве либо как один объект. |
| `GET /api/categories`, `GET /api/categories/{id}` | `200`, категории для чтения. |
| `GET /api/currencies`, `GET /api/currencies/{code}` | `200`, валюты для чтения. Код приводится к верхнему регистру. |
| `GET /api/transactions`, `GET /api/transactions/{id}` | `200`, собственные операции во всех доступных валютах. |
| `POST /api/transactions` | `201`, новая операция. `200`, существующая операция при повторе ключа идемпотентности. |
| `DELETE /api/transactions/{id}` | `204`, собственная операция удалена. |

Общий API принимает `category_id`, трёхбуквенный код `currency`, `type`, положительную сумму `amount_minor` и дату `occurred_on` в формате `YYYY-MM-DD`. Необязательные поля — `wallet_id`, `description` и `idempotency_key`. Если счёт не указан, используется «Основной». Сумма выражена в минимальных единицах соответствующей валюты. Повторный запрос с тем же ключом для текущего профиля возвращает уже созданную операцию без повторной записи.

## Счета и переводы

Все маршруты принимают сессионную cookie или Bearer-токен. Для POST требуется право `read_write`.

| Метод и путь | Поведение |
| --- | --- |
| `GET /api/wallets` | Массив счетов с полями `id`, `name`, `balance_minor`, `is_default`. Остаток рассчитан в копейках. |
| `POST /api/wallets` | Создать счёт по `{"name":"Наличные"}`. |
| `GET /api/transfers` | История собственных переводов. |
| `POST /api/transfers` | Создать перевод между своими счетами. |

Пример тела перевода.

```json
{"from_wallet_id":1,"to_wallet_id":2,"amount_minor":150000,"date":"2025-12-01","idempotency_key":"transfer-42"}
```

Дата не может быть будущей. Сумма составляет от 1 до 1 000 000 000 копеек. При повторе с теми же данными и ключом возвращается `200` и существующая запись. Повторное использование ключа с другими данными возвращает `409`. Переводы не входят в отчёты по доходам и расходам.

## Импорт CSV

Маршрут `POST /api/ui/transactions/import` принимает содержимое CSV в UTF-8 с разделителем `;`. Поддерживается до 1000 операций и до 2 МиБ. Заголовок и пример строки.

```text
Дата;Тип;Категория;Счёт;Сумма, ₽
2025-12-01;Расход;Продукты;Основной;450.50
```

Тип — «Доход» или «Расход», категория должна соответствовать типу, счёт должен принадлежать пользователю. Сумма в рублях, дата не позднее сегодняшней по Москве. Ошибка в строке возвращает `400`, поле `row` содержит номер строки. Файл сохраняется целиком или не сохраняется. Повторная загрузка добавит операции повторно.

```bash
curl -fsS -H "Authorization: Bearer $API_TOKEN" -H 'Content-Type: text/csv; charset=utf-8' \
  --data-binary @transactions.csv "$BASE_URL/api/ui/transactions/import"
```

## Ошибки

В случае ошибки сервер возвращает объект с полем `error`, например `{"error":"session_required"}`.

| Код | Значение и примеры |
| --- | --- |
| `400` | Некорректное тело, дата, сумма, категория или ID. Регистрация может вернуть `invalid_name`, `invalid_email`, `invalid_password` или `invalid_request`. |
| `401` | Ошибка входа `invalid_credentials` либо отсутствие действующей сессии `session_required`. |
| `403` | Запрос с другого origin отклонён проверкой `cross_origin_request` или у токена недостаточно прав `insufficient_token_scope`. |
| `404` | Запись отсутствует в области доступа текущего профиля. |
| `409` | Конфликт, например `email_taken` при повторной регистрации. |
| `500` | Внутренняя ошибка приложения или БД. |

## Пример работы с cookie

Запускайте этот пример на локальной или тестовой установке. Он создаёт тестовый аккаунт и одну операцию.

```bash
(
  set -eu
  base=http://127.0.0.1:8080
  cookies=$(mktemp)
  trap 'unlink "$cookies"' EXIT
  email="api-demo-$(date +%s)@example.test"

  curl -fsS -c "$cookies" -H 'Content-Type: application/json' \
    -d "{\"name\":\"Демо\",\"email\":\"$email\",\"password\":\"local-demo-password\"}" \
    "$base/api/auth/register"
  printf '\n'

  curl -fsS -b "$cookies" -H 'Content-Type: application/json' \
    -d '{"category":"groceries","type":"expense","date":"2025-12-01","amount_minor":45050}' \
    "$base/api/ui/transactions"
  printf '\n'

  curl -fsS -b "$cookies" "$base/api/ui/balance"
  printf '\n'

  curl -fsS -b "$cookies" -c "$cookies" -X POST "$base/api/auth/logout"
)
```

Сессии и проверка доступа реализованы в `auth.go`, маршруты UI — в `ui.go`, общий API — в `handlers.go`. [Исходники в development](https://github.com/AndrewMartyshin/Expense-Manager/tree/development)
