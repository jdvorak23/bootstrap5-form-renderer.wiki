**Bootstrap5FormRenderer** supports [Bootstrap 5 input group](https://getbootstrap.com/docs/5.2/forms/input-group/). 
Renderer creates [more complex layout](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part), 
mainly because of [proper placing of validation feedback](http://bootstrap-5-form-renderer.cz/person/form/input-group-basics#input-group-validation-problem).
Layouts created by the renderer you can explore in [layout and wrappers](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#control-part) page.

Input group is set by **option** [`inputGroup`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup) on the control. 
If the input group is set on some control, all following controls are automatically added to the same [input group wrapper](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup). 
You have to end it or set a new one on that following controls to change. Input group is automatically ended at the end of the `ControlGroup`, 
or the form.

There is special mode for input groups, `inputGroupSingleMode`. It is `false` by default, and everything works like described above. 
By [constructor parameter `$inputGroupSingleMode`](Constructor), or by ControlGroup **option** [`inputGroupSingleMode`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#inputgroupsinglemode) 
can be set to `true`. In that case, **new** input group starts automatically on every control. Meanings of values of option [`inputGroup` slightly changes](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup).

Automatic rounding of proper corners of the controls [barely works](https://github.com/twbs/bootstrap/issues/25110) with simple layout, 
with layout used by the renderer it simply not works. For base input groups, [Bootstrap's classes for rounding corners are automatically added](http://bootstrap-5-form-renderer.cz/person/form/responsive-input-group#javascript-to-round-corners), 
you do not take care(*) about. If you want to use [responsive input group](http://bootstrap-5-form-renderer.cz/person/form/responsive-input-group), 
there is (I think) no way to manage it by css, so the [javascript](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/assets/renderer.js) is 
provided to handle it.

(*) - do not forget - if you provide your [own label](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#label) or 
[description](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#description), no classes are automatically added, 
and you should add classes for rounding corners manually for that provided element, or use provided javascript.

Input group designed by **Bootstrap5FormRenderer** is quite bigger feature than [Bootstrap 5 base use](https://getbootstrap.com/docs/5.2/forms/input-group/). 
Especially responsive input group could be tool for designing modern and fully responsive froms.

### Learning input group

Input group is a big topic, there is a lot about it on wiki and tutorials. You can learn:

- Input group basic in [chapter 4 of PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/input-group-basics)
- Responsive input group in [chapter 5 of PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/responsive-input-group), with **javascript** use described
- Wrappers for instant use of responsive input group in [chapter 6 of PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/own-wrappers)
- `inputGroupSingleMode` used and explained in whole [InvoiceForm tutorial](http://bootstrap-5-form-renderer.cz/invoice/form/invoiceform)
- **option** [`inputGroup`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup) on control
- [constructor parameter `$inputGroupSingleMode`](Constructor), and **option** on ControlGroup [`inputGroupSingleMode`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#inputgroupsinglemode)
- Whole [page about layout of wrappers](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout)


