## 상품 진열
### 정책
-  동일한 상품도 여러개 진열이 가능하다.
- 서버에서는 진열할수 있는 상품 리스트를 클라이언트에게 리스트로 전달한다.
- 상품이 없는 경우 품절로 표시한다.

<details>
<summary>진열할 상품 정보를 불러온다. </summary>

> - url : /drinks/display
> - methods : GET
> - Content-type : application/json

```jsonc
Response Code: 200
Response body:
[...,
  {
     "position" : 1,
     "drinkid : "60c2b6f64b62786f59a003cd",
     "status" : AVAILABLE | SOLD_OUT,
     "name" : 콜라,
     "price" : 3000,
  }
]
```
</details>
