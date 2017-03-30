# Introduction

The purpose of this add-in is allow developers to build and sync (when it applies) a single element, without the necessity to build and sync a whole project, therefore saving development time and effort.

>**IMPORTANT:** _The add-in DOES NOT run validation and BP checks. It assumes that these processes are run every time a modified element is saved._

## :runner: Executing
Right-click on the element then **Addins --> Build and sync**. You can follow the diagnostic messages from the output window (usually at the botton).

## ☂️ Covering
Currently this add-in covers the following elements:
* Table
* Table extension
* Form
* Form extension
* View
* Class
* Query
* Composite query
* Data entity

## :soon: Next improvements
Currently there are the following urgent improvement:
* The add-in implements the *AsyncBuildController* class, which runs async build process. A build process is started before the sync process, however, the sync process is started while build is still running. No errors or misbehavior has been seen, but still must be improved.