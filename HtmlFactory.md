There is class `HtmlFactory` in namespace `Jdvorak23\Bootstrap5FormRenderer\HtmlFactory`. It is used by 
**Bootstrap5FormRenderer** for creating HTML wrappers. It creates wrappers based on [Options](Options) and [Wrappers](Wrappers).
`HtmlFactory` is **created automatically** by the renderer, for every control or ControlGroup.

But you can create your own, and use it **instead of the default one**. Also, it **can be used as [pseudo-element](Pseudo-element%20Options)**, if you need 
insert your own HTML anywhere into the form.

It has two constructor parameters, **both are optional**. Not specified parameter is then automatically added by 
the renderer with default one upon rendering starts.

**parameter $options**

| value               | comment                                                                |
|---------------------|------------------------------------------------------------------------|
| `null`              | It is default. `Options` is not set, there is no default `Options`     |
| `ComponentDesigner` | Used mostly, `HtmlFactory` subtract `Options` from any single Designer |
| `Options`           | Directly inserted `Options`                                            |

`Options` means class `Jdvorak23\Bootstrap5FormRenderer\Options`, which is used to manage [options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Options#class-options). 
If you provide your own `HtmlFactory` with predefined `Options` to control or ControlGroup, they are used 
as **defaults**. It means, if you set **same** option directly on control or ControlGroup, you rewrite this default one.

**parameter $wrappers**

| value      | comment                                                                  |
|------------|--------------------------------------------------------------------------|
| `null`     | It is default. `Wrappers` is not set, default from renderer will be used |
| `Wrappers` | Used instead of the default one                                          |

`Wrappers` means class `Jdvorak23\Bootstrap5FormRenderer\Wrappers` which is [described here](Wrappers).

## Use

When you create your own `HtmlFactory`, you can append it to control or ControlGroup by option [`htmlFactory`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#htmlfactory). 
After that, it will be used instead of the default one. You can use same factory for more elements, don't need to clone, 
it's done automatically by the renderer.

Or you can create [pseudo-element](Pseudo-element%20Options) for inserting own Html into the form, it is also represented by `htmlFactory`.

### Tutorial
- [Chapter 8 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/predefined-options) describes how to use `HtmlFactory` to predefine [Options](Options) or use own [Wrappers](Wrappers)
- [Chapter 9 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/inserting-html) describes how to use `HtmlFactory` for inserting own HTML