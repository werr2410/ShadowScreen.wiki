# Procedure
***
### Adress

* AddAdress 
1. @Country nvarchar(30),
2. @Town nvarchar(30),
3. @Street nvarchar(30),
4. @Number nvarchar(30)

* addAdressWithoutCountry
1. @Town nvarchar(30),
2. @Street nvarchar(30),
3. @Number nvarchar(30)

* delAdressById
@id int

***
### Bankcard
* addBankcard
1. @number nvarchar(16),
2. @date date,
3. @title nvarchar(20) = NULL

* delBankCardById
1. @id int

***
### Reviews
* AddReviews
1. @description nvarchar(200),
2. @mark int

* delReviewsById
1. @id int

### Delivery
* addDelivery
1. @type nvarchar(1),
2. @AdressId int,
3. @title nvarchar(20) = NULL

* delDeliveryById
1. @id int

***
### CPU
* addCPU
1. @manufacturer nvarchar(100),
2. @name nvarchar(100)

* AddFullCPU
1. @manufacturer nvarchar(100),
2. @name nvarchar(100),
3. @description nvarchar(200),
4. @IsSale bit,
5. @Image varbinary(MAX),
6. @Stars int,
7. @Status nvarchar(30)

* delCPUById
1. @id int



