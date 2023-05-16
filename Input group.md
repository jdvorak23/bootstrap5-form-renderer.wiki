**Bootstrap5FormRenderer** supports [Bootstrap 5 input group](https://getbootstrap.com/docs/5.2/forms/input-group/). 
Renderer creates [more complex layout](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part), 
mainly because of [proper placing of validation feedback](http://jan-dvorak.cz/person/form/input-group-basics#input-group-validation-problem).
Layouts created by the renderer you can explore in [layout and wrappers](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#control-part) page.

Input group is set by **option** [`inputGroup`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup) on the control. 
If the input group is set on some control, all following controls are automatically added to the same [input group wrapper](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup). 
ou have to set / reset it on that following controls to change it. Input group is automatically ended at the end of the `ControlGroup`, 
or the form.

There is special mode for input groups, `inputGroupSingleMode`. It is `false` by default, and everything works like described above. 
By [constructor parameter `$inputGroupSingleMode`](Constructor), or by ControlGroup **option** [`inputGroupSingleMode`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#inputgroupsinglemode) 
can be set to `true`. In that case, **new** input group starts automatically on every control. Meanings of values of option [`inputGroup` slightly changes](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup).



