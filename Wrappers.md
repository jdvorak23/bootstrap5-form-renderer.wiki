There is very similar **$wrappers** array like in Nette's [DefaultFormRenderer](https://doc.nette.org/en/forms/rendering#toc-renderer). 
It is located in class **Jdvorak23\Bootstrap5FormRenderer\Wrappers**. It defines all default wrappers, classes, styles or content. 
Everything is prepared for **Bootstrap 5**. It implements ArrayAccess, you can work with it as usually:

```php
$renderer->wrappers['x']['y'] = 'div class="my-class"';
```

**$wrappers['form']** and **$wrappers['hidden']** are used once per form, so they are only setupable through changing 
their value. **All other wrappers can be individually set through some option on group or control!**



## Own Wrappers

Setting up wrappers like $renderer->wrappers['x']['y']=... is good for different setup for one form. If you need your own setup for whole project, [and you should have](css), 
just inherit *Wrappers* class, copy-paste **$wrappers** array to overload, and start make your changes to that array directly, 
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
affixes to label and description (like in DefaultFormRenderer), and default valid message. There are also three **styles** 
defined, they are needed to work without own css. How to [get rid of styles described here](css).

Most of the values are used for defining **wrappers** and **classes**. You can easily recognize which is which - 
**classes always starts with "."** :

```php
$wrappers['control']['.text'] = 'form-control'; // This is a class
$wrappers['group']['row'] = 'div class="row"'; // This is a wrapper
```

Not only wrappers, also all options, which set classes, always begin with **"."**

**When you set classes in $wrappers or through some option, you can always also subtract a class, by adding **!** before
 class**:

```php
$wrappers['control']['.all'] = 'form-control';
$wrappers['control']['.text'] = '!form-control form-control-lg'; 
```
In this case, control of type text will have class **form-control-lg** only. More useful on options.




