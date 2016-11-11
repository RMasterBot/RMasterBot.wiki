# Description
Throw an exception with error code and translate error with dynamic values.  

# Class
RError is the name of this class.  
RError hasn't inheritance.  

## Constructor
RError()  

## Attributes
* stack : **new Error().stack**
* code : **arguments["0"]**
* message : **arguments["1"]**
* locale : **require(__dirname + '/locale.js')**, direct access to the class locale.js
* args : **[]**, all the arguments in constructor after the second are saved here

## Methods
* string toString()

## module.exports
* RError