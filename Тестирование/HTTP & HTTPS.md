HTTP (Hyper Text Transfer Protocol) и HTTPS (Hyper Text Transfer Protocol Secure) - это протокол передачи данных в интернете. Простыми словами, HTTP - это курьер, который доставляет запросы и ответы между браузером и сервером.

Как это работает?

1. Ты вводишь в браузере адрес сайта, например google.com
2. Браузер отправляет HTTP-запрос на сервер(дай мне эту страницу)
3. Сервер отправляет HTTP-ответ браузеру(вот страница)
4. Браузер получает данные и показывает сайт.

HTTPS - это то же самое, но защищенное, зашифрованное.

![[Pasted image 20250717151248.png]]

## HTTP request structure

```
METHOD /path HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0...
Accept: text/html,application/xhtml+xml
Cookie: session_id=abc123; user_pref=dark_mode

[Request Body - optional]
```

### **Components:**

- **Request Line**: Method (GET/POST/etc.) + URL path + HTTP version
- **Headers**: Metadata like Host, User-Agent, Accept, Authorization
- **Body**: Data sent with POST/PUT requests (form data, JSON, etc.)

## HTTP response structure

```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Length: 1234
Set-Cookie: session_id=xyz789; Path=/; HttpOnly
Cache-Control: max-age=3600

<!DOCTYPE html>
<html>...
```

### **Components**

- Status Line: HTTP version + status code (200, 404, 500, etc.) + reason phrase
- Headers: Content-Type, Content-Length, Set-Cookie, Cache-Control
- Body: The actual content (HTML, JSON, images, etc.)

# Cookies in HTTP Requests and Responses

## **HTTP Request (Client to Server)**

Cookies are sent in the Cookie header:

```
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123; user_pref=dark_mode; cart_items=3
User-Agent: Mozilla/5.0...
```

### Structure

Header name: Cookie
Format: name1=value1; name2=value2; name3=value3
Multiple cookies separated by semicolons and spaces

## **HTTP Response (Server to Client)**

Cookies are sent in the Set-Cookie header:

```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: session_id=xyz789; Path=/; HttpOnly; Secure
Set-Cookie: user_pref=light_mode; Max-Age=3600; Domain=.example.com
Set-Cookie: tracking_id=abc456; Expires=Wed, 21 Oct 2025 07:28:00 GMT

<html>...
```

### Structure

- Header name: Set-Cookie (one header per cookie)
- Format: name=value; attribute1=value1; attribute2=value2
- Common attributes: Path, Domain, Max-Age, Expires, HttpOnly, Secure, SameSite

# Cache in HTTP Requests and Responses

## **HTTP Request (Cache Validation)**

Cache-related headers in requests:

```
GET /image.jpg HTTP/1.1
Host: example.com
If-Modified-Since: Wed, 21 Oct 2024 07:28:00 GMT
If-None-Match: "abc123def456"
Cache-Control: max-age=0
```

Cache Headers:

- If-Modified-Since: Check if resource changed since date
- If-None-Match: Check if ETag matches (resource unchanged)
- Cache-Control: Client cache preferences

## **HTTP Response (Cache Instructions)**

Cache-related headers in responses:

```
HTTP/1.1 200 OK
Content-Type: image/jpeg
Cache-Control: public, max-age=3600
ETag: "abc123def456"
Last-Modified: Wed, 21 Oct 2024 07:28:00 GMT
Expires: Thu, 22 Oct 2024 07:28:00 GMT

[Image binary data]
```

Cache Headers:

- Cache-Control: How and for how long to cache
- ETag: Unique identifier for resource version
- Last-Modified: When resource was last changed
- Expires: Absolute expiration date

## Cache Control Values

### Common Cache-Control directives

- public: Can be cached by any cache
- private: Only cacheable by browser, not proxies
- no-cache: Must revalidate with server before use
- no-store: Must not be cached at all
- max-age=3600: Cache for 3600 seconds
- must-revalidate: Must check with server when stale

### Key Differences

Cookies:

- Stored and managed by the browser automatically
- Sent with every request to matching domain/path
- Used for session management, preferences, tracking

Cache:

- Stored locally to avoid re-downloading resources
- Validated using conditional requests
- Used for performance optimization
- Controlled by server-sent cache headers

