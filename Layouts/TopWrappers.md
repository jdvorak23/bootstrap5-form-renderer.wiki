Top wrappers structure is very similar like in [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer).
Errors in next picture means errors on whole form, e.g. something added like this:
```php
$form->addError("Some error in whole form");
```
All hidden fields are rendered at the end of the form, as usually.

![Top wrappers structure](TopWrappers.jpg)

Items which are not in any **ControlGroup** are rendered at the end of the **'form container'**. They  are further
rendered in same way as those in **ControlGroup**. **Only difference** is that there is none **'group container'**, nor any
**'group label'** or **'group description'**. The next layout is rendered in same way as in **ControlGroup**.