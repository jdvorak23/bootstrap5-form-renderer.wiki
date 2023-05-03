Welcome to the Bootstrap5FormRenderer wiki!

## Introduction

Bootstrap5FormRenderer was written with purpose to quickly make well-looking Bootstrap5 forms 
**as fast and easy as possible**, without a need of manual template rendering.

Do you sometimes need to write a template for form only because you want it in grid, or add some 
HTML somewhere, or just because you need render a different layout, for example for [Bootstrap5's 
floating labels](https://getbootstrap.com/docs/5.2/forms/floating-labels/), where you need 
*label* rendered after *input* to work?

Bootstrap5FormRenderer is prepared for every [Bootstrap5's form feature](https://getbootstrap.com/docs/5.2/forms/overview/) 
like **floating labels**, **input groups**, **validation** and everything around it. It supports two 
independent and easily setupable **grids** for making custom layouts.

Still, Bootstrap5FormRenderer is based on Nette's [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer), 
retains its spirit of how things are made. There is also similar [**$wrappers**](Wrappers#layout) array, where are 
all default wrappers, predefined for Bootstrap 5.

It is also intended to work as it is, without need of custom *css* or *javascript*. This 
intention wasn't fulfilled 100% correctly. In two cases, there is lack of necessary classes in 
Bootstrap 5 - they are replaced by *styles*, but for production they should be defined with 
[css classes](css). Also for one feature - responsive input groups - there is a need of custom javascript, 
as the needed behaviour is (I think) impossible to reach with *css*.

### Adjusment and settings

There are five levels of how everything could be set:
- 5 settings in constructor, changing behaviour for whole form
- **$wrappers** array, where default wrappers can be adjusted. It has much more values against *DefaultFormRenderer*
- There are already some **options** processed by *DefaultFormRenderer*. Bootstrap5FormRenderer preserves most of them and process:
  - 6 new **options** on *ControlGroup*
  - 42 new **options** on *Control*
- You can define your own layout to be rendered, if not satisfied with predefined ones, for whole form or for some specific controls.


