Welcome to the Bootstrap5FormRenderer wiki!

## Introduction

**Bootstrap5FormRenderer** was written with purpose to quickly make well-looking Bootstrap5 forms 
**as fast and easy as possible**, without a need of manual template rendering.

Do you sometimes need to write a template for form only because you want it in grid, or add some 
HTML somewhere into the form, or just because you need render a different layout, for example for [Bootstrap5's 
floating labels](https://getbootstrap.com/docs/5.2/forms/floating-labels/), where you need 
**label** rendered *after* **input** to work?

**Bootstrap5FormRenderer** is prepared for every [Bootstrap5's form feature](https://getbootstrap.com/docs/5.2/forms/overview/) 
like [floating labels](Floating%20Labels), [input groups](Input%20group) (greatly enhanced), [validation](Validation) and everything around it. It supports two 
independent and easily setupable [grids](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) for making custom layouts.

Still, **Bootstrap5FormRenderer** is based on [Nette's DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer), 
retains its spirit of how things are made. There is also similar [**$wrappers**](Wrappers) array, where are 
all default wrappers, predefined for Bootstrap 5. There are new [options](Options) on [controls](Control%20Options) and [groups](ControlGroup%20Options) to 
specifically set up your needs.

You don't need to remember options, there are [builders](Builders) provided to quickly setup everything.

Bootstrap5FormRenderer is intended to work as it is, without need of custom **css** or **javascript**. This 
intention wasn't fulfilled 100% correctly. In two cases, there is lack of necessary classes in 
Bootstrap 5 - they are replaced by **styles**, but for production they should be defined with 
[css classes](css). Also for one feature - [responsive input group](http://bootstrap-5-form-renderer.cz/person/form/responsive-input-group) - 
there is a need of [custom javascript](https://github.com/jdvorak23/bootstrap5-form-renderer-web/blob/main/www/js/renderer.js), as the intended behaviour is (I think) impossible to reach with **css**. 
Other javascript is needed if you want to use [client validation](Validation). 

### Adjustment and settings

There are five levels of how everything could be set:
- [5 settings in constructor](Constructor), changing behaviour for whole form
- [**$wrappers** array](Wrappers), where default wrappers can be adjusted. It has much more values against [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer)
- There are already some **options** processed by [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer). **Bootstrap5FormRenderer** preserves most of them and process:
  - 14 new **options** on [ControlGroup](ControlGroup%20Options), supports all 5 previously defined by DefaultFormRenderer 
  - 44 **options** on [Control](Control%20Options)
  
  None of them need to be remembered, there are [builders](Builders) for both components
- You can use your **predefined options** and different instance of **wrappers** for some controls to [automate some repetitive scenarios](HtmlFactory)
- You can [insert your own HTML](Inserting%20HTML) to the form

## Quick start

Easiest way to start is with tutorial. To start produce simple, but nice forms, you need to read only 
[first three chapters of base tutorial](http://bootstrap-5-form-renderer.cz/person/form/factory) and then [setup javascript for 
client side validation](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation#quick-setup)

### Note

**Bootstrap5FormRenderer** works only with controls based on [Nette's BaseControl](https://api.nette.org/forms/master/Nette/Forms/Controls/BaseControl.html).