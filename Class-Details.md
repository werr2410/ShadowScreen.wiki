# class Detail
***
## locale 
* (project)/Computer
***
## namespace 
* ShadowScreen::Computer
***
### fields:
* QString manufacturer
***
### protected field:
* Detail(QString manufacturer)
* setManufacturers(QString manufacturer)
* static QString getDetail(QString type, QString detail)
* static QString getCommand(QString type)
***
### public field:
* Detail()
* void setManufacture(QString typeDetail)
* QString getManufacturer() const
***
### virtual field:
* virtual void init() = 0
* virtual QString toString() const = 0
* virtual QString type() const = 0