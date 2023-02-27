# Class Adress # 

***
## locale:  ## 
*  ### (Project)/Data/ ### 
***
## namespace: ##
* ### ShadowScreen::Data ### 
***
## field: ##
* ****QString**** country
* ****QString**** town
* ****QStirng**** street
* ****QString**** numberHouse
***
## constructors: ###
* Adress(QString country, QString town, QString street, QString numberHouse)
* Adress(QString town, QString street, QString numberHouse)
* Adress()
***
## methods: ##
* void setCountry(QString country)
* void setTown(QString town)
* void setStreet(QString street)
* void setNumberHouse(QString numberHouse)
> 
* QString getCountry() const
* QString getTown() const
* QString getStreet() const
* QString getNumberHouse() const
>
* QString toString() const
***
## overload methods: ##
* void init(QString country, QString town, QString street, QString numberHouse)
* void init(QString town, QString street, QString numberHouse)
***
## overload operator: ##

* operator ==
* operator !=
* operator >
* operator <
* operator >=
* operator <=