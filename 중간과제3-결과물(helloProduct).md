## Before DataBase
![begin](https://user-images.githubusercontent.com/55668658/85840874-377d5100-b7d8-11ea-89c4-c7946e5cb109.PNG)

## Create/Add(POST): create new product->id=11
 POST http://localhost:9090/api/v1/products
![postProducts](https://user-images.githubusercontent.com/55668658/85840890-3fd58c00-b7d8-11ea-8a33-517163dfb27d.PNG)

## Retrieve/Get (GET):
 Get full list of products: http://localhost: 9090/api/v1/products
![getProducts](https://user-images.githubusercontent.com/55668658/85840911-49f78a80-b7d8-11ea-9d5b-41ba79e0c883.PNG)
 Get details of products with id=N: http://localhost:8080/api/v1/products/{id}
![getProductsId](https://user-images.githubusercontent.com/55668658/85840922-4e23a800-b7d8-11ea-9171-7a9f2bbfef74.PNG)
 Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}
![category_pm](https://user-images.githubusercontent.com/55668658/85840934-524fc580-b7d8-11ea-946e-80c6a08a8ed9.PNG)

## Update (PUT): modify values of product with id=2
 PUT http://localhost: 9090/api/v1/products/{id}
![putProdcutId](https://user-images.githubusercontent.com/55668658/85842062-07cf4880-b7da-11ea-8094-7c8860bdd751.PNG)

## Delete (DELETE): delete product with id=5
 DELETE http://localhost:9090/api/v1/products/{id}
![delete](https://user-images.githubusercontent.com/55668658/85840951-5b409700-b7d8-11ea-99f6-b7568e46a137.PNG)

## After DataBase
id-11이 추가, id-2가 수정, id-5가 삭제되었습니다.
![after](https://user-images.githubusercontent.com/55668658/85840975-609de180-b7d8-11ea-86ed-d55b957a053b.PNG)


# Spring Boot의 actuator를 활용한 Products REST API에 대한 URL Mapping 정보
![map1](https://user-images.githubusercontent.com/55668658/85840997-68f61c80-b7d8-11ea-9792-11719ca239c7.PNG)
![map2](https://user-images.githubusercontent.com/55668658/85840994-67c4ef80-b7d8-11ea-9264-fa305fe1dd02.PNG)
![map3](https://user-images.githubusercontent.com/55668658/85840996-68f61c80-b7d8-11ea-93b9-f69db8698b94.PNG)
