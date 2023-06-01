You can use your own [label](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#label) or [description](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#description)
as [HtmlStringable](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable).

You can use your own [Html](https://doc.nette.org/en/utils/html-elements) instead of any default [Wrapper](Wrappers), or 
instead of any concrete wrapper by various [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Options). 
It is good to mention, that you can provide [Html](https://doc.nette.org/en/utils/html-elements) as a wrapper, and 
it doesn't have to be empty. You can add any HTML to it. Rendered elements will be then added after that smuggled content. 
It is not very conceptual, but in some cases could be effective. 

Every provided `Html` to the renderer is always cloned.

## Inserting HTML chunks to the form

The problem with inserting own HTML somewhere is definition of that *somewhere*. **Bootstrap5FormRenderer** offers 
possibility to insert own HTML by creating [pseudo-elements](Pseudo-element%20Options). It can be ControlGroup-like, which is very simple. All wrappers 
like both grid systems are **in** ControlGroup, so ControlGroup-like pseudo-element has always fixed place. Only what 
you need set is **content** - desired Html to insert, and set up [before](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#pseudobefore) / [after](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#pseudoafter) real ControlGroup it should be rendered.

If you want to insert Html somewhere around control, it's a little more complicated. If there are wrappers like grid's 
**rows** and **columns**, **input group** or **button group**, you must specify where to insert. You have to create Control-like [pseudo-element](Pseudo-element%20Options), 
and sets its [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Pseudo-element%20Options#options-for-pseudo-elements) and / or its 
[Wrappers](Wrappers). Then you insert it [before](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#pseudobefore) / [after](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#pseudoafter) some real Control, and it will be rendered just like any other 
real Control to the wrappers **mentioned above**.

Pseudo-element is represented by instance of [HtmlFactory](HtmlFactory).

### Tutorial

[Chapter 9. of PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/inserting-html) is about inserting own HTML.


