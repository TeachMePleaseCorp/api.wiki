В текущем репозитории описаны ресурсы, составляющие JSON API сайта [TeachMePlease](teachmeplease.ru). Для решения возникших вопросов воспользуйтесь [Issues](https://github.com/TeachMePleaseCorp/api/issues) репозитория или контактными данными, расположенными внизу страницы.

# Версионирование

Версия API указывается с помощью HTTP-заголовка Accept:

```
Accept: application/vnd.teachmeplease-v1+json
```

Если данный заголовок отсутствует, то по умолчанию используется текущая версия &mdash; **v1**.

# Запросы

Все запросы к API выполняются на хост `api.teachmeplease.com` через протокол HTTPS. Формат запросов и ответов &mdash; JSON:

```
$ curl -v -H 'Accept: application/vnd.teachmeplease-v1+json' \
    api.teachmeplease.com/version
*   Trying ::1...
* Connected to api.tmp.com (::1) port 3000 (#0)
> GET /version HTTP/1.1
> Host: api.tmp.com:3000
> User-Agent: curl/7.43.0
> Accept: application/vnd.teachmeplease-v1+json
>
< HTTP/1.1 200 OK
< Content-Type: application/json
< Content-Length: 16
< ETag: W/"67bcb8bad58a7f0d34e78e0825795352"
< Cache-Control: max-age=0, private, must-revalidate
< X-Request-Id: c6986ca6-978b-4f98-8174-8476d5cc0ebd
< X-Runtime: 0.015012
< Connection: keep-alive
< Server: thin
<
* Connection #0 to host api.tmp.com left intact
{"version":"v1"}
```

# Типы данных

Все базовые типы данных, упомянутые в данном документе, соответствуют типам, описанным в формате JSON, за некоторым исключением.

Поля с типом **timestamp** представляют собой *временной штамп* (время и дату) в виде строки в формате [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601). 

Все ресурсы имеют три обязательных поля:

| Поле | Тип | Описание |
|-----:|:---:|----------|
| id | integer | идентификатор ресурса | 
| created_at | timestamp | время создания ресурса |
| updated_at | timestamp | время последнего изменения ресурса |

В дальнейшем при описании типов ресурсов эти поля упоминаться не будут.

## **OrganizationType**

| Поле | Тип | Описание |
|-----:|:---:|----------|
| id | integer | идентификатор |
| name | string | название типа организации |
| individual | bool | доступен для физических лиц? |
| businessman | bool | доступен для индивидульных предпринимателей? |
| entity | bool | доступен для юридических лиц? | 

# Ресурсы

## Тип организации (OrganizationType)

### GET `/organization_types`

Возвращает список всех типов организаций.

#### Параметры запроса

Данный ресурс не принимает дополнительных параметров.

#### Ответа

Ответ на успешный запрос представляет собой массив объектов типа [OrganizationType](#organization_type).