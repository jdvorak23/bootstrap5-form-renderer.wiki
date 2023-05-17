
Translations are made same way like in [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer). 
Every  label's **caption** (control and group), **description** (control and group) and **validation message** (errors 
on control and whole form, valid feedback message on control) are translated when translator is provided to the [Form or controls](https://doc.nette.org/en/forms/rendering#toc-translating).
Translating is only possible if these variables are provided as a **text**. If [HtmlStringable](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable) 
is provided, it is not automatically translated.

### Tutorial

- There is [chapter 10 of PersonForm tutorial](http://jan-dvorak.cz/person/form/translations) with simple translation example
- In [chapter 5 of PersonForm tutorial](http://jan-dvorak.cz/person/form/responsive-input-group#adjustment-of-input-group-controls) there is small example how to handle translation in [HtmlStringable](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable) description. 