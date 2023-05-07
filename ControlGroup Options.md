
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

| value          | comment                                                                                     |
|----------------|---------------------------------------------------------------------------------------------|
| `true`, `null` | Default wrapper from $wrappers['group']['container'] will be used (ordinarily fieldset tag) |
| `false`        | This wrapper won't be generated                                                             |
| `Html`         | Provided Html will be used as a wrapper                                                     |
| `string `      | Html::el($value) will be used as a wrapper                                                  |

### description
Description for ControlGroup

| value            | comment                                                                           |
|------------------|-----------------------------------------------------------------------------------|
| `null`, `false`  | By default, no description is set                                                 |
| `string`         | Will be inserted to $wrappers['group']['description'] wrapper                     |
| `HtmlStringable` | Used instead of description. Won't have $wrappers['group']['description'] wrapper |

### embedNext

| value   | comment                                                                                                             |
|---------|---------------------------------------------------------------------------------------------------------------------|
| `false` | Default. Next group rendered normally                                                                               |
| `true`  | Next ControlGroup is rendered at the end of this ControlGroup's container wrapper - $wrappers['group']['container'] |


## New options

New options processed by **Bootstrap5FormRenderer**

### floatingLabels
Define **floatingLabels** for given ControlGroup. Can be redefined on each control individually

| value   | comment                                                          |
|---------|------------------------------------------------------------------|
| `null`  | Default. Constructor parameter $floatingLabels used for controls |                                                
| `true`  | Set floating labels for all controls in group on                 |
| `false` | Set off floating labels for all controls in group                |

### inputGroupSingleMode
Set specifically input group behaviour. Default is `false` - input groups are treated normally - you have to start it or end by hand. 
`true` - input group is started on every control automatically

| value   | comment                                                                |
|---------|------------------------------------------------------------------------|
| `null`  | Default. Constructor parameter $inputGroupSingleMode used for controls |
| `true`  | By this, input group starts on every control automatically             |
| `false` | Normal input group mode                                                |

### .container

| value     | comment                                            |
|-----------|----------------------------------------------------|
| `string ` | Css classes added to **container** wrapper, if any |

### labelContainer
Wrapper (container) for **label**, if it is a `string`

| value          | comment                                    |
|----------------|--------------------------------------------|
| `null`, `true` | Default from $wrappers['group']['label']   |
| `false`        | This wrapper won't be generated            |
| `Html`         | Provided Html will be used as a wrapper    |
| `string`       | Html::el($value) will be used as a wrapper |

### .label

| value    | comment                                                 |
|----------|---------------------------------------------------------|
| `string` | Css classes added to **labelContainer** wrapper, if any |

### row
This option sets group level grid

| value    | comment                                                                      |
|----------|------------------------------------------------------------------------------|
| `null`   | Default value from constructor parameter **$rows** will be used              |
| `true`   | Grid will be on, default wrapper from $wrappers['group']['row'] will be used |
| `false`  | Grid will be off. Group-level grid will not be generated in any way          |
| `Html`   | Grid will be on, provided Html will be used as a wrapper                     |
| `string` | Grid will be on, Html::el($value) will be used as a wrapper                  |

### .row

| value    | comment                                      |
|----------|----------------------------------------------|
| `string` | Css classes added to **row** wrapper, if any |

### col
Sets default column for group level grid. Can be changed on every item individually

| value          | comment                                                     |
|----------------|-------------------------------------------------------------|
| `null`, `true` | Default wrapper from $wrappers['group']['col'] will be used |
| `false`        | Default wrapper will be none wrapper                        |
| `Html`         | Provided Html will be used as a default wrapper             |
| `string`       | Html::el($value) will be used as a default wrapper          |

### .col

| value    | comment                                      |
|----------|----------------------------------------------|
| `string` | Css classes added to **col** wrapper, if any |

### descriptionContainer
Description container. Generated only if **description** is `string`

| value          | comment                                        |
|----------------|------------------------------------------------|
| `null`, `true` | Default from $wrappers['group']['description'] |
| `false`        | This wrapper won't be generated                |
| `Html`         | Provided Html will be used as a wrapper        |
| `string`       | Html::el($value) will be used as a wrapper     |

### .description

| value    | comment                                                       |
|----------|---------------------------------------------------------------|
| `string` | Css classes added to **descriptionContainer** wrapper, if any |

### pseudoBefore
Insert ControlGroup-like pseudo element before ControlGroup

| value         | comment |
|---------------|---------|
| `HtmlFactory` |         |

### pseudoAfter
Insert ControlGroup-like pseudo element after ControlGroup

| value         | comment |
|---------------|---------|
| `HtmlFactory` |         | 