## Unsupported original options

- Option `nextTo` is **not supported**. Now there are various ways to position controls - grids and other wrappers
- Option `class` is also **not supported**. Now you can set class to every important Html element individually through various new class options

## Supported original options

### description
Description for Control. If set as `string`:
- If **not** in input group, text will be inserted to `$wrappers['description']['item']`
- If in **input group**, text will be inserted to `$wrappers['description']['inputGroupItem']`

That can be set differently by option [descriptionItem](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#descriptionitem) 
The whole structure will be then in both cases inserted into `$wrappers['description']['container']`, 
which can be changed by option [descriptionContainer](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#descriptioncontainer). 
You can see [picture of wrappers here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#description).
None of these wrappers will be created if description is set as HtmlStringable.

| value            | comment                                                                                  |
|------------------|------------------------------------------------------------------------------------------|
| `null`, `false`  | By default, no description is set, no wrappers rendered                                  |
| `string`         | Will be inserted to wrappers as described above                                          |
| `HtmlStringable` | Used instead of textual description. **Will not** be inserted to any description wrapper |

## New options

New options processed by **Bootstrap5FormRenderer**

### floatingLabel
Defines **floatingLabel** on / off for given Control. It rewrites constructor / ControlGroup settings.

| value   | comment                                                                                                                                                                                                 |
|---------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`  | Default. Value from constructor parameter `$floatingLabels` or ControlGroup option [`floatingLabels`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#floatinglabels) |                                                
| `true`  | Set floating label **on**                                                                                                                                                                               |
| `false` | Set floating label **off**                                                                                                                                                                              |

### clientValidation
Defines **clientValidation** on / off for given Control. It rewrites constructor setting.

| value   | comment                                                                                                                                    |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------|
| `null`  | Default. Value from constructor parameter `$clientValidation` is taken                                                                     |                                                
| `true`  | Layout of wrappers for validation messages is always generated, thus everything is prepared for client side javascript validation          |
| `false` | Layout of wrappers for validation messages is generated **only** if there is server side validation **and** some message is send by server |

### .control

| value    | comment                                                                                                            |
|----------|--------------------------------------------------------------------------------------------------------------------|
| `string` | Css classes set to control element itself. Classes are set to every element, where is **name** attribute generated |

### groupCol
Sets individual column for **group level grid**. Have sense only if group level grid is on.

| value          | comment                                                                                                                                                                                                                               |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | If wrapper from [option `col`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#col) on ControlGroup is set, it will be used. If not, default wrapper from `$wrappers['group']['col']` will be used. |
| `false`        | Default wrapper will be none wrapper                                                                                                                                                                                                  |
| `Html`         | Provided Html will be used as column wrapper                                                                                                                                                                                          |
| `string`       | Html::el($value) will be used as column wrapper                                                                                                                                                                                       |

### .groupCol

| value    | comment                                                 |
|----------|---------------------------------------------------------|
| `string` | Css classes added to group level column wrapper, if any |


### row

This option sets **control level grid**

| value    | comment                                                                                                                              |
|----------|--------------------------------------------------------------------------------------------------------------------------------------|
| `null`   | Default. If previous control is in control level grid, this one will be automatically added to it (if they are in same ControlGroup) |
| `true`   | Starts new control level grid on this control. Default wrapper `$wrappers['controls']['row']` will be used                           |
| `false`  | Grid will be off. This control will not be in grid. Ends previous, if any                                                            |
| `Html`   | Starts new control level grid on this control, provided Html will be used as a wrapper                                               |
| `string` | Starts new control level grid on this control, Html::el($value) will be used as a wrapper                                            |

### .row

| value    | comment                                                 |
|----------|---------------------------------------------------------|
| `string` | Css classes added to control level grid wrapper, if any |

### defaultCol
Sets default column for **control level grid**. It has sense only on control, where control level [grid started](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#row) - 
then it rewrites default wrapper, normally taken from `$wrappers['controls']['col']`.
Column wrapper can be then changed on every control individually, by option [`col`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#col).

| value          | comment                                                          |
|----------------|------------------------------------------------------------------|
| `null`, `true` | Default wrapper from `$wrappers['controls']['col']` will be used |
| `false`        | Default wrapper will be none wrapper                             |
| `Html`         | Provided Html will be used as a default column wrapper           |
| `string`       | Html::el($value) will be used as a default column wrapper        |

### .defaultCol

Add classes to **default** column wrapper for **control level grid**. Works and have sense only on first control (or pseudo), 
where control level grid is set. If **defaultCol** is set, add classes to it (not much sense use this way).
If **defaultCol** is not set, add classes to default wrapper, which is `$wrappers['controls']['col']`

| value    | comment                                             |
|----------|-----------------------------------------------------|
| `string` | Css classes added to **defaultCol** wrapper, if any |

### col
Sets individual column for **control level grid**, if it is on.

| value          | comment                                                                                                                                                                                           |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Wrapper from `$wrappers['controls']['col']`, or, if set, wrapper from option [`defaultCol`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#defaultcol) will be used |
| `false`        | Column wrapper will be none wrapper                                                                                                                                                               |
| `Html`         | Provided Html will be used as a column wrapper                                                                                                                                                    |
| `string`       | Html::el($value) will be used as a column wrapper                                                                                                                                                 |

### .col

| value    | comment                                      |
|----------|----------------------------------------------|
| `string` | Css classes added to **col** wrapper, if any |

### buttonGroup
Is only processed on **buttons, which are not in input group** - every button is automatically added to
`$wrappers['controls']['buttons']` wrapper. If next processed control is also button (in same ControlGroup / rest controls),
it is automatically added to [this same wrapper](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part). DefaultFormRenderer does something similar.

You can set up differently by this option `buttonGroup`:

| value    | comment                                                                                                                                              |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`   | Default. If first button, inserted to new `$wrappers['controls']['buttons']` wrapper. If previous button is in button group, this one is added to it |
| `true`   | Starts new button group on this button. Default wrapper `$wrappers['controls']['buttons']` is used                                                   |
| `false`  | No button group on this button. Ends previous, if any                                                                                                |
| `Html`   | Starts new button group on this button, provided Html will be used as a wrapper                                                                      |
| `string` | Starts new button group on this button, Html::el($value) will be used as a wrapper                                                                   |

### .buttonGroup

| value    | comment                                              |
|----------|------------------------------------------------------|
| `string` | Css classes added to **buttonGroup** wrapper, if any |

### inputGroup
Defines **input group**. Processing value of this option depends on value of `inputGroupSingleMode` -
that is set by option [`inputGroupSingleMode`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#inputgroupsinglemode) 
on ControlGroup, or (if not set) on constructor parameter `$inputGroupSingleMode`. [There is layout](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part).

If `inputGroupSingleMode` is **false** (default):

| value    | comment                                                                                               |
|----------|-------------------------------------------------------------------------------------------------------|
| `null`   | Default. If previous control is in input group, this will be automatically added to it                |
| `true`   | Starts new input group on this control. Default wrapper `$wrappers['controls']['inputGroup']` is used |
| `false`  | No input group on this control. Ends previous, if any                                                 |
| `Html`   | Starts new input group on this control, provided Html will be used as a wrapper                       |
| `string` | Starts new input group on this control, Html::el($value) will be used as a wrapper                    |

If `inputGroupSingleMode` is **true**:

| value    | comment                                                                                                                                                                 |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`   | Default. New input group starts on this control. Default wrapper `$wrappers['controls']['inputGroup']` is used                                                          |
| `true`   | If previous control is in input group, this will be automatically added to it, if not, starts new input group with default wrapper `$wrappers['control']['inputGroup']` |
| `false`  | No input group on this control. Ends previous, if any                                                                                                                   |
| `Html`   | Starts new input group on this control, provided Html will be used as a wrapper                                                                                         |
| `string` | Starts new input group on this control, Html::el($value) will be used as a wrapper                                                                                      |

### .inputGroup

| value    | comment                                             |
|----------|-----------------------------------------------------|
| `string` | Css classes added to **inputGroup** wrapper, if any |

### wrapper
This option have sense only if control is in **input group**. [This wrapper is container for parent wrapper](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#control-part). 
Read carefully about string value. 

| value          | comment                                                                                                                                                                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Default. Wrapper from `$wrappers['inputGroup']['wrapper']['shrink']` or `$wrappers['inputGroup']['wrapper']['grow']` is used                                                 |
| `false`        | This wrapper won't be generated                                                                                                                                              |
| `Html`         | Provided Html will be used as a wrapper                                                                                                                                      |
| `string`       | If it is a string, renderer first tries to find own wrapper defined in `$wrappers['inputGroup']['wrapper'][$value]`. If key exists, value will be used as a wrapper. if not: |
| `string`       | Html::el($value) will be used as a wrapper                                                                                                                                   |

### .wrapper

| value    | comment                                          |
|----------|--------------------------------------------------|
| `string` | Css classes added to **wrapper** wrapper, if any |

### parent
This option always points to the control element container (if it is not null, then is omitted). Default wrapper depends 
on situation and type of control rendered.

| value          | comment                                                                                                                                                                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Default wrapper is used                                                                                                                                                      |
| `false`        | This wrapper won't be generated                                                                                                                                              |
| `Html`         | Provided Html will be used as a wrapper                                                                                                                                      |
| `string`       | Html::el($value) will be used as a wrapper                                                                                                                                   |

### .parent

| value    | comment                                         |
|----------|-------------------------------------------------|
| `string` | Css classes added to **parent** wrapper, if any |

### element
This option defines wrapper, representing control element. It has sense only on controls with items. Only works for 
[RadioList, CheckboxList](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#checkboxlist-radiolist). Also works for Checkbox, but only if it is in input group.

These classes have property `$container` used for this, but in **Bootstrap5FormRenderer** is this property **omitted!**.

Default wrapper depends on situation.

| value          | comment                                                                                                                                                                      |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Default wrapper is used                                                                                                                                                      |
| `false`        | This wrapper won't be generated                                                                                                                                              |
| `Html`         | Provided Html will be used as a wrapper                                                                                                                                      |
| `string`       | Html::el($value) will be used as a wrapper                                                                                                                                   |

### .element

| value    | comment                                          |
|----------|--------------------------------------------------|
| `string` | Css classes added to **element** wrapper, if any |

### item
This option defines wrapper, which is container for single item of RadioList, CheckboxList. Also for Checkbox, if it is in input group.

| value          | comment                                                                                                                                            |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Default wrapper is used. If not in input group - `$wrappers['control']['listItem']`. In input group - `$wrappers['control']['listInputGroupItem']` |
| `false`        | This wrapper won't be generated                                                                                                                    |
| `Html`         | Provided Html will be used as a wrapper                                                                                                            |
| `string`       | Html::el($value) will be used as a wrapper                                                                                                         |

### .item

| value    | comment                                       |
|----------|-----------------------------------------------|
| `string` | Css classes added to **item** wrapper, if any |

### .itemLabel

| value    | comment                                                                                                                                   |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `string` | Set css classes of label for every ITEM of control element. Works for CheckboxList and RadioList items labels generated by Nette classes. |

### label

Use to set own label for control. Only [HtmlStringable](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable) 
supported, any other value type will be omitted. If properly set, [$label or $caption](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#control-label-and-caption) parameter of control will be omitted, 
and this provided label will be used.

| value                                                                               | comment                                   |
|-------------------------------------------------------------------------------------|-------------------------------------------|
| [`HtmlStringable`](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable) | Sets own element instead of control label |

### .label

| value  | comment                                                               |
|--------|-----------------------------------------------------------------------|
| string | Css classes added to generated **label** wrapper. Not if provided own |

### descriptionItem

Wrapper for **textual** [description](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#control-label-and-caption). Not if description is [`HtmlStringable`](https://doc.nette.org/en/utils/html-elements#toc-htmlstringable)

| value          | comment                                                                                                                                            |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `null`, `true` | Default wrapper is used. If not in input group - `$wrappers['description']['item']`. In input group - `$wrappers['description']['inputGroupItem']` |
| `false`        | This wrapper won't be generated                                                                                                                    |
| `Html`         | Provided Html will be used as a wrapper                                                                                                            |
| `string`       | Html::el($value) will be used as a wrapper                                                                                                         |

### .description

| value    | comment                                                  |
|----------|----------------------------------------------------------|
| `string` | Css classes added to **descriptionItem** wrapper, if any |

### descriptionContainer

Wrapper for [descriptionItem](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#descriptionitem). In default `$wrappers` is `null` (not generated).

| value          | comment                                                      |
|----------------|--------------------------------------------------------------|
| `null`, `true` | Default wrapper from `$wrappers['description']['container']` |
| `false`        | This wrapper won't be generated                              |
| `Html`         | Provided Html will be used as a wrapper                      |
| `string`       | Html::el($value) will be used as a wrapper                   |

### .descriptionContainer

| value    | comment                                                       |
|----------|---------------------------------------------------------------|
| `string` | Css classes added to **descriptionContainer** wrapper, if any |

### error

Sets wrapper for every error **item** on control. [Layout is here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#feedback-messages), [more about validation here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation). 

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default wrapper is used                    |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .error

| value    | comment                                              |
|----------|------------------------------------------------------|
| `string` | Css classes added to every **error** wrapper, if any |

### errorContainer

Sets wrapper for all error [items](error). [Layout is here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#feedback-messages), [more about validation here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation).

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default wrapper is used                    |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .errorContainer

| value    | comment                                                 |
|----------|---------------------------------------------------------|
| `string` | Css classes added to **errorContainer** wrapper, if any |

### valid

Sets wrapper for [valid feedback message](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation)

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default wrapper is used                    |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .valid

| value    | comment                                              |
|----------|------------------------------------------------------|
| `string` | Css classes added to every **valid** wrapper, if any |

### validContainer

Sets wrapper for [valid](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#valid) wrapper

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default wrapper is used                    |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .validContainer

| value    | comment                                                 |
|----------|---------------------------------------------------------|
| `string` | Css classes added to **validContainer** wrapper, if any |

### feedback

Sets [valid feedback message](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Validation#server-side-validation-and-wrappers) for control.

| value    | comment                                                                                                                            |
|----------|------------------------------------------------------------------------------------------------------------------------------------|
| `null`   | Default value from `$wrappers['valid']['message']`. If it is empty string, wont't be generated, unless `$clientValidation` is true |
| `true`   | Will be always generated, with `$wrappers['valid']['message']` as message                                                          |
| `false`  | Valid feedback will not be generated, only if `$clientValidation` is true                                                          |
| `string` | Will be used as text of valid feedback message                                                                                     |

### pseudoBefore

Insert Control-like [pseudo-element](Pseudo-element%20Options) before Control. You can provide more in array.

| value                                   | comment |
|-----------------------------------------|---------|
| [`HtmlFactory`](HtmlFactory)            |         |
| `array` of [`HtmlFactory`](HtmlFactory) |         |

### pseudoAfter
Insert Control-like [pseudo-element](Pseudo-element%20Options) after Control. You can provide more in array.

| value                                   | comment |
|-----------------------------------------|---------|
| [`HtmlFactory`](HtmlFactory)            |         | 
| `array` of [`HtmlFactory`](HtmlFactory) |         |

### htmlFactory

Provide own [`HtmlFactory`](HtmlFactory) instead of the default one. It's **always** cloned by the renderer.

| value                        | comment |
|------------------------------|---------|
| [`HtmlFactory`](HtmlFactory) |         | 

### renderer

Provide own renderer for rendering of control instead of the default one. Nor renderer, nor (optionally) provided 
HtmlFactory have to be cloned. Renderer always clones it.

| value                   | comment                  |
|-------------------------|--------------------------|
| [`BaseControlRenderer`] | Instance of own renderer | 