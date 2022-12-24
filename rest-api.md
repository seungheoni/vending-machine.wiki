## 상품 진열

<details>
<summary>진열할 상품 정보를 불러온다. </summary>

### Schema
```http
url: /drinks/display
methods: GET
Content-type: application/json
```

### Response
```http
code: 200
```
```jsonc
[...,
  {
      "drinkId": "62beeea1f663f938468eca58",
      "position": 1,
      "status": "AVAILABLE",
      "name": "콜라",
      "price": 2000
  }
]
```
</details>

## 금액 투입
<details>
<summary>금액을 투입한다. </summary>


### Schema
```http
url: /cash/deposit
methods: PUT
content-type: application/json
```
### Request
```jsonc
{
      "amount": 투입 금액
}
```
### Response
```http
code: 200
status: created
```

```jsonc
{
      "balance": 남은 금액
}
```

</details>

## 거스름돈 반환
<details>
<summary>거스름돈을 반환한다.</summary>

### Schema
```http
url: /cash/change
methods: PUT
content-type: application/json
```
### Response
```http
code: 200
```

```jsonc
{
      "amount":  거스름돈 반환 금액
}
```
```http
code: 404
```
```jsonc
{
 "timeStamp": "발생시간",
 "message": "잔액이 없습니다."
}
```
</details>

## 음료수 구매
<details>
<summary>음료수를 구매한다.</summary>

### Schema
```http
url: /purchases/drink
methods: POST
content-type: application-json
```
### Request
```jsonc
{
  "drinkCode": "음료 물류 코드"
}
```
### Response
```http
code: 204
```
```jsonc
no body
```
```http
code: 404
```
```jsonc
{
 "timeStamp": "발생시간",
 "message": "음료수가 존재하지 않습니다."
}
```
```http
code: 400
```
```jsonc
{
 "timeStamp": "발생시간",
 "message": "해당 제품은 품절입니다."
}
```
</details>
