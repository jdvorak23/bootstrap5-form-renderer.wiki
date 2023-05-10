Welcome to the Bootstrap5FormRenderer wiki!

## Introduction

Bootstrap5FormRenderer was written with purpose to quickly make well-looking Bootstrap5 forms 
**as fast and easy as possible**, without a need of manual template rendering.

Do you sometimes need to write a template for form only because you want it in grid, or add some 
HTML somewhere, or just because you need render a different layout, for example for [Bootstrap5's 
floating labels](https://getbootstrap.com/docs/5.2/forms/floating-labels/), where you need 
**label** rendered *after* **input** to work?

Bootstrap5FormRenderer is prepared for every [Bootstrap5's form feature](https://getbootstrap.com/docs/5.2/forms/overview/) 
like **floating labels**, **input groups**, **validation** and everything around it. It supports two 
independent and easily setupable **grids** for making custom layouts.

Still, Bootstrap5FormRenderer is based on Nette's [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer), 
retains its spirit of how things are made. There is also similar [**$wrappers**](Wrappers) array, where are 
all default wrappers, predefined for Bootstrap 5. There are new **options** on **controls** and **groups** to 
specifically set up your needs.

You don't need to remember options, there are [builders](Builders) provided to quickly setup everything.

Bootstrap5FormRenderer is intended to work as it is, without need of custom **css** or **javascript**. This 
intention wasn't fulfilled 100% correctly. In two cases, there is lack of necessary classes in 
Bootstrap 5 - they are replaced by **styles**, but for production they should be defined with 
[css classes](css). Also for one feature - [responsive input group](http://jan-dvorak.cz/person/form/responsive-input-group) 
- there is a need of [custom javascript](https://github.com/jdvorak23/bootstrap5-form-renderer-web/blob/main/www/js/renderer.js), as the intended behaviour is (I think) impossible to reach with **css**.

### Adjustment and settings

There are five levels of how everything could be set:
- 5 settings in constructor, changing behaviour for whole form
- [**$wrappers** array](Wrappers), where default wrappers can be adjusted. It has much more values against *DefaultFormRenderer*
- There are already some **options** processed by *DefaultFormRenderer*. **Bootstrap5FormRenderer** preserves most of them and process:
  - 13 new **options** on [ControlGroup](ControlGroup%20Options), supports all 5 previously defined by DefaultFormRenderer 
  - 44 new **options** on [Control](Control%20Options)
  
  None of them need to be remembered, there are [builders](Builders) for both components
- You can use your **predefined options** and different instance of **wrappers** for some controls to automate some repetitive scenarios
- You can define your own layout to be rendered, if not satisfied with predefined ones, for whole form or for some specific controls. 
It could be as easy as only changing order of ~5 lines of code in inherited class.


