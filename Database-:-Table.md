# Database

***

## Tables

***
### Adress

* AdressId int identity(1,1) primary key
* Country nvarchar(30) null,
* Town nvarchar(30),
* Street nvarchar(30),
* NumberHouse nvarchar(30)

***
### Bankcard

* BankcardId int identity(1,1) primary key,
* Title nvarchar(20) null,
* Number nvarchar(16) unique,
* ExpirationDate date null,

***
### Reviews

* ReviewsId int identity(1,1) primary key,
* Description nvarchar(300) null,
* Mark int,

***
### Delivery

* DeliveryId int identity(1,1) primary key,
* Title nvarchar(20) null,
* Type nvarchar(1),
* AdressId int null FK

***
### Baseboard

* BaseboardId int identity(1,1) primary key,
* Manufacturer nvarchar(100),
* Product nvarchar(100),
* Description nvarchar(200) null,
* isSale bit null = false,
* Image varbinary(MAX) null,
* Stars int null = 0,
* Status nvarchar(30) null =  "OK"

***
### Memorychip

* MemorychipId int identity(1,1) primary key,
* Manufacturer nvarchar(300),
* Capacity nvarchar(300),
* Description nvarchar(200) null,
* isSale bit null = false,
* Image varbinary(MAX) null,
* Stars int null = 0,
* Status nvarchar(30) null =  "OK"

***
### CPU

* CPUId int identity(1,1)  primary key,
* Manufacturer nvarchar(100),
* Name nvarchar(100),
* Description nvarchar(200) null,
* isSale bit null = false,
* Image varbinary(MAX) null,
* Stars int null = 0,
* Status nvarchar(30) null =  "OK"

***
### GPU

* GPUId int identity(1,1) primary key,
* Manufacturer nvarchar(200),
* Description nvarchar(200) null,
* isSale bit null = false,
* Image varbinary(MAX) null,
* Stars int null = 0,
* Status nvarchar(30) null =  "OK"

***
### Storage

* StorageId int identity(1,1) primary key,
* Manufacturer nvarchar(400),
* Model nvarchar(400),
* Size nvarchar(200),
* Description nvarchar(200) null,
* isSale bit null = false,
* Image varbinary(MAX) null,
* Stars int null = 0,
* Status nvarchar(30) null =  "OK"

***
### Computer

* ComputerId int identity(1,1) primary key,
* Title nvarchar(50)  null,
* CPUId int null FK,
* GPUId int null FK,
* StorageId int null FK,
* MemorychipId int null FK,
* BaseboardId int null FK

***
### Chat

* ChatId int identity(1,1) primary key,
* UsernameSenderId int FK,
* UsernameOrderId int FK

***
### Message

* MessageId int identity(1,1) primary key,
* MessageData nvarchar(100),
* Datetime datetime,
* IsSender bit,
* IsViewed bit,
* ChatId int FK

***
### Telegram

* TelegramId int identity(1,1) primary key,
* Username nvarchar(40),
* ChatId nvarchar(30),
* Usercode nvarchar(30) null

***
### FK_User_Reviews

* FKId int identity(1,1) primary key,
* UserId int null FK,
* ReviewsId int null FK

***
### FK_User_Delivery

* FKId int identity(1,1) primary key,
* UserId int null FK,
* DeliveryId int null FK

***
### FK_User_Bankcard

* FKId int identity(1,1) primary key,
* UserId int null FK,
* BankcardId int null FK

***
### User

* UserId int identity(1,1) primary key,
* Username nvarchar(100),
* Name nvarchar(40) null,
* Surname nvarchar(40) null,
* Middlename nvarchar(40) null,
* Numberphone nvarchar(12) null,
* Birthday date null,
* StartUse datetime null,
* HashCode nvarchar(100) null,
* Email nvarchar(41) null,
* Passport nvarchar(40) null,
* ComputerId int null FK,
* TelegramId int null FK,
* AdressId int null FK



