Cria um entregador baseado nos parâmetros fornecidos
### Method
```PUT```
### URL
```/couriers/1```
### Headers
### Request form data
| Parameter |  Type   | Requirement Type    | 
|-----------|---------|---------------------|
| name      |  string |  optional           |
| cpf      |  string | optional            |
| email     |  string | optional            |
| active    |  boolean| optional            |

### _Example Request_
```js
import axios from "axios"

const data = {
  "name": "Roberto Carlos",
  "active": false, 	
}

```
### Response Parameters
| Parameter |  Type   | 
|-----------|---------|
| id        | integer |
| name      |  string | 
| cpf      |  string | 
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
    "name": "Tavinho",
    "cpf": "22989630000173",
    "email": "tavinho@gmail.com",
    "active": false,
    "created_at": "Wed, 24 Aug 2022 00:02:09 GMT",
    "updated_at": "Wed, 25 Aug 2022 00:04:09 GMT"
  },
]
```