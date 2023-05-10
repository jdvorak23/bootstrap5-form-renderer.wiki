There are tons of [options](Options) you can make design with. Some of them are useful rarely, but still it 
would be a lot to remember.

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