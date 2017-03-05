# Auto create new labels

The purpose of this add-in is allow developers to create labels automatically, without the need to edit the label files directly. The heart of this add-in is the **prefixing** and **formating**.   

### ✏️  Prefixing @@@
This add-in will recognize which labels are intended to be automatically created by set @@@ as prefix to them.  
_Example_: **@@@House Id**

### :pencil: Formating
Currently there are two possible ways to format new labels:
* Label text (only): This format will assume that both label id and label text will come from the same text value.  
_Example_: **@@@House Id** --> Once processed, this add-in will remove the text spaces and use it as the label id.  
_After processing_: **@LABELFILEID:HouseId** (House Id)  
>**IMPORTANT:** _The add-in **DOES NOT** transform the label id into camel case. Labels like "New number" will be transformed into "@Newnumber"._

* Label id and label text: In this format, the developer define both label id and label text, separating them with a equal sign (=).  
_Example_: **@@@HouseHelpText=Defines the house unique name** --> Once processed, this add-in will rem
_After processing_: **@LABELFILEID:HouseHelpText** (Defines the house unique name)

## :runner: Executing
Once all label on the element is well formated and ready to be created, just right-click on the element then **Addins --> Create new labels**

## ☂️ Covering
Currently this add-in covers the following elements (and sub elements):
* BaseEnum
* BaseEnum extension
* Edt
* Form
* MenuItem
* SecurityPrivilege
* Table
* View


## :soon: Next improvements
Current there are the following urgent improvements:
* The add-in should be able to recognize all label files present into the solution, independently of which model or project. Currently the developer needs to hardcode the modules and label file names.
* Idealy this add-in should be available on main menu, creating the labels for all project elements at once. Currently this need to be done for each element separately. 

Other improvements:
* Label comments are currently not support. This will be implemented at somepoint.
