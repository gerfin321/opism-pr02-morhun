# Практична робота № 2

**Дисципліна:** Основи побудови інформаційних систем та мереж (ОК-13)

**Тема:** Структура повідомлень прикладного протоколу HTTP. Формування запиту вручну

| Поле | Значення |
|---|---|
| Студент (прізвище, ім’я, по батькові) | Моргун Андрій Семенович |
| Група | ІПЗ_2.01 |
| Номер варіанта | 21 |
| Індивідуальний домен | `openssl.org` |
| «Чужий» домен для завдання A.3.1 | `fsf.org` (№ 1, за правилом 21 − 20) |
| Середовище виконання | Windows, Python TCP/SSL і curl |
| Дата виконання | 22.12.2026 |

---

## Частина A. Збір експериментальних даних

Запити A.1–A.4 сформовано вручну як HTTP-рядки, а доставлення й запис відповідей виконано засобами Python `socket`. У прикладах команд нижче `request()` складає повідомлення, а `run_http()` надсилає його і зчитує відповідь. Кінець рядка — CRLF.

### Завдання A.1. Формування запиту вручну

**Команда:**

```python
run_http("p2a1", "34.49.79.89", request("openssl.org"))
```

**Набраний запит:**

```text
GET / HTTP/1.1
Host: openssl.org
Connection: close

```

**Відповідь:**

```text
HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8
Connection: close

```

---

### Завдання A.2. Запит без поля `Host` у версії 1.1

**Команда:**

```python
run_http("p2a2", "34.49.79.89", request())
```

**Вивід:**

```text
Запит:
GET / HTTP/1.1
Connection: close

Відповідь:
HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://www.openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8
Connection: close

```

---

### Завдання A.3. Вплив поля `Host` на відповідь сервера

#### A.3.1. Чуже доменне ім’я в полі `Host`

Для варіанта № 21 застосовано зсув −20 за бланком. Домен варіанта № 1 — `fsf.org`. Під час повторної перевірки 22.12.2026 о 10:08 (+03:00) на той самий вузол `34.49.79.89:80` надіслано контрольний запит із `Host: openssl.org` і запит із `Host: fsf.org`. Контроль повернув `301` і `Location: https://openssl.org:443/`. Запит із `fsf.org` виконано засобами Codex під час перевірки звіту.

**Команда:**

```python
with create_connection(("34.49.79.89", 80), timeout=12) as conn:
    conn.sendall(b"GET / HTTP/1.1\r\nHost: fsf.org\r\nConnection: close\r\n\r\n")
```

**Вивід:**

```text
Запит:
GET / HTTP/1.1
Host: fsf.org
Connection: close

Відповідь:
HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://www.openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 07:08:51 GMT
Content-Type: text/html; charset=UTF-8
Connection: close

```

#### A.3.2. Неіснуюче ім’я в полі `Host`

**Команда:**

```python
run_http("p2a32", "34.49.79.89", request("opism-pr02.invalid"))
```

**Вивід:**

```text
Запит:
GET / HTTP/1.1
Host: opism-pr02.invalid
Connection: close

Відповідь:
HTTP/1.1 301 Moved Permanently
Cache-Control: private
Location: https://www.openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8
Connection: close

```

#### A.3.3. Запит без поля `Host` у версії 1.0

**Команда:**

```python
run_http("p2a33", "34.49.79.89", request(protocol="1.0", close=False))
```

**Вивід:**

```text
Запит:
GET / HTTP/1.0

Відповідь:
HTTP/1.0 301 Moved Permanently
Cache-Control: private
Location: https://www.openssl.org:443/
Content-Length: 0
Date: Tue, 22 Dec 2026 01:44:27 GMT
Content-Type: text/html; charset=UTF-8

```

Зведення результатів наведено в **Додатку Д**.

---

### Завдання A.4. Два запити в одному з’єднанні

**Команда:**

```python
run_http("p2a4", "34.49.79.89",
    request("openssl.org", path="/opism-pr02-12345", close=False)
    + request("openssl.org"))
```

**Вивід:**

```text
Запит:
GET /opism-pr02-12345 HTTP/1.1
Host: openssl.org

GET / HTTP/1.1
Host: openssl.org
Connection: close

Відповідь:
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

**Кількість отриманих відповідей:** 2.

**Коди стану отриманих відповідей:** `301`, `301`.

---

### Завдання A.5. Запит за допомогою клієнтської програми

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

---

### Завдання A.6. Запит через захищене з’єднання

**Ресурс, на якому виконано завдання:** власний домен `openssl.org`.

**Команда:**

```python
run_http("p2a6", "openssl.org", request("openssl.org"), tls_host="openssl.org")
```

**Набраний запит:**

```text
GET / HTTP/1.1
Host: openssl.org
Connection: close

```

**Вивід:**

```text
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

<!DOCTYPE html>
<html lang="en">
  <head>
	<meta name="generator" content="Hugo 0.145.0">
    <title>
      
        OpenSSL
      
    </title>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    
  
    
    
      
        
          <link rel="stylesheet" href="/css/main.abe249895d3af7f37653d265973a575e7fbd4ad64b517d07ffdc2b164fe3f42d.css" integrity="sha256-q&#43;JJiV069/N2U9JllzpXXn&#43;9StZLUX0H/9wrFk/j9C0=" crossorigin="anonymous" />
        
      
    
  





  
    
      <link rel="stylesheet" href="/css/fontawesome.min.80a5cf80e4ba6d1ff172b4995ad5ce996071022227860700308ed797fbd150ad.css" integrity="sha256-gKXPgOS6bR/xcrSZWtXOmWBxAiInhgcAMI7Xl/vRUK0=" crossorigin="anonymous" />
    
  



  
    
      <link rel="stylesheet" href="/css/brands.9c662012d93fb448c96f67697bbee60ae06d6552398ca9487dcc79df4a032eb3.css" integrity="sha256-nGYgEtk/tEjJb2dpe77mCuBtZVI5jKlIfcx530oDLrM=" crossorigin="anonymous" />
    
  



  
    
      <link rel="stylesheet" href="/css/solid.40e9c76835b2f8346bf5a2dda24f8a0ec0624a4a2232ad15dad086f44a672772.css" integrity="sha256-QOnHaDWy&#43;DRr9aLdok&#43;KDsBiSkoiMq0V2tCG9EpnJ3I=" crossorigin="anonymous" />
    
  

<link rel="alternate" type="application/rss+xml" href="https://openssl.org/index.xml" title="OpenSSL">
  </head>
  <body class="flex flex-col min-h-screen">
    <nav class="bg-white top-0 z-50">
  <div class="container mx-auto px-4">
    
    <div class="flex px-8 h-24 items-center justify-end">

      
      <ul class="flex items-center space-x-4">
        
        
          
            
            
              <li>
                <a href="/faq/" class="inline-block py-2 px-3 text-lg hover:underline hover:decoration-dotted hover:underline-offset-4">
                  FAQ
                </a>
              </li>
            
          
        
          
            
            
              <li>
                <a href="/about/" class="inline-block py-2 px-3 text-lg hover:underline hover:decoration-dotted hover:underline-offset-4">
                  About
                </a>
              </li>
            
          
        
      </ul>
    </div>
  </div>
</nav>


    <main class="flex-1 flex max-md:flex-col py-10 justify-center container px-4 mx-auto">
      <div class="px-8 ">
        
  <section>
  <div class="container mx-auto px-4">
    <div class="w-3/5 mx-auto rounded-full flex flex-col items-center justify-center text-center relative mb-24">
      <p class="text-4xl font-light text-[#003d48] mb-8">
        MISSION
      </p>
      <p class="text-3xl font-bold italic mb-4">
        &ldquo;We believe everyone should have access to security and privacy tools,
whoever they are, wherever they are or whatever their personal beliefs
are, as a fundamental human right.&rdquo;
      </p>
        <a href="https://openssl-mission.org/" class="text-sm uppercase underline ml-auto">
          Discover Our Mission
        </a>
    </div>

    <div class="mt-10 grid grid-cols-1 sm:grid-cols-3 gap-12">
        <section>
          <div class="bg-white drop-shadow-[0_0px_10px_rgba(0,0,0,0.25)] rounded-lg p-6 text-center transition-all duration-300 hover:bg-[linear-gradient(180deg,_#fff_0%,_#fff_35%,_rgba(215,224,227,0.5)_100%)]">
              <a href="https://openssl-library.org/" class="block mb-4">
                <img class="w-full h-auto object-cover" src="/images/openssl_logo_library_393_265.png" alt="OpenSSL Library" />
              </a>
              <p class="text-3xl font-bold mb-2">OpenSSL Library</p>
              <p>
                <a href="https://openssl-library.org/" class="text-sm uppercase relative z-10">
                  Learn more
                </a>
              </p>
          </div>
        </section>
        <section>
          <div class="bg-white drop-shadow-[0_0px_10px_rgba(0,0,0,0.25)] rounded-lg p-6 text-center transition-all duration-300 hover:bg-[linear-gradient(180deg,_#fff_0%,_#fff_35%,_rgba(215,224,227,0.5)_100%)]">
              <a href="https://www.bouncycastle.org/" class="block mb-4">
                <img class="w-full h-auto object-cover" src="/images/bouncy_castle.png" alt="Bouncy Castle" />
              </a>
              <p class="text-3xl font-bold mb-2">Bouncy Castle</p>
              <p>
                <a href="https://www.bouncycastle.org/" class="text-sm uppercase relative z-10">
                  Learn more
                </a>
              </p>
          </div>
        </section>
        <section>
          <div class="bg-white drop-shadow-[0_0px_10px_rgba(0,0,0,0.25)] rounded-lg p-6 text-center transition-all duration-300 hover:bg-[linear-gradient(180deg,_#fff_0%,_#fff_35%,_rgba(215,224,227,0.5)_100%)]">
              <a href="https://cryptlib.com/" class="block mb-4">
                <img class="w-full h-auto object-cover" src="/images/cryptlib_logo_393_265.png" alt="Cryptlib" />
              </a>
              <p class="text-3xl font-bold mb-2">Cryptlib</p>
              <p>
                <a href="https://cryptlib.com/" class="text-sm uppercase relative z-10">
                  Learn more
                </a>
              </p>
          </div>
        </section>
    </div>
  </div>
</section>

  


      </div>
    </main>

    <footer class="bg-neutral-100 text-lg text-neutral-400 pt-2 pb-8">
  <div class="container px-4 mx-auto flex flex-col gap-4 items-center">
    <ul class="icons">
    </ul>

    <ul class="text-center font-light flex flex-wrap max-sm:gap-2 max-sm:flex-col *:px-4.5 sm:divide-x-1 divide-neutral-300">
          <li><a href="https://openssl.org">OpenSSL.org</a></li>
          <li><a href="https://openssl-library.org">Library</a></li>
          <li><a href="https://openssl-mission.org">Mission</a></li>
          <li><a href="https://openssl-communities.org">Communities</a></li>
          <li><a href="https://openssl-corporation.org">Corporation</a></li>
          <li><a href="https://openssl.foundation">Foundation</a></li>
          <li><a href="https://openssl-projects.org">Projects</a></li>
          <li><a href="https://openssl-conference.org">Conference</a></li>
    </ul>

    <div class="py-2 font-light">
      © 2026 OpenSSL. All rights reserved
    </div>
  </div>
</footer>


    




  </body>
</html>
```

---

## Частина B. Розбір полів заголовка

Розбирається відповідь із завдання A.1.

**Загальна кількість полів заголовка у відповіді:** 6.

| № | Поле заголовка | Значення | Призначення (власне формулювання) | Походження: сервер / проміжний вузол / не визначено | Обґрунтування |
| --- | --- | --- | --- | --- | --- |
| 1 | `Cache-Control` | `private` | Дозволяє зберігати відповідь у приватному кеші | Не визначено | правило може задати сервер або проміжний вузол |
| 2 | `Location` | `https://openssl.org:443/` | Адреса перенаправлення | Не визначено | видимий лише результат правила |
| 3 | `Content-Length` | `0` | Довжина тіла в байтах | Не визначено | тіло міг сформувати сервер або проміжний вузол |
| 4 | `Date` | `Tue, 22 Dec 2026 01:44:27 GMT` | Час формування відповіді | Не визначено | немає ознаки конкретного вузла |
| 5 | `Content-Type` | `text/html; charset=UTF-8` | Тип даних і кодування | Не визначено | у відповіді тіло порожнє |
| 6 | `Connection` | `close` | Закриття з’єднання після відповіді | Не визначено | Поле діє в межах поточного TCP-з’єднання. З цього заголовка не встановлено, який вузол його додав. |

---

## Частина D. Висновки

**D.1.** Порт 80 відповів `301 Moved Permanently` на всі п’ять варіантів запиту з таблиці Д. Особливість досліду в тому, що навіть без `Host` у HTTP/1.1 надійшов статус 301. У цьому випадку заголовок `Location` містив адресу з `www`. Водночас неіснуюче ім’я у `Host` дало ту саму адресу перенаправлення, що й правильне ім’я. За двох запитів на одному з’єднанні в `Location` першої відповіді зберігся шлях `/opism-pr02-12345`, а друга вказувала на корінь. З цих двох статусів видно, що на порту 80 відбулося перенаправлення для обох шляхів. Після переходу до TLS на порту 443 запит кореня повернув 200 і тіло HTML.

**D.2.** Найважче визначити джерело `Cache-Control: private`. Воно може походити з налаштувань вузла, який сформував перенаправлення, або бути заданим на проміжному вузлі. У відповіді A.1 немає `Via` чи іншого явного ідентифікатора такого вузла. У захищеній відповіді A.6 заголовок `via: 1.1 google` уже прямо вказує на проміжний перехід саме для цієї проби.

**D.3.** Залишилося з’ясувати, чи однакове правило підстановки імені з `www` діє на інших IP-адресах цього сервісу.

---

## Контрольні питання

1. Порожній рядок `CRLF CRLF` позначає кінець секції заголовків. Після нього вузол може обробити повний запит.
2. У всіх п’яти пробах отримано `301 Moved Permanently`. Коли `Host` дорівнює `openssl.org` або `opism-pr02.invalid`, відповідь має `Location: https://openssl.org:443/`. Для `Host: fsf.org` та без `Host` у HTTP/1.1 і HTTP/1.0 надійшло `Location: https://www.openssl.org:443/`. `Host` задає ім’я для вибору віртуального сайту або правила відповіді. Для HTTP/1.1 без `Host` стандарт вимагає `400`, хоча в цьому досліді вузол відповів `301`. [RFC 9112, § 3.2](https://www.rfc-editor.org/rfc/rfc9112.html#section-3.2)
3. Два статуси 301. Перший `Location` зберіг шлях `/opism-pr02-12345`, другий — `/`. Статус однаковий, а `Location` залежить від шляху: вузол на порту 80 перенаправляє запит на HTTPS, зберігаючи шлях. Клієнт може повторно використовувати TCP-з’єднання для кількох ресурсів, доки воно відкрите.
4. curl додав `User-Agent: curl/8.14.1` для ідентифікації клієнта та `Accept: */*` для прийняття довільного типу відповіді.
5. У A.1 за наявними заголовками участь проміжного вузла встановити не вдалося. У A.6 її ознакою є `via: 1.1 google`.
6. Три рядки наведено в Додатку В.

---

## Додаток В. Відповіді на питання 6

| № | Рядок виводу | Джерело (номер завдання) |
| --- | --- | --- |
| 1 | `Cache-Control: private` | A.1 |
| 2 | `x-goog-storage-class: STANDARD` | A.6 |
| 3 | `x-goog-stored-content-encoding: identity` | A.6 |

---

## Додаток Д. Зведення результатів завдання A.3

**Вузол, з яким установлювалося з’єднання в усіх пробах:** `34.49.79.89:80`.

| Проба | Значення поля Host | Версія HTTP | Код стану | Обсяг тіла відповіді, Б | Location | Збігається з A.1 (так / ні) |
| --- | --- | --- | --- | --- | --- | --- |
| A.1 (вихідна) | openssl.org | 1.1 | 301 | 0 | https://openssl.org:443/ | — |
| A.2 | поле відсутнє | 1.1 | 301 | 0 | https://www.openssl.org:443/ | Ні |
| A.3.1 | fsf.org | 1.1 | 301 | 0 | https://www.openssl.org:443/ | Ні |
| A.3.2 | opism-pr02.invalid | 1.1 | 301 | 0 | https://openssl.org:443/ | Так |
| A.3.3 | поле відсутнє | 1.0 | 301 | 0 | https://www.openssl.org:443/ | Ні |

**Висновок за таблицею:** змінювалися значення або наявність `Host` і версія HTTP. Статус та обсяг тіла були однакові, адреса перенаправлення залежала від проби.

---

## Декларування використання технологій штучного інтелекту

**Установлений рівень:** Р3 - ШІ як співвиконавець.

**Чи використовувалися технології ШІ під час виконання роботи:** так.

| Система | Версія або модель | Період використання |
| --- | --- | --- |
| GPT | 6.2sol | 21.12.2026 |

### Промпти

| № | Розділ роботи | Текст промпта |
| --- | --- | --- |
| 1 | Пояснення | Объясни мне что делать, используя приложенный контент |
| 2 | Підготовка Markdown | Используя приложенный контент, собери .md |

### Дії з отриманим результатом

| № промпта | Що перевірено | Що змінено | Що відхилено і чому |
| --- | --- | --- | --- |
| 1 | - | - | - |
| 2 | — | Markdown, заголовки й таблиці | — |
