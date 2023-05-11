Pseudo-elements are elements with own HTML inserted into them to add own content somewhere into the form. It can be
ControlGroup-like pseudo-element, rendered just to the place where real ControlGroup would.

Or it can be Control-like pseudo-element, which should be properly set by option to be in desired [top](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#top-part) 
and [grid](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) wrappers, 
including input group and button group.

This pseudo-element is represented by instance of class [HtmlFactory](HtmlFactory) - [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) 
and [Wrapper](Wrappers) provided to it influence how it will be rendered.

There is [builder](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Builders#use-of-builders) provided 
to help prepare options influencing pseudo-elements.

You always have to provide `content` or nothing is rendered.

Example of creating pseudo-element with builder:
```php 
$elementOptions = new PseudoDesigner();
$elementOptions->setGroupColumn('col-12')
    ->setContent(Html::el('div class="alert alert-danger"')->setText('Some message'));
$elementFactory = new HtmlFactory($elementOptions);
```
And let it render before some in-form Control:
```php 
$design('my_control')->insertHtmlBefore($elementFactory);
```

