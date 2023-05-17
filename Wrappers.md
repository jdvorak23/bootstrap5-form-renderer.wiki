There is very similar `$wrappers` array like in Nette's [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer). 
It is located in class [Wrappers](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Wrappers.php). It defines all default wrappers, classes, styles or content. 
Everything is prepared for **Bootstrap 5**. It implements ArrayAccess, you can work with it as usually:

```php
$renderer->wrappers['x']['y'] = 'div class="my-class"';
```

`$wrappers['form']` and `$wrappers['hidden']` are used once per form, so they are only setupable through changing 
their value. **All other wrappers and classes can be individually set through some option on group or control!**

Wrappers and options connected to it [are on Layout page](Layout).

## Own Wrappers

Setting up wrappers like `$renderer->wrappers['x']['y']=...` is good for different setup for one form. If you need your own setup for whole project, 
just inherit `Wrappers` class, copy-paste `$wrappers` array to overload, and start make your changes to that array directly, 
or define your own Nette's [Html](https://doc.nette.org/en/utils/html-elements) as a wrapper:

```php
use Jdvorak23\Bootstrap5FormRenderer\Wrappers;
use Nette\Utils\Html;

class MyWrappers extends Wrappers
{
    // Copy-paste whole array
    protected array $wrappers = [
        ///... Start make changes
    ];
    public function __construct()
    {
        // You can add your Html as a wrapper  
        $this->wrappers['x']['y'] = Html::el();       
    }
}
```
Then you need add Wrappers to the Renderer:
```php
$renderer = new Bootstrap5FormRenderer();
$renderer->wrappers = new MyWrappers();
$form->setRenderer($renderer);
```

## Meanings and types of values

There are four meanings of values in **$wrappers** array. There are few **content** ones - mainly automatically added 
affixes to label and description (like in DefaultFormRenderer), and [default valid message](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation#server-side-validation-and-wrappers). 
There are also three **styles** defined, they are needed to work without own css. How to [get rid of styles described here](css).

Most of the values are used for defining **wrappers** and **classes**. You can easily recognize which is which - 
**classes always starts with `.`** :

```php
$wrappers['control']['.text'] = 'form-control my-class1 my-class2'; // This is a class
$wrappers['group']['row'] = 'div class="row mb-2"'; // This is a wrapper
```

Not only wrappers, also all [options](Options), which set classes, always begin with `.`

**When you set classes in $wrappers or through some option, you can always also subtract a class, by adding `!` before
 class**:

```php
$wrappers['control']['.all'] = 'form-control';
$wrappers['control']['.text'] = '!form-control form-control-lg'; 
```
In this case, control of type text will have class **form-control-lg** only. More useful on options. Classes 
are appended from less specific to more specific, at first from wrappers and then from options. Previous example with 
switched classes would work differently:
```php
$wrappers['control']['.all'] = '!form-control form-control-lg';
$wrappers['control']['.text'] = 'form-control'; 
```
final class would be **'form-control form-control-lg'**, because first is appended less specific class for all controls, 
then for specific type="text" control. For example, control with error on it and use of **option**:
```php
$wrappers['control']['.all'] = 'form-control';
$wrappers['control']['.text'] = '!form-control form-control-sm';
$wrappers['error']['.control'] = 'is-invalid my-class !form-control-sm form-control-lg mt-3';  
//...
$control->setOption('.control', '!myclass !mt-3 mb-2')
```
Lines are in same order as classes are processed. Final class would be 'is-invalid form-control-lg mb-2'

### Types of values

**Wrappers** values in $wrappers array:

| type                                                   |                                                                                                                                      |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `null`                                                 | This wrapper will not be created. Its children will be attached to its parent.                                                       |
| `string`                                               | String will be used to create wrapper - [Html:el](https://doc.nette.org/en/utils/html-elements#toc-creating-an-html-element)($value) |
| [`Html`](https://doc.nette.org/en/utils/html-elements) | You can provide Nette's Html                                                                                                         |

**Class** could be only `string` with classes, as described above. Any other will be omitted.