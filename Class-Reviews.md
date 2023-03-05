# Shadow Screen #

# class Review: #

## locale: ##
(project)/Data

***

## namespace: ## 
ShadowScreen::Data

***

## fields: ## 

* QString title 

* QString description 

* int mark    
  
***
       
## constructors: ##
* Reviews(**QString** title, **QString** description, **int** mark)


* Reviews**(**QString** description, **int** mark)




****Reviews**()**


***

## methods: ## 

* void setTitle(QString title)

* void setDescription(QString description)

* void setMark(int mark)

* QString getTitle() const



* QString getDescription() const


* int getMark() const 

* QString toString() const
***

## Overload methods: ## 


**void init(QString title, QString description, int mark)**

**void init(QString description, int mark)**

***

## Overloard operators: ## 

* operator **!=** - mark, description, title

* operator **==** - mark, description, title

* operator **>** - mark

* operator **>=** - mark

* operator **<** - mark

* operator **<=** - mark
