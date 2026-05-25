# BT3 - Toi uu va kiem soat API quan ly kho hang

## Phan 1 - Phan tich logic

HTTP Status Code giup API thong bao ket qua mot cach ro rang va chuan hoa. Client khong can doan theo body ma co the dua vao status:

- `200 OK`: request thanh cong
- `201 Created`: tao moi thanh cong
- `204 No Content`: xoa thanh cong va khong co body
- `404 Not Found`: tai nguyen khong ton tai

Neu API tra ve `null` hoac `{}` khi item khong ton tai, client khong biet do la loi, du lieu rong hop le, hay bug server. Dieu nay lam logic xu ly loi khong on dinh va de gay sai lech du lieu tren ung dung client.

Spring Boot mac dinh ho tro JSON thong qua Jackson. De content negotiation tra ve XML khi client gui `Accept: application/xml`, can them dependency `jackson-dataformat-xml`. Thu vien nay cung cap XML mapper va message converter de Spring co the serialize/deserialize object Java sang XML. Model `Item` duoc gan `@JacksonXmlRootElement` de co root element ro rang khi render XML.

## Phan 2 - Thuc thi

Endpoint chinh: `/api/v1/items`

API da implement:

- `GET /api/v1/items/{id}`: tra `200 OK` neu ton tai, `404 Not Found` neu khong ton tai
- `POST /api/v1/items`: tra `201 Created` va item da tao
- `PUT /api/v1/items/{id}`: tra `200 OK` neu cap nhat thanh cong, `404 Not Found` neu khong ton tai
- `DELETE /api/v1/items/{id}`: tra `204 No Content` neu xoa thanh cong, `404 Not Found` neu khong ton tai

Kiem thu JSON:

```bash
curl http://localhost:8080/api/v1/items/1 -H "Accept: application/json"
```

Kiem thu XML:

```bash
curl http://localhost:8080/api/v1/items/1 -H "Accept: application/xml"
```

Tao item:

```bash
curl -X POST http://localhost:8080/api/v1/items ^
  -H "Content-Type: application/json" ^
  -H "Accept: application/json" ^
  -d "{\"name\":\"Barcode Scanner\",\"quantity\":10,\"price\":1200000}"
```

Cap nhat item:

```bash
curl -X PUT http://localhost:8080/api/v1/items/1 ^
  -H "Content-Type: application/json" ^
  -H "Accept: application/json" ^
  -d "{\"name\":\"Mechanical Keyboard\",\"quantity\":15,\"price\":490000}"
```

Xoa item:

```bash
curl -X DELETE http://localhost:8080/api/v1/items/1
```
