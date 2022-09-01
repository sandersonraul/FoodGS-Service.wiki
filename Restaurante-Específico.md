Retorna um restaurante específico
### Method
```GET```
### URL
```/restaurants/{id}```

### Headers
```json
"x-access-token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJwdWJsaWNfaWQiOiI0NDVlM2JmOS1i"
```

### _Example Request_
```js
import axios from "axios"

await axios.get('http://localhost:8090/restaurants/1', {
  headers: {
    "x-access-token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJwdWJsaWNfaWQiOiI0NDVlM2JmOS1i"
  }
})
```
### Response Parameters
| Parameter |  Type   | 
|-----------|---------|
| id        | integer |
| public_id        | string|
| name      |  string | 
| cnpf      |  string | 
| email     |  string |
| active        | boolean|
| created_at        | timestamp |
| updated_at        | timestamp |

### _Example Response_
```json
[
  {
    "id": 1,
    "public_id": "445e3bf9-bb8c-449f-bcbc-4f29b1c55d8e",
    "name": "Pizza Hot",
    "cnpj": "22989630000173",
    "email": "pizza_hot@gmail.com",
    "active": true,
    "created_at": "Wed, 24 Aug 2022 00:02:09 GMT",
    "updated_at": "Wed, 24 Aug 2022 00:02:09 GMT"
  }
]
```
