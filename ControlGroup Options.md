
## Supported original options
There are five **options** on **ControlGroup** defined by DefaultFormRenderer. **Bootstrap5FormRenderer** process them too:

### label
Label for ControlGroup

| value          | comment                                                                                                                         |
|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| null, false    | Label will not be generated                                                                                                     |
| string         | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
| HtmlStringable | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |

### visual

| value          | comment                                                                                                                         |
|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| true           | Default, will be rendered normally                                                                                              |
| false          | Controls in this group will be rendered as not being in ControlGroup                                                            |

### container
Container for controls in ControlGroup

| value          | comment                                                                                                                         |
|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| null, false    | Label will not be generated                                                                                                     |
| text           | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
| HtmlStringable | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |

### description
Description for ControlGroup

| value          | comment                                                                                                                         |
|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| null, false    | By default, no description is set                                                                                               |
| text           | Will be inserted to $wrappers['group']['description'] wrapper                                                                   |
| HtmlStringable | Used instead of description. Won't have $wrappers['group']['description'] wrapper                                               |

### embedNext

| value          | comment                                                                                                                         |
|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| false          | Default. Next group rendered normally                                                                                           |
| true           | Next ControlGroup is rendered at the end of this ControlGroup's container wrapper - $wrappers['group']['container']             |

| name            | value          | comment                                                                                                                         |
|-----------------|----------------|---------------------------------------------------------------------------------------------------------------------------------|
| **label**       |                |                                                                                                                                 |
|                 | null, false    | Label will not be generated                                                                                                     |
|                 | text           | It is ordinary created when creating ControlGroup, by parameter $label. Will be inserted to $wrappers['group']['label'] wrapper |
|                 | HtmlStringable | Used instead of label. **Will not** have $wrappers['group']['label'] wrapper as in DefaultFormRenderer!                         |
|                 |                |                                                                                                                                 |
| **visual**      |                |                                                                                                                                 |
|                 | true           | Default, will be rendered normally                                                                                              |
|                 | false          | Controls in this group will be rendered as not being in ControlGroup                                                            |
|                 |                |                                                                                                                                 |
| **container**   |                | Container for controls in ControlGroup                                                                                          |
|                 | true, null     | Default wrapper from $wrappers['group']['container'] will be used (ordinary fieldset tag)                                       |
|                 | false          | This wrapper won't be generated                                                                                                 |
|                 | Html           | Provided Html will be used as a wrapper                                                                                         |
|                 | string         | Html::el($value) will be used as a wrapper                                                                                      |
|                 |                |                                                                                                                                 |
| **description** |                |                                                                                                                                 |
|                 | null, false    | By default, no description is set                                                                                               |
|                 | text           | Will be inserted to $wrappers['group']['description'] wrapper                                                                   |
|                 | HtmlStringable | Used instead of description. Won't have $wrappers['group']['description'] wrapper                                               |
|                 |                |                                                                                                                                 |
| **embedNext**   |                |                                                                                                                                 |
|                 | false          | Default. Next group rendered normally                                                                                           |
|                 | true           | Next ControlGroup is rendered at the end of this ControlGroup's container wrapper - $wrappers['group']['container']             |

## New options



| name                     | value       | comment                                                                             |
|--------------------------|-------------|-------------------------------------------------------------------------------------|
| **floatingLabels**       |             | Could be redefined on each control individually                                     |
|                          | null        | Default. Constructor parameter used for controls                                    |                                                
|                          | true        | Set floating labels for all controls in group                                       |
|                          | false       | Set off floating labels for all controls in group                                   |
| **inputGroupSingleMode** |             | Set specifically input group:                                                       |
|                          | null        | Default. Constructor parameter used for controls                                    |
|                          | true        | By this, input group starts on every control automatically                          |
|                          | false       | Normal input group mode                                                             |
| **.label**               |             |                                                                                     |
|                          | string      | Css classes added to **labelContainer** wrapper, if any                             |
| **labelContainer**       |             | Label container. Generated only if **label** is text                                |
|                          | null, true  | Default from $wrappers['group']['label']                                            |
|                          | false       | This wrapper won't be generated                                                     |
|                          | Html        | Provided Html will be used as a wrapper                                             |
|                          | string      | Html::el($value) will be used as a wrapper                                          |
| **.container**           |             |                                                                                     |
|                          | string      | Css classes added to **container** wrapper, if any                                  |
| **row**                  |             | Sets group-level grid                                                               |
|                          | null        | Default value from constructor parameter $rows will be used                         |
|                          | true        | Grid will be on, default wrapper from $wrappers['group']['row'] will be used        |
|                          | false       | Grid will be off. Group-level grid will not be generated i any way                  |
|                          | Html        | Grid will be on, provided Html will be used as a wrapper                            |
|                          | string      | Grid will be on, Html::el($value) will be used as a wrapper                         |
| **.row**                 |             |                                                                                     |
|                          | string      | Css classes added to **row** wrapper, if any                                        |
| **col**                  |             | Sets default column for group-level grid. Can be changed on every item individually |
|                          | null, true  | Default wrapper from $wrappers['group']['col] will be used                          |
|                          | false       | Default wrapper will be no wrapper                                                  |
|                          | Html        | Provided Html will be used as a default wrapper                                     |
|                          | string      | Html::el($value) will be used as a default wrapper                                  |
| **.col**                 |             |                                                                                     |
|                          | string      | Css classes added to **col** wrapper, if any                                        |
| **.description**         |             |                                                                                     |
|                          | string      | Css classes added to **descriptionContainer** wrapper                               |
| **descriptionContainer** |             | Description container. Generated only if **description** is text                    |
|                          | null, true  | Default from $wrappers['group']['description']                                      |
|                          | false       | This wrapper won't be generated                                                     |
|                          | Html        | Provided Html will be used as a wrapper                                             |
|                          | string      | Html::el($value) will be used as a wrapper                                          |
| **pseudoBefore**         |             | Pseudo group-like element inserted before                                           |
|                          | HtmlFactory |                                                                                     |
| **pseudoAfter**          |             | Pseudo group-like element inserted after                                            |
|                          | HtmlFactory |                                                                                     | 