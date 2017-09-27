# This add-in is not available yet. 



# Introduction

The purpose of this add-in is to create XML documentation comments on class methods. To achive that, several factors are used to extract information, such as: method name, method return type, method parameters source code and online references. Each of these factors will be well explaned bellow.

>**IMPORTANT:** _Avoid to use primitives data type i.e. str, int, real, etc. Always create new EDTs and use them as method return types or method parameters. Many of the factors uses information from EDTs to build tag values (label, help text, etc)._

## :runner: Executing
First, open your class with in designer (Open designer). When opened, right-click on class name then **Addins --> Create methods XML documentation**

## :suspect: Tags vs Factors
Each documentation tag uses different factors to define their values. The following list describes each factor, grouped by tag and ordered by relevance:
* **Summary**
    + Known method name: If method has a well known name i.e. *main*, *run*, *construct*, etc a pre-defined description will be placed as tag value. 
    + Known method name prefix: In case method name is unknown, check if starts with known prefix i.e. *set*, *get*, *parm*, etc.
        - If starts with *set*, tries to 
* **Param**
* **Exception**
* **Returns**
* **Remarks**

## ☂️ Covering
This add-in covers only class methods.

## :soon: Next improvements
Currently there are the following urgent improvements: