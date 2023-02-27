# Class Bankcard
***
## locale
* (project)/Data/
***
## namespace
* ShadowScreen::Data
***
## field 
* ****QString**** title
* ****QString**** number
* ****QDate**** expirationDate
***
## methods
* void setTitle(QString title)
* void setNumber(QString Number)
* void setExpirationDate(QDate expirationDate)
>
* QString getTitle() const
* QString getNumber() const
* QDate getExpirationDate() const
>
* QString toString() const
>
* bool isInvalidCard() const
***
## overload methods
* void init(QString title, QStirng number, QDate expirationDate)
* void init(QString number, QDate expirationDate)
***
## overload operator
* operator ==
* operator !=