## Code Review Guidelines


* Make sure that there are no project Warnings/Errors.
* Perform Code Analysis on the project (with all Microsoft Rules enabled).
* <B>Code cleanup:</B> Remove all unused code.
      <br><B>Refer:</B>  http://msdn.microsoft.com/en-us/magazine/ee335722.aspx.</br>
* Perform 'null' checks wherever applicable to avoid the Null Reference Exception at runtime.
* Use noun or noun phrases to name a classes

* Follow the define Naming Conventions (as recommended by Microsoft). 
                   <br> For variables/parameters, follow Camel casing </br>
                   <br> For method names and class names, follow Pascal casing </br>
* <B>Type Names</B> use predefined data type names instead of system data type names like Int32 etc.
* Avoid the use of underscore while naming identifiers.
* Always prefix an interface with letter I.
 ```csharp
   public interface INFT
    {
        string TypeText { get; set; }
        NFTTypes Type { get; set; }
        string Name { get; set; }
    } 
```
* Always declare the properties as private so as to achieve Encapsulation and ensure data hiding. 
* Constants should always be declared in UPPER_CASE.
* <B>Code Reusability:</B> Extract a method if the same piece of code is being used more than once or you expect it to be used in future. Make some generic methods for repetitive task and put them in a related class so that other developers start using them once you inform them. Develop common functionality so that they can be reused across the project.
* <B>Code Consistency:</B> Maintain consistency for all data types across the application. For Example, if an Int32 type is coded as int and String type is coded as string, then they should be coded in that same fashion across the application. But not like sometimes int and sometimes as Int32.
* <B>Code Readability:</B> Should be maintained so that other developers understand your code easily
* Proper implementation of Exception Handling (try/catch and finally blocks) and logging of exceptions.
* Make sure that methods have less number of lines of code. Not more than 30 to 40 lines.
* Write comments on top of all methods to describe their usage and expect input types and return type information.
* Timely check-in/check-out of files/pages at source control.
* <B>Unit Testing:</B> Write test cases and perform unit testing to make sure that basic level of testing is done before it goes to QA testing
* Use constants and readonly (modifier) wherever applicable.
* Try using LINQ queries and Lambda expressions to improve Readability
* Use access specifiers (private, public, protected) as per the scope of methods, classes, or  variables.
