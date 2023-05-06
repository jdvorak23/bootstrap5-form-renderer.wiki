
## Supported options
There are five **options** on **ControlGroup** defined by DefaultFormRenderer. **Bootstrap5FormRenderer** process them too:


| name            | value          | comment                                                                                                                         |
|-----------------|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| **label**       |                |                                                                                                                                 |
|                 | text           | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
|                 | HtmlStringable | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |
| **visual**      |                |                                                                                                                                 |
|                 | true           | Default, will be rendered normally                                                                                              |
|                 | false          | Controls in this group will be rendered as not being in ControlGroup                                                            |
| **container**   |                | Container for controls in ControlGroup                                                                                          |
|                 | true, null     | Default wrapper from $wrappers['group']['container'] will be get (ordinary fieldset tag)                                        |
|                 | false          | This wrapper won't be generated                                                                                                 |
|                 | Html           | Provided will be used                                                                                                           |
|                 | string         | Html::el($string) will be used                                                                                                  |
| **description** | null           | By default, no description is set                                                                                               |
|                 | text           | Will be inserted to $wrappers['group']['description'] wrapper                                                                   |
|                 | HtmlStringable | Used instead of description. Won't have $wrappers['group']['description'] wrapper                                               |
| **embedNext**   | false          | Default. Next group rendered normally                                                                                           |
|                 | true           | Next ControlGroup is rendered at the end of this ControlGroup's wrapper ( $wrappers['group']['container'] )                     |

## New options
