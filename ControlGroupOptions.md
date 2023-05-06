
## Supported options
There are five **options** on **ControlGroup** defined by DefaultFormRenderer. **Bootstrap5FormRenderer** process them too:


| name            | value          | comment                                                                                                                         |
|-----------------|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| **label**       |                |                                                                                                                                 |
|                 | null, false    | Label will not be generated                                                                                                     |
|                 | text           | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
|                 | HtmlStringable | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |
| **visual**      |                |                                                                                                                                 |
|                 | true           | Default, will be rendered normally                                                                                              |
|                 | false          | Controls in this group will be rendered as not being in ControlGroup                                                            |
| **container**   |                | Container for controls in ControlGroup                                                                                          |
|                 | true, null     | Default wrapper from $wrappers['group']['container'] will be used (ordinary fieldset tag)                                       |
|                 | false          | This wrapper won't be generated                                                                                                 |
|                 | Html           | Provided will be used                                                                                                           |
|                 | string         | Html::el($string) will be used                                                                                                  |
| **description** |                |                                                                                                                                 |
|                 | null, false    | By default, no description is set                                                                                               |
|                 | text           | Will be inserted to $wrappers['group']['description'] wrapper                                                                   |
|                 | HtmlStringable | Used instead of description. Won't have $wrappers['group']['description'] wrapper                                               |
| **embedNext**   |                |                                                                                                                                 |
|                 | false          | Default. Next group rendered normally                                                                                           |
|                 | true           | Next ControlGroup is rendered at the end of this ControlGroup's wrapper ( $wrappers['group']['container'] )                     |

## New options



| name                     | value | comment                                                    |
|--------------------------|-------|------------------------------------------------------------|
| **floatingLabels**       |       | Could be redefined on each control individually            |
|                          | null  | Default. Constructor parameter used for controls           |                                                
|                          | true  | Set floating labels for all controls in group              |
|                          | false | Set no floating labels for all controls in group           |
| **inputGroupSingleMode** |       | Set specifically input group                               |
|                          | null  | Default. Constructor parameter used for controls           |
|                          | true  | By this, input group starts on every control automatically |
|                          | false | Normal input group mode                                    |
|                          |       |                                                            |
|                          |       |                                                            |
|                          |       |                                                            |
|                          |       |                                                            |