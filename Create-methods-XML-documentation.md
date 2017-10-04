# Introduction

The purpose of this add-in is to create XML documentation comments on class methods. To achive that, several factors are used to extract information, such as: method name, method return type, method parameters source code and online references. Each of these factors will be well explaned bellow.

Before to move on, kindly pay good attention to following disclaimers:

>**NOT COMPLETED YET, BUT USABLE:** _Keep in mind this add-in is not yet completed. Although it is an usable add-in, much more need to be improved. Issues regarding indentation and extra blank spaces are well known and at some point will be fixed._

>**BEST PRACTICES:** _Avoid to use primitives data type i.e. str, int, real, etc. Always create new EDTs and use them as method return types or method parameters. Many of the factors uses information from EDTs to build tag values (label, help text, etc)._

## :runner: Executing
First, open your class with in designer (Open designer). When opened, right-click on class name then **Addins --> Create methods XML documentation**

## :suspect: Tags vs Factors
Each documentation tag uses different factors to define their values. The following list describes each factor, grouped by tag and ordered by relevance:
* **Summary**
    + Known method name: If method has a well known name i.e. *main*, *run*, *construct*, etc a pre-defined description will be placed as tag value. 
    + Known method name prefix: In case method name is unknown, check if starts with known prefix i.e. *set*, *get*, *parm*, etc.
        - If starts with *set*, tries to solve first argument EDT label and concatenate it with "Set".
        - If starts with *get*, tries to solve return type EDT label and concatenate it with "Get".
    + If either known name or known name prefix can be found, uses methods name (split be capital latter) as tag value i.e. _createNewEmployee_ will be _Create new employee_.
* **Param**
    + Creates new "param" tags line to each method argument. Tries to solve argument EDT label to be used as tag value.
* **Exception**
    + Not yet supported.
* **Returns**
    + Tries to solve return type EDT label to be used as tag value.
* **Remarks**
    + Not yet supported.


## :cloud: Online resources
The "known names" and "known names prefixes" come from [known_data](https://github.com/anderson-joyle/D365O-Addins/blob/master/D365O_Addin_ClassDevDocumentation/Addin/known_data.xml) file (within this repository). The idea is as this data grows developers can use new created data immediately, making this tool resilient.

Kindly find below a snippet of how this file looks like:

**Known names:**

`<knownname name="construct" description="Init new {0} class instance" />`
    
`<knownname name="run" description="Execute class business logic" />`

`<knownname name="calc" description="Execute all value calculation" />`
    
`<knownname name="new" description="Init class object" />`


**Known prefixes:**

`<knownprefix prefix="calc" description="Calculate {0}" />`
    
`<knownprefix prefix="get" description="Get {0}" />`
    
`<knownprefix prefix="set" description="Set {0}" />`



## ☂️ Covering
This add-in covers only class methods.


## :soon: Next improvements
Coming soon.