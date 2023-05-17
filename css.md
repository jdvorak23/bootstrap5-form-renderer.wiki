**Bootstrap5FormRenderer** is intended to work as it is, without any custom **css** needed for start. But it has a drawback - 
in two cases, there are no sufficient Bootstrap 5 classes to achieve intended behaviour, so they are done by adding 
style attribute. It is recommended to define own classes for this and replace styles. Here you find how to.

## Height in input group

First case is about **default height of some elements in input group**. If you put two or more controls to 
one [input group](https://getbootstrap.com/docs/5.2/forms/input-group/), you would hardly want them other height. 
In some scenarios this could occur, so renderer automatically add **styles** where needed. Default [**$wrappers**](Wrappers) 
are defined for "standard" height of controls. [Bootstrap 5 defines two other heights](https://getbootstrap.com/docs/5.2/forms/form-control/#sizing) 
with styles `form-control-sm` and `form-control-lg`. There is also specific **height for elements with floating labels**. 
Heights are defined in Bootstrap 5 css, but not as standalone classes, so you need something like this:

```css
.input-group-height {
    height: calc(1.5em + 0.75rem + 2px)!important; /* form-control */
    /* height: calc(1.5em + 0.5rem + 2px); /* form-control-sm */
    /* height: calc(1.5em + 1rem + 2px); /* form-control-lg  */
}
.input-group-floating-height {
    height: calc(3.5rem + 2px)!important;
}
```
Then [Define your own wrappers](Wrappers) and find these lines of code, in `$wrappers['inputGroup']`:
```php
    '..height' => 'height: calc(1.5em + 0.75rem + 2px);',
    '..floatingLabelHeight' => 'height: calc(3.5rem + 2px);',
    //'.height' => 'my-height', // e.g.: .my-height {height: calc(1.5em + 0.75rem + 2px);}
    //'.floatingLabelHeight' => 'my-floating-label-height', //e.g.: .my-floating-label-height{height: calc(3.5rem + 2px);}
```
And replace them:
```php
    //'..height' => 'height: calc(1.5em + 0.75rem + 2px);',
    //'..floatingLabelHeight' => 'height: calc(3.5rem + 2px);',
    '.height' => 'input-group-height', 
    '.floatingLabelHeight' => 'input-group-floating-height',
```

## Z-index for floating label in input group

Bootstrap5FormRenderer sometime uses nested elements with Bootstrap 5 `input-group` class. Everything then works properly, 
but if you use [floating labels](https://getbootstrap.com/docs/5.2/forms/floating-labels/) 
on elements whichare in [input group](https://getbootstrap.com/docs/5.2/forms/input-group/), label doesn't 
work properly without +1 z-index, in this case we need `z-index: 5;`:
```css
.input-group-floating-label {
    z-index: 5;
}
```
In your [Wrappers](Wrappers), find these lines in `$wrappers['label']`:
```php
    '.inputGroupFloating' => 'form-label',
    //...
    '..inputGroupFloatingStyle' => 'z-index: 5;', //todo
```
And replace them:
```php
    '.inputGroupFloating' => 'form-label input-group-floating-label',
    //...
    //'..inputGroupFloatingStyle' => 'z-index: 5;',
```