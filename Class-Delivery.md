# Class Delivery #
***
## Locale ##
* (project)/Data
***
## Namespace ##
* ShadowScreen::Data
***
## field ##
* ****QString**** title  
* ****TypeDelivery**** type
* ****Adress**** adress
***
## constructor: ###
* Delivery(QString title, TypeDelivery type, Adress adress
* Delivery(TypeDelivery type, Adress adress)
* Delivery()
***
## methods: ##
* void setTitle(QString title)
* void setTypeDelivery(TypeDelivery type)
* void setAdress(Adress adress)
>
* QStirng getTitle() const
* TypeDelivery getTypeDelivery() const
* Adress getAdress() const
>
* QString toString() const
***
## overload methods: ##
* void init(QString title, TypeDelivery type, Adress adress)
* void init(TypeDelivery type, Adress adress)
***
## overload operator ##
* operator !=
* operator ==
