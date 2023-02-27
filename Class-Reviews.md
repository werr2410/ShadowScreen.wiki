# Shadow Screen #

# class Review: #

## locale: ##
(project)/Data

***

## namespace: ## 
ShadowScreen::Data

***

## fields: ## 

**QString** title 

**QString** description 

**int** mark    
  
***
       
## constructors: ##
****Reviews**(**QString** title, **QString** description, **int** mark)**

_// set mark between 0 and 10_

_// execption: MarkIsInvalidExecption_

_// check '$$$' in strings_

_// execption: StringFieldIsInvalidExecption_



****Reviews**(**QString** description, **int** mark)**

_// set mark between 0 and 10_

_// execption: MarkIsInvalidExecption_

_// check '$$$' in string_

_// execption: StringFieldIsInvalidExecption_



****Reviews**()**


***

## methods: ## 

**void setTitle(QString title)**

_// set field Title_

_// check '$$$' in string_

_// execption: StringFieldIsInvalidExecption_



**void setDescription(QString description)**

_// set field Description_

_// check '$$$' in string_

_// execption: StringFieldIsInvalidExecption_



**void setMark(int mark)**

_// set mark between 0 and 10_

_// execption: MarkIsInvalidExecption_



**QString getTitle() const**

_// get title field_



**QString getDescription() const**

_// get description field_

**int getMark() const**

_// get mark field_



**QString toString() const**

_// get string -> "{title}$$${description}$$${mark}"_


***

## Overload methods: ## 


**void init(QString title, QString description, int mark)**

_// set mark between 0 and 10_

_// execption: MarkIsInvalidExecption_

_// check '$$$' in strings_

_// execption: StringFieldIsInvalidExecption_



**void init(QString description, int mark)**

_// set mark between 0 and 10_

_// execption: MarkIsInvalidExecption_

_// check '$$$' in strings_

_// execption: StringFieldIsInvalidExecption_


***

## Overloard operators: ## 

**operator **!=**** - mark, description, title

**operator **==**** - mark, description, title

**operator **>**** - mark

**operator **>=**** - mark

**operator **<**** - mark

**operator **<=**** - mark
