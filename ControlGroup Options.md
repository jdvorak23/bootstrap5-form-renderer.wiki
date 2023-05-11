
## Supported original options
There are five **options** on **ControlGroup** defined by DefaultFormRenderer. **Bootstrap5FormRenderer** process them too:

### label
Label for ControlGroup

| value            | comment                                                                                                                         |
|------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `null`, `false`  | Label will not be generated                                                                                                     |
| `string`         | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
| `HtmlStringable` | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |

### visual

| value   | comment                                                                     |
|---------|-----------------------------------------------------------------------------|
| `true`  | Default, will be rendered normally                                          |
| `false` | Controls in this ControlGroup will be rendered as not being in ControlGroup |

### container
Container for controls in ControlGroup

| value          | comment                                                                                         |
|----------------|-------------------------------------------------------------------------------------------------|
| `true`, `null` | Default wrapper from `$wrappers['group']['container']` will be used (ordinarily `fieldset` tag) |
| `false`        | This wrapper won't be generated                                                                 |
| `Html`         | Provided Html will be used as a wrapper                                                         |
| `string `      | Html::el($value) will be used as a wrapper                                                      |

### description
Description for ControlGroup

| value            | comment                                                                             |
|------------------|-------------------------------------------------------------------------------------|
| `null`, `false`  | By default, no description is set                                                   |
| `string`         | Will be inserted to `$wrappers['group']['description']` wrapper                     |
| `HtmlStringable` | Used instead of description. Won't have $wrappers`['group']['description']` wrapper |

### embedNext

| value   | comment                                                                                                                                                                          |
|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `false` | Default. Next group rendered normally                                                                                                                                            |
| `true`  | Next ControlGroup is rendered at the end of this [ControlGroup's container](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#container) wrapper |


## New options

New options processed by **Bootstrap5FormRenderer**

### floatingLabels
Define **floatingLabels** for given ControlGroup. Can be redefined on each control individually.

| value   | comment                                                            |
|---------|--------------------------------------------------------------------|
| `null`  | Default. Constructor parameter `$floatingLabels` used for controls |                                                
| `true`  | Set floating labels for all controls in group **on**               |
| `false` | Set floating labels for all controls in group **off**              |

### inputGroupSingleMode
Set specifically input group behaviour. Default is `false` - input groups are treated normally - you have to start it or end by hand. 
`true` - input group is started on every control automatically. More info at [control's option `inputGroup`](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup)

| value   | comment                                                                      |
|---------|------------------------------------------------------------------------------|
| `null`  | Default. Constructor parameter `$inputGroupSingleMode` used for controls     |
| `true`  | By this, input group starts on every control in `ControlGroup` automatically |
| `false` | Normal input group mode for every control in `ControlGroup`                  |

### .container

| value     | comment                                                                                                                                       |
|-----------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `string ` | Css classes added to [container](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#container) wrapper, if any |

### labelContainer
Wrapper (container) for [label](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#label), if it is a `string`

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default from `$wrappers['group']['label']`   |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .label

| value    | comment                                                                                                                                                 |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `string` | Css classes added to [labelContainer](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#labelcontainer) wrapper, if any |

### row
This option sets group level grid

| value    | comment                                                                        |
|----------|--------------------------------------------------------------------------------|
| `null`   | Default value from constructor parameter `$rows` will be used                  |
| `true`   | Grid will be on, default wrapper from `$wrappers['group']['row']` will be used |
| `false`  | Grid will be off. Group-level grid will not be generated in any way            |
| `Html`   | Grid will be on, provided Html will be used as a wrapper                       |
| `string` | Grid will be on, Html::el($value) will be used as a wrapper                    |

### .row

| value    | comment                                                                                                                           |
|----------|-----------------------------------------------------------------------------------------------------------------------------------|
| `string` | Css classes added to [row](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#row) wrapper, if any |

### col
Sets default column for group level grid. Can be changed on [every item individually](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#groupcol).

| value          | comment                                                       |
|----------------|---------------------------------------------------------------|
| `null`, `true` | Default wrapper from `$wrappers['group']['col']` will be used |
| `false`        | Default wrapper will be none wrapper                          |
| `Html`         | Provided Html will be used as a default wrapper               |
| `string`       | Html::el($value) will be used as a default wrapper            |

### .col

| value    | comment                                                                                                                           |
|----------|-----------------------------------------------------------------------------------------------------------------------------------|
| `string` | Css classes added to [col](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#col) wrapper, if any |

### descriptionContainer
Description container. Generated only if [description](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#description) is `string`

| value          | comment                                          |
|----------------|--------------------------------------------------|
| `null`, `true` | Default from `$wrappers['group']['description']` |
| `false`        | This wrapper won't be generated                  |
| `Html`         | Provided Html will be used as a wrapper          |
| `string`       | Html::el($value) will be used as a wrapper       |

### .description

| value    | comment                                                                                                                                                             |
|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `string` | Css classes added to [descriptionContainer](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/ControlGroup%20Options#descriptioncontainer) wrapper, if any |

### pseudoBefore

Insert ControlGroup-like [pseudo-element](Pseudo-element%20Options) before ControlGroup

| value                                   | comment |
|-----------------------------------------|---------|
| [`HtmlFactory`](HtmlFactory)            |         |
| `array` of [`HtmlFactory`](HtmlFactory) |         |

### pseudoAfter

Insert ControlGroup-like [pseudo-element](Pseudo-element%20Options) after ControlGroup

| value                                   | comment |
|-----------------------------------------|---------|
| [`HtmlFactory`](HtmlFactory)            |         | 
| `array` of [`HtmlFactory`](HtmlFactory) |         |

### htmlFactory

Provide own [`HtmlFactory`](HtmlFactory) instead of the default one

| value                        | comment |
|------------------------------|---------|
| [`HtmlFactory`](HtmlFactory) |         | 