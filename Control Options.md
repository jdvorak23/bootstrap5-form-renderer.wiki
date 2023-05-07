## Unsupported original options

- Option `nextTo` is **not supported**. Now there are various ways to position controls - grids and other wrappers
- Option `class` is also **not supported**. Now you can set class to every important Html element individually through various new class options

## Supported original options

### description
Description for Control. If set as `string`:
- If **not** in input group, text will be inserted to `$wrappers['description']['item']`
- If in **input group**, text will be inserted to `$wrappers['description']['inputGroupItem']`

The whole structure will be then in both cases inserted into `$wrappers['description']['container']`.

| value            | comment                                                                                  |
|------------------|------------------------------------------------------------------------------------------|
| `null`, `false`  | By default, no description is set                                                        |
| `string`         | Will be inserted to wrappers as described above                                          |
| `HtmlStringable` | Used instead of textual description. **Will not** be inserted to any description wrapper |