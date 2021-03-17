# Coding Standards: (Java)
## Naming Conventions:
### Packages:
1.	Use lowercase alphabetic characters 

        Example: lang, io, sql

2.	We can use abbreviations

        Example: util (utilities)

3.	Acronyms are allowed

        Example: awt for Abstract Window Toolkit

### Classes:
1.	First Letter of every word should be uppercased

        Example:
        class String{                         class StringBuffer{
        }                                     }

2.	Class name should be Noun (Singular Noun)

        Example:
        class Raster{
        }

### Interface: 

1.	Name of the interface start with uppercased and it has to be Adjective

        Example: Runnable, OnClickListener, ActionListener
### Methods and Variables: 

We use Camel Case. Method name start with lower case and it has to be Verb.

1.	First word is in Lowercase and after that First letter of every word is Capitalize.

        Example: main(), print(), getArea(), getEmployeeDetails(), getResult()

2.	Variable should be Lower Case

        Example: name, id, firstName, employeeId

3.	Static final variables:

•	All Caps with underscore separating words. The constant variable all in Upper case.

        Example: MAX_VALUE,PI,COMPANY_NAME
        Static final float PI = 3.14;
        Static final int MAX_PRIORITY = 10;

4.	Methods name should be Verbs or verb Phrases

        Example: calculateArea()

### Return type is Boolean:

        Example: 
        Either (true or false)
        Thread.isAlive()
        isEmpty()

### Tabular Form

	                Stats with	           Examples
        Class	Upper Case & Noun	   String, Employee, Student, Rectangle, ArrayList, HashMap
        Interface	Upper Case & Adjective	   Runnable, OnClickListener, ActionListener
        Method	Lower Case & Verb	   main(), print(),getArea(), getEmployeeDetails(), getResult()
        Variable	Lower Case	           name, id, firstName, employeeId
        Package	All in Lower Case	   lang, io, sql
        Constants	All in Upper Case	   MAX_VALUE,PI,COMPANY_NAME

### Example:

![Image1](https://drive.google.com/file/d/1lcepUlXeaFwp8A9BVxCgufHWY8O0Q79l/view?usp=sharing)

### Exception Handling: 

While using any an android application sometimes our application crash. That crash occurs due to unhandled error. That error is known as exception.

### For example: 

       Int[] myArray = {3, 9, 45, 22, 16};   //Executed
       System.out.println(myArray[19]);    // Error occurred, App crashed
       System.out,println(“Program ends”); // Not executed
       For removing error using this exception: Try-catch 

       try{
         ……code……
       }catch(Name e){
        …….code……
       }

### Example: 

![Image2](https://drive.google.com/file/d/1qutZ3MWrfyKTuTXDqjHK24B0znKGqB9C/view?usp=sharing)

### Indentation: 

The code in between an opening brace { expressions, statements, etc. } and a closing brace is known as the code block. Code blocks should always have matching indentation to make program more readable. 


