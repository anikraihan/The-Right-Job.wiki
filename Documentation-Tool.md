# We will use phpDocumentor as our project's documentation tool.

## **What is phpDocumentor?**

phpDocumentor is a tool written in PHP designed to create complete documentation directly from both PHP code and external documentation. The truth is, PHP source code is so lucid, it can practically serve as its own documentation. phpDocumentor taps into this fact by parsing out all kinds of logical structures already found in PHP, such as files, classes, functions, define constants, global variables, and class variables/methods and organizes them into a traditional manual format. 

## **Installing phpDocumentor___**

**Using Phive**

If phive is globally installed, you can run the following command:

`$ phive install phpDocumentor`

Once you run the command, phpDocumentor will be installed and it can be executed directly.




 ## To generate documentation__

The basic usage of phpDocumentor is to provide an input location using the command line options (-d for a directory, -f for a file) and tell it to output your documentation to a folder of your liking (-t).

For example:

`$ phpdoc -d ./src -t ./docs/api`



## **What does a DocBlock look like?**

DocBlocks are always enclosed in a particular comment-type, called a DocComment. A DocComment starts with /** (opener) and ends with */ (closer). Each line in between the DocComment opener and its closer should start with an asterisk (*).

DocBlocks are divided into three parts. Each of these parts is optional, except that the Description can not exist without a Summary.

### **Summary**
The Summary, sometimes called a short description, provides a brief introduction into the function of the associated element. A Summary ends when it encounters either of the below situations:

- a period ., followed by a line break - or a blank (comment) line.

### **Description**
The Description, sometimes called the long description, can provide more information. Examples of additional information are: a description of a function's algorithm, a usage example or a description of how a class fits in the whole of the application's architecture. The description ends when the first tag is encountered on a new line or when the DocBlock is closed.

### **Tags and Annotations**
These provide a way to succinctly and uniformly provide meta-information about the associated element. Tags can, for example, describe the type of information that is returned by a method or function. Each tag is preceded by an at-sign (@) and starts on a new line.








