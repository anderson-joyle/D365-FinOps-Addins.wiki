# Introduction

The purpose of this add-in is to create table/table extension new fields, along with new edt (when it doesn't exist) and setting automatically some properties.

## :runner: Executing
Right-click on the table/table extension then **Addins --> New field**. A form will be presented. On this form developer can choose properties values e.g. field name, extended data type name, label, etc.
![new_field_form](http://joyle.com.br/imagens/NEW_FIELD.PNG)

## :white_check_mark: Fields and validations
* Field type: Define new table field type. Denpeing which types has been choosen, text boxes at "Specific" group may enable or disable.
* Field name (*mandatory*): New table field name.
* EDT name (*mandatory*): If it doesn't exist, a new EDT will be created. "Labels" and "Help text" values are going to be set into the new EDT. If EDT exists, "Labels" and "Help text" values are going to be set directly into the new field.
* Extends: Define from which edt the new created edt will extends.
* Label: Label value to be set into new edt (when edt does not exist). Will be set directly to new table field otherwise.
* Help text: Help text value to be set into new edt (when edt does not exist). Will be set directly to new table field otherwise.

## :soon: Next improvements
Kindly take a look at [issues](https://github.com/anderson-joyle/D365O-Addins/issues) page to see known bug and what needs to be fixed. Also visit [project](https://github.com/anderson-joyle/D365O-Addins/projects) page to see next improvements and roadmap.