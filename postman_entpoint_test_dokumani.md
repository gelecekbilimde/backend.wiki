# Mevcut postman Entpoint test
# **PUBLİC API TEST# **
# METOD TYPE :POST
## {{API_URL}} /api/v1/auth/login
## rquest body :
`{
"email": "{{EMAIL_ADDRESS}}",
"password": "{{PASSWORD}}"
}
`
**200 Dönüyor :**
## response body:
![image](https://github.com/user-attachments/assets/aa65cf7a-03d7-4c9f-849e-847f88699fc2)
## DATABASE
![image](https://github.com/user-attachments/assets/afccb4af-ab1c-4ae4-9291-a6b205f32194)
![image](https://github.com/user-attachments/assets/dab028d2-3e77-45a0-944c-8e6fc2192c10)
# METOD TYPE :POST
## {{API_URL}} /api/v1/auth/register
rquest body :

`{
"firstname": "Gelecek",
"lastname": "Bilimde",
"email": "api@gelecekbilimde.net",
"password": "G123.456B",
"biography": "API Biography",
"birthDate": "2024-09-05",
"gender": "MALE",
"degree": "BACHELOR"
}`
## 200 Dönüyor : 
## response body :
![image](https://github.com/user-attachments/assets/342269f2-9d47-43a4-963f-ca267d9b563a)
## DATABASE
![image](https://github.com/user-attachments/assets/a7f7f100-4537-4f94-b300-57d8e2769f91)
![image](https://github.com/user-attachments/assets/fddaa831-4b07-499b-bce4-667c7e8dbaa5)
# METOD TYPE :POST
## {{API_URL}} /api/v1/auth/verify
## rquest body :
`{
"verificationId": "06b415ec-d1d5-42b0-b5cf-7eec653adea6a"
}
`
## 500Internal Server Error
## response body :
`{
"time": "2024-10-04T19:49:04.886671576",
"code": "0b4ddc07-5bbe-4891-b1ba-4ed7e1575120",
"isSuccess": false,
"header": "PROCESS ERROR"
}`
### kod çıktısı
![image](https://github.com/user-attachments/assets/0acaea72-dfdc-4503-b296-9c337f2b7946)

# METOD TYPE :POST
## {{API_URL}} /api/v1/auth/refresh
## rquest body :
`{
"refreshToken": "{{REFRESH_TOKEN}}"
}`
### Bearer Token kullanılmiş {{ACCESS_TOKEN}}
## 403 donuyor
## response body : {boş}
## KOD ÇIKTISI :
![image](https://github.com/user-attachments/assets/9962d077-b846-4fc6-b016-1df6facc9625)
## DB:
![image](https://github.com/user-attachments/assets/2980b702-01f9-4550-8ba3-4ba6e6df35c5)
![image](https://github.com/user-attachments/assets/d6e94589-2eaa-4152-9347-6df1656a3ce6)
# METOD TYPE :POST
## {{API_URL}} /api/v1/auth/logout
## rquest body :
`{
"refreshToken": "{{REFRESH_TOKEN}}"
}`
## 403Forbidden
## KOD ÇIKTISI
![image](https://github.com/user-attachments/assets/f400c9ef-39ae-4851-a78a-ec2a56d003a7)
# METOD TYPE :GET
## {{API_URL}} /api/v1/auth/category
## rquest body :
![image](https://github.com/user-attachments/assets/2d9352ba-078c-4320-bd1c-ea00b29ea032)
## 200 Dönüyor :
## DB:
![image](https://github.com/user-attachments/assets/44d3de5c-58d5-47df-98e6-8828d7808afc)
# **POSTMAN NON-PUBLİC API TEST:**
### postmanda non-public apı icindeki pre-rquest kisimdaki json kodunda “test “ yerine content yazdım
`(error, result) => {
pm.environment.set("ACCESS_TOKEN", result.json().content.accessToken)
pm.environment.set("REFRESH_TOKEN", result.json().content.refreshToken)
console.log(result.json())
return
});`
# MOTOD TYPE : GET
## {{API_URL}} /api/v1/admin/post/1
### _{id} olarak 1 girdim_
## rquest body :
`{
"pageSize":1,
"page":10
}`
## response body:
`{
"time": "2024-10-04T21:11:39.119104381",
"code": "13689e38-f20b-44e2-b770-03ba4a8a4f91",
"isSuccess": true
}`
## DATABASE
![image](https://github.com/user-attachments/assets/ca7bc338-5ff9-46a5-b719-9b263504c4e1)
![image](https://github.com/user-attachments/assets/7842e5b3-390f-49a4-a836-393e6a804540)
# MOTOD TYPE : POST
## {{API_URL}} /api/v1/post
## rquest body :
`"header": "Sample Header",
"slug": "sample-header",
"content": "Sample content of the post.",
"category": {
"name": "Sample Category",
"order": 1,
"slug": "sample-category",
"icon": "sample-icon.png",
"parentId": null
},
"lastProcess": "CREATE",
"label": ["label1", "label2"],
"likeCount": 0,
"active": false,
"copyrightControl": false,
"typoControl": false,
"dangerousControl": false,
"medias": []
}`
## response body
### 500Internal Server Error
`{
"time": "2024-10-04T21:23:57.797992346",
"code": "c010bd92-7d61-4510-ae38-5b8873976816",
"isSuccess": false,
"header": "DATABASE ERROR"
}`
## KOD ÇIKTISI :
![image](https://github.com/user-attachments/assets/11b69b0d-1dcb-4387-93b8-f5b4885e5488)
## DATABASE
![image](https://github.com/user-attachments/assets/a4d2a921-5df1-41ff-a3bb-3103f92ae1ed)
![image](https://github.com/user-attachments/assets/6e8339ae-3cdd-415d-893b-260cc4f69856)
## MOTOD TYPE : PUT
## {{API_URL}}/api/v1/post/1/like/toggle
### {id} yerine 1 yazdım
## rquest body : boş
## response body :
`{
"time": "2024-10-04T21:29:14.498206969",
"code": "25596cce-da46-46c9-88b0-238614fa35e3",
"isSuccess": true,
"content": {
"likeCount": 12
}
}`
## 200 donuyor
## DATABASE
![image](https://github.com/user-attachments/assets/9d41d39b-2048-4e5d-9af1-b0a1cc4b9ae5)
# MOTOD TYPE : POST
## {{API_URL}} /api/v1/media
rquest body : boş
## response body :
`{
"time": "2024-10-04T21:58:39.562275911",
"code": "ebef5f07-725e-4e82-8e11-fff7ee2475c3",
"isSuccess": false,
"header": "PROCESS ERROR"
}`
500Internal Server Error
## DATABASE :
![image](https://github.com/user-attachments/assets/6f63a6eb-6a6f-40ed-a6d3-13a26b2291e2)
# MOTOD TYPE : GET
## {{API_URL}}/api/v1/ticket?page=1&pageSize=20
## rquest body : boş
## 200 donüyor
## response body :
`{
"time": "2024-10-04T22:01:55.239568029",
"code": "8cadaf58-b76f-4c89-88d0-2f1a6e09eb53",
"isSuccess": true,
"content": {
"content": [],
"pageNumber": 1,
"pageSize": 0,
"totalPageCount": 0,
"totalElementCount": 0
}
}`
## DATABSE :
![image](https://github.com/user-attachments/assets/aaf15153-e15a-4d2e-9355-c40509f3e1fe)
## HATA MESAJİ(db tarafında):
**`[23514] ERROR: new row for relation "gb_ticket" violates check constraint
"c__gb_ticket__subject" Detail: Failing row contains (, 1, TECHNICAL, acıklama AA,
IN_PROGRESS, gelecekb, 2024-10-04 22:31:11, gelecekb, 2024-10-07 22:31:17).
Details
[row:1]`**
# MOTOD TYPE : PUT
## {{API_URL}}/api/v1/ticket
## rquest body :
`{
"id": 1,
"status": "OPEN"
}`
### 500Internal Server Error
## response body :
`{
"time": "2024-10-04T23:01:46.126594716",
"code": "ee237340-3a65-4b70-b161-9a7352846cd6",
"isSuccess": false,
"header": "PROCESS ERROR"
}`
## HATA MESAJI (ide)
![image](https://github.com/user-attachments/assets/6a6ad94a-5d08-44f6-9a02-2bd271224bfb)
![image](https://github.com/user-attachments/assets/73e86c89-7517-414e-a575-edf9cac7dd09)
## DATABSE :
![image](https://github.com/user-attachments/assets/6d2d0f2f-1d52-4955-8e68-1283aadbdc6e)
## HATA MESAJİ:
**`[23514] ERROR: new row for relation "gb_ticket" violates check constraint
"c__gb_ticket__subject" Detail: Failing row contains (, 1, TECHNICAL, acıklama AA,
IN_PROGRESS, gelecekb, 2024-10-04 22:31:11, gelecekb, 2024-10-07 22:31:17).
Details
[row:1]`**
# MOTOD TYPE : GET
## {{API_URL}}/api/v1/ticket-message?id=1&page=1&pageSize=20
## rquest body : bos
## 200 donuyor
## response body
`{
"time": "2024-10-04T23:05:06.544612546",
"code": "9cf7992d-9a39-44df-ad5b-f6648f1472fa",
"isSuccess": true,
"content": {
"content": [],
"pageNumber": 1,
"pageSize": 0,
"totalPageCount": 0,
"totalElementCount": 0
}
}`
## DATABASE:
![image](https://github.com/user-attachments/assets/dfbb1c5b-114c-4829-a795-6169c22a053c)
# MOTOD TYPE : GET
## {{API_URL}}/api/v1/user/ticket?page=1&pageSize=20
## rquest body : bos
![image](https://github.com/user-attachments/assets/e4b23d24-722c-4c90-bc43-89c1b65777ba)
## 403 DÖNÜYOR
## Response body
`{
"time": "2024-10-04T23:11:11.789764813",
"code": "e80d741c-ff57-4e74-9a01-74a00f89b608",
"isSuccess": false,
"header": "AUTH ERROR"
}`
## error mesajı
![image](https://github.com/user-attachments/assets/b7a358d5-9539-459d-b624-378239061dc5)
# MOTOD TYPE : POST
## {{API_URL}}/api/v1/user/ticket
## rquest body :
`{
"message": "This is a sample ticket message."
}`
## 400Bad Request
## response body
`{
"time": "2024-10-04T23:18:12.14099794",
"code": "869714f7-5893-49a8-a0e8-aaeb1bd7bfcd",
"isSuccess": false,
"header": "VALIDATION ERROR"
}`
## DATABASE
**`[23514] ERROR: new row for relation "gb_ticket" violates check constraint
"c__gb_ticket__subject" Detail: Failing row contains (1, 1, OPEN, AYUU, OPEN, BB, 2024-10-04
23:22:30, XXX, 2024-10-04 23:22:35).`**
# MOTOD TYPE :GET
## {{API_URL}}/api/v1/user/ticket-message?id=1&page=1&pageSize=20
## rquest body :bos
## 403 donuyor
## response body
`{
"time": "2024-10-04T23:34:58.433863311",
"code": "c208bedd-47e1-40d7-a5e7-053d4e000633",
"isSuccess": false,
"header": "AUTH ERROR"
}`
## kod cıktısı
![image](https://github.com/user-attachments/assets/df8e94ca-e182-4878-b631-3b1c4dc0a43a)
## DB
![image](https://github.com/user-attachments/assets/ae47e9f8-a38b-41f9-9502-677bb4c6d551)
# MOTOD TYPE :GET
## {{API_URL}}/api/v1/user/ticket-message
## 400 donuyor
## rquest body
`{
"id": 1,
"message": "This is a sample ticket message.",
"subject": "GENERAL"
}`
## respone body
`{
"time": "2024-10-04T23:39:08.21339552",
"code": "a412500c-0d55-4ae1-b937-a581fe5e5689",
"isSuccess": false,
"header": "VALIDATION ERROR",
"subErrors": [
{
"message": "must be accepted value",
"field": "subject",
"value": "GENERAL",
"type": "TicketSubject"
}
]
}`
## kod çıktısı
`2024-10-04T23:41:55.690+03:00 ERROR 5049 --- [nio-9090-exec-6]
o.g.s.c.e.h.GlobalExceptionHandler
: JSON parse error: Cannot deserialize value of type
`org.gelecekbilimde.scienceplatform.ticket.model.enums.TicketSubject` from String
"GENERAL": not one of the values accepted for Enum class: [OTHER,
YOUR_QUESTION_REQUESTS, COLLABORATION, TECHNICAL, POST, FEEDBACK]
org.springframework.http.converter.HttpMessageNotReadableException: JSON parse error:
Cannot deserialize value of type
`org.gelecekbilimde.scienceplatform.ticket.model.enums.TicketSubject` from String
"GENERAL": not one of the values accepted for Enum class: [OTHER,
YOUR_QUESTION_REQUESTS, COLLABORATION, TECHNICAL, POST, FEEDBACK]
at
org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.readJavaTyp
e(AbstractJackson2HttpMessageConverter.java:406) ~[spring-web-6.0.12.jar:6.0.12]`
## DB
![image](https://github.com/user-attachments/assets/2f618faa-ad04-4d55-9d91-1ba902091590)





