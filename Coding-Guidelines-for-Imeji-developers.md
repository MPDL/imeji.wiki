In General, all actions related to the code development are based on Java Code Conventions (1997) 
[Link to document](https://www.oracle.com/technetwork/java/codeconventions-150003.pdf)

## 1.	Source Code Formatting 
* Automatic Source Code Formatting is configured. 
* The java source code gets automatically formatted during every Maven Build, based on the ‘imeji/java-google-style-custom.xml’.

    * This formatter-file can also be imported in your local IDE (e.g. Eclipse -> Window -> Preferences -> Java -> Code Style -> Formatter -> Import…).

## 2.	Automatic Code Analysis
* Sonar Qube is in evaluation

## 3.	Handling of Code comments
* Code comments are helpful, but developers are asked to keep them short.
* Java Doc comments should be used in a generic way.
* Inline comments can be used where reasonable. 

## 4.	Handling of HTML element ids and classes
* When needed HTML elements should have id and class attributes with appropriate names.
* For the Selenium tests it would be helpful, if all interactive web elements (buttons, input-fields, text-fields, links, etc.) have ids.
