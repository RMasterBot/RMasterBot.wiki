# Description
Translate given string with the current locale of the computer and a file containing translations.

# Class
Locale is the name of this class.  
Locale hasn't inheritance.  

## Constructor
Locale(**string** text)  

## Attributes
* text : **constructor argument**, text to translate
* locale : **"en"**, which language to translate
* translations : **null**, translations from file
* languagesFolder : **RMasterBot/languages**, folder containing files translations

## Methods
* string localize()
* void getLocale()
* bool getFileForCurrentLocale()

## module.exports
* string localize(**string** text)