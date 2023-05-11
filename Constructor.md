About constructor settings

There are 5 constructor parameters, all are boolean and have default value:

- `$rows` sets [group-level](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Layout#group-and-grid-part) grid on / off for whole form. Default value is `false`
- `$floatingLabels` sets [floating labels](Floating%20Labels) on / off for  all Controls in the form. Default value is `false`
- `$inputGroupSingleMode` sets whether every Control should be in its own input group automatically. [More info here](https://github.com/jdvorak23/bootstrap5-form-renderer/wiki/Control%20Options#inputgroup). Default value is `false`
- `$clientValidation` sets [client validation](Validation) for all controls in form on / off. Default value is `true`
- `$novalidate` if `true`, sets [`novalidate="novalidate"`](Validation) attribute to form tag. Default value is `false`
