# Introduction

The purpose of this add-in is to create table/table extension new fields, along with new edt (when it doesn't exist) and setting automatically some properties.

## :runner: Executing
Right-click on the table/table extension then **Addins --> New field**. A form will be presented. On this form developer can choose properties values e.g. field name, extended data type name, label, etc.
![new_field_form](http://joyle.com.br/imagens/NEW_FIELD.PNG)

## :white_check_mark: Fields and validations
* Field type: Define new table field type.
* Field name (*mandatory*): New table field name.
* EDT name (*mandatory*): If it doesn't exist, a new EDT will be created. If EDT exists. You can either choose from combobox or type a new name.
* Extends: Define from which EDT the newly created one will extend.

## :soon: Next improvements
Kindly take a look at [issues](https://github.com/anderson-joyle/D365O-Addins/issues) page to see known bug and what needs to be fixed.