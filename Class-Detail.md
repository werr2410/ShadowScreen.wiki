# Abstract Class Detail
***
# locale:
* (project)/computer
***
# namespace: 
* ShadowScreen::Computer
***
# field:
*  ****QString**** manufacturer
***
# protected constructors:
* Detail(QString manufacturer)
***
# protecred static methods
* QString getFilename() 
* QString getType(AttributesDetail type)
* QString getDetail(QString type, AttributesDetail type)
* QString getCommand(QString type)
***
# constructor:
* Detail() 
***
# methods:
* void setManufacturer(QString type = "baseboard")
>
* QString getManufacturer() const
***
# vitrual methods
* void init() = 0
* QString toString() const = 0
* QString type() const = 0