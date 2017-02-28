# Auto create new labels

The purpose of this add-in is allow developers to create labels automatically, without the need to edit the label files directly. The heart of this add-in is the **prefixing** and **formating**.   

### Prefixing @@@
This add-in will recognize which labels are intended to be automatically created by set @@@ as prefix to them.  
_Example_: **@@@House Id**

### Formating
Currently there are two possible ways to format new labels:
* Label text (only): This format will assume that both label id and label text will come from the same text value.  
_Example_: **@@@House Id** --> Once processed, this add-in will remove the text spaces and use it as the label id.  
_After processing_: **@LABELFILEID:HouseId** (House Id)  
>**IMPORTANT:** _The add-in **DOES NOT** transform the label id into camel case. Labels like "New number" will be transformed into "@Newnumber"._

* Label id and label text: In this format, the developer define both label id and label text, separating them with a equal sign (=).  
_Example_: **@@@HouseHelpText=Defines the house unique name** --> Once processed, this add-in will rem
_After processing_: **@LABELFILEID:HouseHelpText** (Defines the house unique name)


## Weaknesses and future improvements
Current there are the following urgent improvements:
* The add-in should be able to recognize all label files present into the solution, independently of which model or project.

