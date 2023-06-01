**Bootstrap5FormRenderer** supports [Bootstrap 5 floating labels](https://getbootstrap.com/docs/5.2/forms/floating-labels/). 

Floating labels are supported with [TextInput](https://api.nette.org/forms/master/Nette/Forms/Controls/TextInput.html), 
[TextArea](https://api.nette.org/forms/master/Nette/Forms/Controls/TextArea.html) and [SelectBox](https://api.nette.org/forms/master/Nette/Forms/Controls/SelectBox.html). 

It works properly only if **placeholder** attribute for control is set. If you don't set it, **Bootstrap5FormRenderer** 
does it automatically, and it works.

You can set floating labels on / off (`true` or `false`):

- On every single Control by option [`floatingLabel`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#floatinglabel)
- If not set on control, by option [`floatingLabels`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#floatinglabels) on ControlGroup (sets all Controls in ControlGroup)
- If none above set, by constructor parameter [`$floatingLabels`](Constructor) for all Controls. It is `false` by default.

You can use floating labels together with input group. You should [know about z-index and height](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/css).

### Tutorial

[Chapter 3 of PersonFrom](http://bootstrap-5-form-renderer.cz/person/form/floating-labels) tutorial is about floating labels. They are then used often later in tutorial.