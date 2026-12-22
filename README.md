# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж

**Тема:** Формування HTTP-запиту

| Поле | Значення |
|---|---|
| Студент | Моргун Андрій Семенович |
| Група | ІПЗ_2.01 |
| Номер варіанта | 21 |
| Домен варіанта | `openssl.org` |
| Середовище виконання | Windows, Python TCP/SSL і curl |
| З’єднання A.1–A.4 | `34.49.79.89:80` |
| Дата виконання | 22.12.2026 |

Для A.3.1 узято `kpi.ua` (№ 6, за правилом −15 із методички).

## Частина A. Запити та відповіді

У A.1–A.4 надіслано складені вручну рядки через `socket.create_connection()` і `sendall()`. Кожен рядок завершувався CRLF, заголовки — порожнім рядком.

### A.1. GET із Host

```text
GET / HTTP/1.1
Host: openssl.org
Connection: close

HTTP/1.1 301 Moved Permanently

Cache-Control: private

Location: https://openssl.org:443/

Content-Length: 0

Date: Tue, 22 Dec 2026 01:44:27 GMT

Content-Type: text/html; charset=UTF-8

Connection: close
```

### A.2. HTTP/1.1 без Host

```text
GET / HTTP/1.1
Connection: close

HTTP/1.1 301 Moved Permanently

Cache-Control: private

Location: https://www.openssl.org:443/

Content-Length: 0

Date: Tue, 22 Dec 2026 01:44:27 GMT

Content-Type: text/html; charset=UTF-8

Connection: close
```

### A.3.1. Host kpi.ua

```text
GET / HTTP/1.1
Host: kpi.ua
Connection: close

HTTP/1.1 301 Moved Permanently

Cache-Control: private

Location: https://www.openssl.org:443/

Content-Length: 0

Date: Tue, 22 Dec 2026 01:44:27 GMT

Content-Type: text/html; charset=UTF-8

Connection: close
```

### A.3.2. Host opism-pr02.invalid

```text
GET / HTTP/1.1
Host: opism-pr02.invalid
Connection: close

HTTP/1.1 301 Moved Permanently

Cache-Control: private

Location: https://www.openssl.org:443/

Content-Length: 0

Date: Tue, 22 Dec 2026 01:44:27 GMT

Content-Type: text/html; charset=UTF-8

Connection: close
```

### A.3.3. HTTP/1.0 без Host

```text
GET / HTTP/1.0

HTTP/1.0 301 Moved Permanently

Cache-Control: private

Location: https://www.openssl.org:443/

Content-Length: 0

Date: Tue, 22 Dec 2026 01:44:27 GMT

Content-Type: text/html; charset=UTF-8
```

### A.4. Два запити в одному TCP-з’єднанні

```text
GET /opism-pr02-12345 HTTP/1.1
Host: openssl.org

GET / HTTP/1.1
Host: openssl.org
Connection: close

HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://openssl.org:443/opism-pr02-12345
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8

HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8
Connection: close
```

### A.5. Запит через curl

**Команда:**

```powershell
curl.exe -v -sS --max-time 18 --http1.1 -o work/p2a5.body http://openssl.org/
```

**Вивід:**

```text
* Host openssl.org:80 was resolved.
* IPv6: (none)
* IPv4: 34.49.79.89
*   Trying 34.49.79.89:80...
* Connected to openssl.org (34.49.79.89) port 80
* using HTTP/1.x
> GET / HTTP/1.1
> Host: openssl.org
> User-Agent: curl/8.14.1
> Accept: */*
> 
* Request completely sent off
< HTTP/1.1 301 Moved Permanently
< Cache-Control: private
< Location: https://openssl.org:443/
< Content-Length: 0
< Date: Tue, 22 Dec 2026 01:44:27 GMT
< Content-Type: text/html; charset=UTF-8
< 
* Connection #0 to host openssl.org left intact
```

### A.6. Той самий GET через TLS на openssl.org:443

```text
GET / HTTP/1.1
Host: openssl.org
Connection: close

HTTP/1.1 200 OK

x-guploader-uploadid: AEM5jnGC1krJTsDRVAc1T9zHmPAdR5x8L-kQ_8AVt2cd12xZvzZqcDK3wY2e4eQ_LQxU_PIBD8SKxRw

x-goog-generation: 1793604717935472

x-goog-metageneration: 4

x-goog-stored-content-encoding: identity

x-goog-stored-content-length: 6312

x-goog-meta-goog-reserved-file-mtime: 1796952981

x-goog-hash: crc32c=6P81ww==

x-goog-hash: md5=Q9KC+Z6VIHyo/ryS+oxNtA==

x-goog-storage-class: STANDARD

accept-ranges: bytes

Content-Length: 6312

server: UploadServer

via: 1.1 google

date: Tue, 22 Dec 2026 01:44:28 GMT

Last-Modified: Mon, 02 Nov 2026 07:31:58 GMT

ETag: "43d282f99e95207ca8febc92fa8c4db4"

Content-Type: text/html

Age: 0

Cache-Control: public,no-cache

X-Content-Type-Options: nosniff

X-Frame-Options: SAMEORIGIN

X-XSS-Protection: 1; mode=block

Referrer-Policy: strict-origin-when-cross-origin

Strict-Transport-Security: max-age=31536000; includeSubDomains; preload

Alt-Svc: h3=":443"; ma=2592000

Connection: close

[Тіло відповіді — 6312 байтів HTML]
```


A.4 повернуло **дві** відповіді, обидві `301`. A.6 виконано на власному домені через `ssl.create_default_context().wrap_socket()` з перевіркою сертифіката та іменем `openssl.org`. Отримано `200 OK`.

## Частина B. Заголовки відповіді A.1

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження | Обґрунтування |
| --- | --- | --- | --- | --- | --- |
| 1 | `Cache-Control` | `private` | Дозволяє зберігати відповідь у приватному кеші | Не визначено | правило може задати сервер або проміжний вузол |
| 2 | `Location` | `https://openssl.org:443/` | Адреса перенаправлення | Не визначено | видимий лише результат правила |
| 3 | `Content-Length` | `0` | Довжина тіла в байтах | Не визначено | тіло міг сформувати сервер або проміжний вузол |
| 4 | `Date` | `Tue, 22 Dec 2026 01:44:27 GMT` | Час формування відповіді | Не визначено | немає ознаки конкретного вузла |
| 5 | `Content-Type` | `text/html; charset=UTF-8` | Тип даних і кодування | Не визначено | у відповіді тіло порожнє |
| 6 | `Connection` | `close` | Закриття з’єднання після відповіді | Вузол поточного TCP-з’єднання | поле діє на один перехід |

Разом шість полів.

## Висновки

**D.1.** Порт 80 відповів `301 Moved Permanently` на всі п’ять варіантів запиту з таблиці Д. Особливість досліду в тому, що навіть без `Host` у HTTP/1.1 надійшов статус 301. У цьому випадку заголовок `Location` містив адресу з `www`. Водночас неіснуюче ім’я у `Host` дало ту саму адресу перенаправлення, що й правильне ім’я. За двох запитів на одному з’єднанні в `Location` першої відповіді зберігся шлях `/opism-pr02-12345`, а друга вказувала на корінь. З цих двох статусів видно, що на порту 80 відбулося перенаправлення для обох шляхів. Після переходу до TLS на порту 443 запит кореня повернув 200 і тіло HTML.

**D.2.** Найважче визначити джерело `Cache-Control: private`. Воно може походити з налаштувань вузла, який сформував перенаправлення, або бути заданим на проміжному вузлі. У відповіді A.1 немає `Via` чи іншого явного ідентифікатора такого вузла. У захищеній відповіді A.6 заголовок `via: 1.1 google` уже прямо вказує на проміжний перехід саме для цієї проби.

**D.3.** Залишилося з’ясувати, чи однакове правило підстановки імені з `www` діє на інших IP-адресах цього сервісу.

## Контрольні питання

1. Порожній рядок `CRLF CRLF` позначає кінець секції заголовків. Після нього вузол може обробити повний запит.
2. Усі проби повернули 301. `Host` задає ім’я вузла для вибору віртуального сайту або правила відповіді. Різницю в `Location` видно в таблиці Д. Для HTTP/1.1 без `Host` стандарт передбачає 400. [RFC 9112, § 3.2](https://www.rfc-editor.org/rfc/rfc9112.html#section-3.2)
3. Два статуси 301. Перший `Location` зберіг шлях `/opism-pr02-12345`, другий — `/`. Клієнт може повторно використовувати TCP-з’єднання для кількох ресурсів, доки воно відкрите.
4. curl додав `User-Agent: curl/8.14.1` для ідентифікації клієнта та `Accept: */*` для прийняття довільного типу відповіді.
5. У A.1 відсутні явні ознаки проміжного вузла. У A.6 ознакою є `via: 1.1 google`.
6. Див. таблицю нижче.

### Додаток В. Відповіді на питання 6

| № | Рядок виводу | Джерело (номер завдання) |
| --- | --- | --- |
| 1 | `Cache-Control: private` | A.1 |
| 2 | `x-goog-storage-class: STANDARD` | A.6 |
| 3 | `x-goog-stored-content-encoding: identity` | A.6 |

## Додаток Д. Порівняння проб

| Проба | Значення поля Host | Версія HTTP | Код стану | Обсяг тіла відповіді, Б | Location | Збігається з A.1 (так / ні) |
| --- | --- | --- | --- | --- | --- | --- |
| A.1 | openssl.org | 1.1 | 301 | 0 | https://openssl.org:443/ | — |
| A.2 | — | 1.1 | 301 | 0 | https://www.openssl.org:443/ | Ні |
| A.3.1 | kpi.ua | 1.1 | 301 | 0 | https://www.openssl.org:443/ | Ні |
| A.3.2 | opism-pr02.invalid | 1.1 | 301 | 0 | https://openssl.org:443/ | Так |
| A.3.3 | — | 1.0 | 301 | 0 | https://www.openssl.org:443/ | Ні |

Змінювалися значення або наявність `Host` і версія HTTP. Статус та обсяг тіла були однакові, адреса перенаправлення залежала від проби.

## Використання штучного інтелекту

| № | Інструмент (назва, версія) | Етап роботи | Дослівний текст запиту (промпту) | Як використано результат |
| --- | --- | --- | --- | --- |
| 1 | GPT 6.2 | Оформлення звіту | Используя приложенный контент, собери .md | Оформлення матеріалів у Markdown |
