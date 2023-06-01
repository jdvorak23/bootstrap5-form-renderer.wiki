**Bootstrap5FormRenderer** has default values set by [constructor parameters](Constructor) and [$wrappers](Wrappers) array. 
Everything concrete is set by various [options](Options) on [ControlGroup](ControlGroup%20Options) and [Control](Control%20Options)s. You can set them:

```php
$control->setOption('option name', 'option value');
```
There is **a lot** of new processed options, better way is to use [builders](Builders) to append options.

## Types of values

There are basically three types of options, based on accepted values

### boolean

Are those options, which only set some feature on / off

### wrapper

If you set wrapper, option can have ordinarily these types:

| value                                                  | comment                                                                                                                                |
|--------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `null`                                                 | Default. Sometimes it means feature is off, sometimes it means default wrapper from [$wrappers](Wrappers) array will be used           |                                                
| `true`                                                 | Set feature on, default wrapper from [$wrappers](Wrappers) array will be taken                                                         |
| `false`                                                | Set feature off, no wrapper will be generated                                                                                          |
| [`Html`](https://doc.nette.org/en/utils/html-elements) | Set feature on, with wrapper you have provided                                                                                         |
| `string`                                               | Set feature on, [Html:el](https://doc.nette.org/en/utils/html-elements#toc-creating-an-html-element)(`$value`) will be used as wrapper |

### class

You can easily recognize class option, it always starts with `.`
It **adds** or **substract** classes to / from wrapper connected to the class option. Accepted value is only `string`, 
any other value will be omitted. You can subtract class by adding `!` before class:
```php
$control->setOption('.control', '!form-control my-class');
```
This example removes class `form-control` from control element and adds a class `my-class`.

**Class option** is always processed at last, that means no other class would be added / removed after that. 
More info on this in [wrappers reference](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Wrappers#meanings-and-types-of-values).

## Class Options

There is a class [`Options`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Options.php), which is used to manage options on control, ControlGroup 
or even [pseudo-element](Pseudo-element%20Options). It can be used when [creating own HtmlFactory](HtmlFactory). The best practice is to create 
it with some [builder](Builders).

If you provide `Options`, it's treated as **default options** - if you set **same** option directly on control or ControlGroup, 
you rewrite this default one.

### Tutorial
- [Chapter 8 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/predefined-options) describes how to use [HtmlFactory](HtmlFactory) to predefine [Options](Options) or use own [Wrappers](Wrappers)
- [Chapter 9 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/inserting-html) describes how to use [HtmlFactory](HtmlFactory) for inserting own HTML