
There are two types of validation - server side and client side. Client side validation could be switched on or off. 
It needs javascript to work, everything is explained on this page.

There are two **constructor parameters** influencing client side validation:

`$clientValidation`

| value    | comment                                                                                                                                                                                   |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `true`   | Is **default**. Layout of wrappers for validation messages is always generated, thus everything is prepared for client side javascript validation                                         |
| `false`  | Layout of wrappers for validation messages is generated **only** if there is server side validation **and** some message is send by server. Use when you won't use client side validation |

It can be changed on every control differently, by option [`clientValidation`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#clientvalidation)

`$novalidate`

| value   | comment                                                                                                                                                                                                                                                                                          |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `true`  | Sets form attribute `novalidate="novalidate"`, built-in or javascript validation is off. Use when you won't use client side validation                                                                                                                                                           |
| `false` | Is **default**. Form is checked either by [browser built-in validation](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation#using_built-in_form_validation), or by [javascript](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation#quick-setup), if provided |

## Client side validation and javascript

Nette brings quite powerful workaround for client side validation. It creates `data-nette-rules` attribute to every 
control, where information about validation rules is stored. For javascript validation, there is [Nette's validation javascript](https://github.com/nette/forms/blob/master/src/assets/netteForms.js) provided. 
It evaluates `data-nette-rules` attribute and other requirements, and could show error messages. It does all the hard 
work, but then only simply shows alert with all error messages. In other words, concrete implementation of messages 
displaying is up to us - by overloading `Nette.showFormErrors` method. I provide [simple working javascript](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/assets/validation.js) for it.
It works only if both mentioned constructor parameters are set to their default value.

### Quick setup

Just let both mentioned constructor parameters on their defaults, attach [Nette's validation javascript](https://github.com/nette/forms/blob/master/src/assets/netteForms.js) and  
[provided validation javascript](https://github.com/jdvorak23/bootstrap5-form-renderer/blob/master/src/assets/validation.js). Client validation then should work.

## How it works

**Bootstrap5FormRenderer** uses these [Bootstrap 5 classes for validation](https://getbootstrap.com/docs/5.2/forms/validation/):

- `is-invalid` and `is-valid`. Very important for two achievements:
    - It does red / green borders around controls (which have `form-control` or similar classes), also create red exclamation / green tick marks in right top corner of the control.
    - They make **visible** following siblings with classes:
- `invalid-feedback` and `valid-feedback`. These classes make element `dispaly:none` by default, and this is changed only if their previous sibling has class `is-invalid` (displays `invalid-feedback`) or `is-valid` (displays `valid-feedback`).

In other words, [Bootstrap 5 validation](https://getbootstrap.com/docs/5.2/forms/validation/) system works with fact, 
that there is simple layout, and control with `is-invalid` or `is-valid` class is always previous sibling of div 
containing feedback, having class `invalid-feedback` or `valid-feedback`. Then it works. But for some cases this is not sufficient. 
There is [example with radios in Bootstrap 5 documentation](https://getbootstrap.com/docs/5.2/forms/validation/#supported-elements). 
Two radios, each with its own parent `<div class="form-check">`. Validation feedback is simply inserted to the second one. 
It works in this case, but... What if you want to use [inline radios](https://getbootstrap.com/docs/5.2/forms/checks-radios/#inline)? 
This layout wouldn't work. There are more examples, one is described in tutorial - [input group validation problem](http://bootstrap-5-form-renderer.cz/person/form/input-group-basics#input-group-validation-problem).

**Bootstrap5FormRenderer** creates sometime more complex layouts for rendering controls. One of main reasons of this are 
validation messages. The solution of previous problem is quite easy - we just need to propagate `is-invalid` or `is-valid` 
class to the element, which in our layout:
- is sibling of validation element with `invalid-feedback` or `valid-feedback` class
- and also is element, containing somewhere in its innerHTML the control itself with `is-invalid` or `is-valid` class

**Bootstrap5FormRenderer** does this automatically for server side validation, **javascript** provided for client side validation handles it too.

### Server side validation and wrappers

Let's assume **client validation is off**. Form is sent to the server, and there are errors on some controls, so it is returned validated back to the client:

**Controls with errors:**

1. Every control **with** error on it will get a class from `$wrappers['error'][.control]` - (`is-invalid` by **default**)
2. Element representing whole control of RadioList, CheckboxList or Checkbox (Checkbox only in input group) will get class `$wrappers['error'][.list]` - (`is-invalid` by **default**). If control element is set to `null` (wrapper is not generated), this class is properly propagated where needed - to child elements (list items wrappers)
3. When there is input group, it needs to be on **parent** element. Parent element gets class from `$wrappers['error'][.parent]` - (`is-invalid` by **default**)
4. Error message(s) are rendered to their container. they are [three different](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#feedback-messages) and depend on scenario. All of them have class `invalid-feedback` by **default**

That is **Bootstrap5FormRenderer**'s solution, there is always `is-invalid` class where it is needed to show element with `invalid-feedback` class properly

**Controls without errors:**

It is very similar, but there is one more thing - where to get that **valid message**? Error messages are generated by Nette, 
and you can add your owns when validating form. But there are no valid messages. With **Bootstrap5FormRenderer**, you can use **option** `feedback` on 
control, where you can define your own valid message for that control.

If option `feedback` is **not set**, default message from `$wrappers['valid']['message']` is taken, but only if it is not empty. 
If you set it to `''` empty string, no valid feedback message, nor any wrapper for it would be generated! 
It's the way how to switch this valid feedback feature of. `is-valid` class is still appended to control and element, of course.

1. Every control **without** error on it will get a class from `$wrappers['valid'][.control]` - (`is-valid` by **default**)
2. Element representing whole control of RadioList, CheckboxList or Checkbox (Checkbox only in input group) will get class `$wrappers['valid'][.list]` - (`is-valid` by **default**). If control element is set to `null` (wrapper is not generated), this class is properly propagated where needed - to child elements (list items wrappers)
3. When there is input group, it needs to be on **parent** element. Parent element gets class from `$wrappers['valid'][.parent]` - (`is-valid` by **default**)
4. If there is some valid message, either from option `feedback`, either from `$wrappers['valid']['message']`, valid message is rendered to its containers. They are [three different](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#feedback-messages) and depend on scenario. All of them have class `valid-feedback` by **default**

I kindly remind we were talking about scenario where **client validation is off**.

### Client side validation

It is very simple. When constructor parameter `$clientValidation` is `true` (it is **default** value), containers for 
error messages and for valid feedback are always generated, even if form wasn't validated by the server. They are just 
prepared for [javascript validation](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation#client-side-validation-and-javascript). The container (by **default**) have one of class `invalid-feedback` or `valid-feedback` - 
they aren't displayed, because there are no `is-invalid` or `is-valid` class on sibling yet.

Error container is always generated with one empty item. Message is then inserted by javascript upon client validation. 
Valid feedback is generated **already** with message (taken from option or **default** one as described above). In this case,  
container **will** be generated even if valid message is `''`.

## Errors on whole form

In Nette, you can add error to whole form, like:

```php
$form->addError("Some error in whole form");
```

These form errors are generated to layout as [described here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#top-part). Every single error item is inserted to 
`$wrappers['form']['errorItem']` wrapper, and they are all inserted into `$wrappers['form']['errorContainer']` wrapper. 
There are no options connected, because this is per-form setup, you can change wrappers for each form, if needed.

## Tutorial

[Chapter 7 of PersonForm tutorial](http://bootstrap-5-form-renderer.cz/person/form/validation) is about validation.