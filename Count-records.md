# Introduction

The purpose of this add-in is to count, grouping by DATAAREAID field (when it applies), the total of records of a table/table extension. It can also be executed on table relations, showing the total records between the two table (INNER JOIN only).

This add-in is havely inspired (and copied) from https://github.com/Microsoft/ssms-visualstudio-addin. You are encouraged to take a closer look on it.

## :runner: Executing
Right-click on the table/table extension/relation then **Addins --> Count records**. A info box will be presented with the results. The following images shows an info box sample:
![new_field_form](http://joyle.com.br/imagens/COUNT_RECORDS.PNG)

The info box shows the following information:
* Total records per company (when main table saves data per company).
* Total records.
* Query statement used to count.

## :soon: Next improvements
Kindly take a look at [issues](https://github.com/anderson-joyle/D365O-Addins/issues) page to see known bug and what needs to be fixed. Also visit [project](https://github.com/anderson-joyle/D365O-Addins/projects) page to see next improvements and roadmap.