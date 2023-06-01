There are tons of [options](Options) you can make design with. Some of them are useful rarely, but still it 
would be a lot to remember.

All example forms from this chapter you can find in [short tutorial](http://bootstrap-5-form-renderer.cz/login/form/base-form).

Let's make simple example with login form.

```php
protected function createComponentLoginForm() : Form
{
    $form = new Form();
    $renderer = new Bootstrap5FormRenderer(true);
    $form->setRenderer($renderer);
    $renderer->wrappers['group']['col'] = 'div class="col-12"';
    $form->addEmail('email', 'Email')
        ->addRule($form::EMAIL)
        ->setRequired('Email is required.');
    $form->addPassword('password', 'Password')
        ->setRequired();
    $form->addSubmit('save', 'Login');
    return $form;
}
```

Assume we want it [card-like](https://getbootstrap.com/docs/5.2/components/card/), we can do in template:
```latte
<div class="card" style="max-width:400px">
    <div class="card-header">Login</div>
    <div class="card-body">
        {control loginForm}
    </div>
</div>
```

It was the easiest and most straightforward way. To explain design builders, we need some form with more options used. 
Let's make things little more complicated. There is another (tricky) way to achieve very same form design,and it would be 
better example for us:

Template is just this in **all following examples**:
```latte
{control loginForm}
```

And everything could be done by Renderer and options, we use [group level grid](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) 
not with classes `row` and `col`, but for `card-body` and margins. We use [form container](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) 
for `card` and [group label](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) for 
`card-header`:

```php
    protected function createComponentLoginForm() : Form
    {
        $form = new Form();
        $renderer = new Bootstrap5FormRenderer();
        $form->setRenderer($renderer);
        $renderer->wrappers['form']['container'] = 'div class="card" style="max-width:400px"';
        $form->addGroup('Login')
            ->setOption('row', 'div class="card-body"')
            ->setOption('col', 'div class="mb-2"')
            ->setOption('labelContainer', 'div class="card-header"')
            ->setOption('container', false);
        $form->addEmail('email', 'Email')
            ->addRule($form::EMAIL)
            ->setRequired('Email is required.');
        $form->addPassword('password', 'Password')
            ->setRequired();
        $form->addSubmit('save', 'Login')
            ->setOption('.buttonGroup', 'mt-3 !p-3 pt-3');
        return $form;
    }
```

Yes, a lot of options. Ok, there is a reference on all [ControlGroup options](ControlGroup%20Options) and [Control options](Control%20Options), 
but if you don't remember 50+ options, then you need to find almost every line of code in reference, one-by-one.

There is another big problem with this approach. We hardcoded design to form logic. But this login form could be used 
on many different places in application, or in other applications. Then, quite probably, on some places we need another design.

It is not good idea to mix logic and design together, I think today everybody knows. The easiest way is to have 
form factory only to build the form:

```php
<?php
namespace App\Forms;
use Nette\Application\UI\Form;

class LoginFormFactory
{
    public function create()
    {
        $form = new Form();
        $form->addGroup('Login');
        $form->addEmail('email', 'Email')
            ->addRule($form::EMAIL)
            ->setRequired('Email is required.');
        $form->addPassword('password', 'Password')
            ->setRequired();
        $form->addSubmit('save', 'Login');
        return $form;
    }
}
```

And then we can make our design in factory method in component where we need this form, with concrete design:

```php
protected function createComponentLoginForm() : Form
{
    $form = $this->loginFormFactory->create();
    $renderer = new Bootstrap5FormRenderer(true);
    $form->setRenderer($renderer);
    $renderer->wrappers['form']['container'] = 'div class="card" style="max-width:400px"';
    $form->getGroup('Login')
        ->setOption('row', 'div class="card-body"')
        ->setOption('col', 'div class="mb-2"')
        ->setOption('labelContainer', 'div class="card-header"')
        ->setOption('container', false);
    $form['save']->setOption('.buttonGroup', 'mt-3 !p-3 pt-3');
    return $form;
}
```

If you write 
```php 
$form->getGroup('...')->
```
IDE at least whispers you `setOption()` method. If you do
```php 
$form['save']->
```
IDE won't whisper even that.

And it's why there are **builders**>

## Use of builders

There are various builder classes:
1. [`ControlDesigner`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Designers/ControlDesigner.php) to build [Options](Options) for one Control
2. [`MultiControlDesigner`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Designers/Multi/MultiControlDesigner.php) to build [Options](Options) on more Controls all at once
3. [`GroupDesigner`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Designers/GroupDesigner.php) to build [Options](Options) for ControlGroup
4. [`PseudoDesigner`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Designers/PseudoDesigner.php) to build [Options](Options) for [pseudo-element](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Pseudo-element%20Options) (our HTML inserted to the form)

The point of using them is that **every possible option has its method, IDE will whisper you...**. If you 
are not sure, there is always comment for builder method. It describes itself, describes wrapper connected to the option 
(if any) and other essential information about. Example:
```php 
 /**
  * Set default column wrapper for control level grid
  * Works and have sense only on first control (or pseudo), where control level grid is set
  * If not set, default wrapper is taken from **$wrappers['controls']['col']**
  * Can be changed on every control individually by option 'col'
  * @param bool|Html|string|null $defaultCol option 'defaultCol'
  * @return $this
  */
 public function setDefaultColumn(null|bool|Html|string $defaultCol): static
 {
     $this->setOption('defaultCol', $defaultCol);
     return $this;
 }
```

With `MultiControlDesigner` you can choose more controls and apply the same design on them, so you save duplicate lines of code.

### Use builder to build Options

You can use any of single builders to build [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Options#class-options) and
use it for [HtmlFactory](HtmlFactory).

## Designer

You don't need to instantiate above classes. There is class [`Designer`](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/Designers/Designer.php) which does 
all the work. Let's show an example of use in our LoginForm:

```php 
protected function createComponentLoginForm() : Form
{
    $form = $this->loginFormFactory->create();
    $renderer = new Bootstrap5FormRenderer(true);
    $form->setRenderer($renderer);
    $renderer->wrappers['form']['container'] = 'div class="card mx-auto" style="max-width:400px"';
    $design = new Designer($form);
    $design->group('Login')
        ->setGrid('div class="card-body"')
        ->setColumn('div class="mb-2"')
        ->setLabelContainer('div class="card-header"')
        ->setContainer(false);
    $design('save')->setButtonGroupClasses('mt-3 !p-3 pt-3');
    return $form;
}
```

All you need is just create instance of `Designer` with form as constructor parameter, and you can start work:

```php 
$design = new Designer($form);
```

`Designer` have these methods:

### `__invoke()`

Used in most cases. You select **one or more controls** you want to design, and then design them all at once. 
You select controls by their **name**. If you want to select more of them, just divide them by a `space`:
```php
$design('email password save')->...
```
If you have [Container](https://doc.nette.org/en/forms/controls#toc-addcontainer) in form, 
you must provide **full name**, e.g. with container `$person`, and name of control `my_control`:
```php
$design('person-my_control')->...
```
You can also provide instance of control itself (only one). 
If you only need to build [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Options#class-options), leave it default (`null`). 

### `group()`

Used to select **one ControlGroup** and then design its options. You select ControlGroup by:

- **caption** you provided - `string`
- If same **caption** already exists, or if it is not scalar, Nette saves it with automatic indexed key, you can provide it - `int`
- You can provide ControlGroup instance itself - `ControlGroup`
- If you only need to build [Options](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Options#class-options), leave it default - `null`

example:
```php
$design->group('Login')->...
```

### `all()`

Used to select **more controls**. It never selects `hidden` controls. It has three parameters:

**`$onlyOfGroup`**

| value    | comment                                                                                          |
|----------|--------------------------------------------------------------------------------------------------|
| `null`   | Default. No ControlGroup chosen, **all** controls in the form selected                           |
| `string` | `$caption` of ControlGroup, all controls of that ControlGroup selected                           |
| `int`    | [Key](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Builders#group) of ControlGroup |

**`$onlyOfTypesOrClasses`**

Filters selected controls by `type`, and / or full class name. Only controls of one of that provided are selected.

You can provide `type` from option `type` on control. It's automatically added by Nette when control is created. 
You can [explore them in inheritance tree](https://github.com/jdvorak23/bootstrap5-form-renderer-web/blob/main/app/Nette%20Forms%20Controls%20tree.txt).

Or, you can provide full name of the class of the control.

You can mix these together.

| value    | comment                                               |
|----------|-------------------------------------------------------|
| `null`   | Default. This filter is not applied                   |
| `string` | One or more `type` or `className`, divided by `space` |
| `array`  | One or more `type` or `className` in the array        |

examples:
```php
$design->all(null, 'button')->...
$design->all(null, ['radio button'])->...
$design->all(null, TextArea::class)->...
$design->all('Login', ['radio', TextInput::class, 'button'])->...
```

**`$notOfTypesOrClasses`**

Filters selected controls by `type`, and / or full class name. Controls of one of that provided are filtered and **not** selected.

Very same like previous parameter.

| value    | comment                                               |
|----------|-------------------------------------------------------|
| `null`   | Default. This filter is not applied                   |
| `string` | One or more `type` or `className`, divided by `space` |
| `array`  | One or more `type` or `className` in the array        |

### static methods

It's just syntactic sugar for instantiating void builder classes to build [Options](Options) for [HtmlFactory](HtmlFactory).

- `static control()` returns new `ControlDesigner`
- `static forGroup()` returns new `GroupDesigner`
- `static pseudo()` returns new `PseudoDesigner`

Example and explanation why this implemented

```php 
return new HtmlFactory(
   (new ControlDesigner())->setGrid(false)
       ->setParentClasses('d-flex flex-column h-100')
       ->setControlClasses('flex-grow-1 textarea-default-height')
       ->setInputGroup(false)
);
// So you can do:
return new HtmlFactory(
   Designer::control()->setGrid(false)
       ->setParentClasses('d-flex flex-column h-100')
       ->setControlClasses('flex-grow-1 textarea-default-height')
       ->setInputGroup(false)
);
```

You can also provide `Options` as a optional parameter, and then your set-up is made to that provided `Options`. 
Example use - if you want to set ControlGroup options on controls, which are not in ControlGroup. Renderer has 
this `Options` in property `$defaultGroupOptions`. You can define them:
```php
Designer::forGroup($renderer->defaultGroupOptions)
    ->setColumn('div class="col-12"');
```

---

To provide one more example in our LoginForm, let's assume we want to use larger fields, we would use 
[`form-control-lg`](https://getbootstrap.com/docs/5.2/forms/form-control/#sizing):

```php 
$design('email password')->setControlClasses('form-control-lg');
// Or button included
$design->all()->setControlClasses('form-control-lg');
```

There are more tutorials on this website, builders are used everywhere, more info mainly in [PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/grids-and-options#designer)

## Tutorials

- Above-mentioned [simple LoginForm](http://bootstrap-5-form-renderer.cz/login/form/base-form)
- [Chapter 2.4 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/grids-and-options#designer) introduces `Designer` and then is used in whole rest tutorial
- [Chapter 8 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/predefined-options) describes how to use `Designer` to predefine [Options](Options) for [HtmlFactory](HtmlFactory)
- [Chapter 9 of PersonFrom tutorial](http://bootstrap-5-form-renderer.cz/person/form/inserting-html) describes how to use `Designer` to define [pseudo-element](Pseudo-element%20Options)
