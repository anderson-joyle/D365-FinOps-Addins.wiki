# Privileges from menuitem

The purpose of this add-in is allow developers to create privileges directly from menuitems.

## :runner: Executing
Right-click on the menuitem then **Addins --> Create privileges**. A check list form will be presented. On this form developer can choose which privileges accesses levels the add-in will create.
>**IMPORTANT:** Each access level represents a new privilege element.

![permission_form](http://joyle.com.br/imagens/PERMISSION_FORM.PNG)

## ☂️ Covering
Currently this add-in covers the following menuitem object types:
* Form
* Class
* SSRSReport

Menuitems with CueGroup or Query as object type will throw a exception.

## :soon: Next improvements
* For some reason this add-in is not respecting the option **Dynamics 365 --> Options --> Projects --> Organize projects by element type**