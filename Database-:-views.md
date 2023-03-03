# Views
***
### Adress
* SmallAdress(Town, Street, Number)
* SmallStringAdress(adress)
* StringAdress(adress)
* CountAdress(amount)
***
### Delivery
* DeliveryNovaPoshta(title, adressId)
* DeliveryUkrPoshta(title, adressId)
* DeliveryMeest(title, adressId)
***
### Bankcard
* BankcardCount(amount)
* getBankcardonly(number, date)
***
### Reviews
* ReviewsCount(amount)
* ReviewsBad(ReviewsId, description, Mark)
* ReviewsGood(ReviewsId, description, Mark)
* ReviewsGreat(ReviewsId, description, Mark)
***
### CPU
* CPUCount(amount)
***
### GPU
* GPUCount(amount)
***
### Baseboard
* BaseboardCount(amount)
***
### Memorychip
* MemorychipCount(amount)
***
### Storage 
* StorageCount(amount)
***
### Computer
* ComputerCount(amount)
* FullComputer(cmpId, cmpTitle, baseId, bcdesc, bcImage, bsIsSale, bcManufacture, bcProduct, bcStars, bcStatus, mcCapacity, mcDesc, mcImage, mcIsSale, mcManufacture, mcId, mcStars, mcStatus, stgDesc, stgImage, stgIsSale, stgManufacturer, stgModel, stgSize, stgStars, stgStatus, gpuDesc, gpuid, gpuImage, gpuIsSale, gpuManufacturer, gpuStars, gpuStatus, stgStorageId, cpuId, cpuDesc, cpuImage, cpuIsSale, cpuManufacturer, cpuName, cpuStars, cpuStatus)
***
### Chat and message
* CountMessage(amount)
* CountChat(amount)
* CountMessageInChat(amount, chatid)

