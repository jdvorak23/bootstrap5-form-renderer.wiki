There is class `HtmlFactory` in namespace `Jdvorak23\Bootstrap5FormRenderer\HtmlFactory`. It is used by 
**Bootstrap5FormRenderer** for creating HTML wrappers. It creates wrappers based on [Option](Options) and [Wrappers](Wrappers).
`HtmlFactory` is **created automatically** by the renderer, for every Control or ControlGroup.

But you can create your own, and use it **instead of the default one**. Also, it **can be used as pseudo-element**, if you need 
insert your own HTML anywhere into the form.

It has two constructor parameters, **both are optional**. Not specified parameter is then automatically added by 
the renderer with default.

