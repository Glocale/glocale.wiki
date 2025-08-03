Glocale defines the following placeholder syntaxes:

```
{argument}
[lookup]
<component>
```

### {argument}

Allows you to pass in a named argument to be replaced.

#### Example

`Hello {name}!` + `{name: "John Doe"}` = `Hello John Doe!`

### \[lookup\]

Looks up the provided local key and interprets it, passing the arguments to it.

#### Example

hello: `Hello {name}!`

`[hello] How are you today?` + `{name: "John Doe"}` = `Hello John Doe! How are you today?`

### \<component\>

Allows UI frameworks to pass inline Components to be rendered.

_Not required to be supported by all libraries._

#### Example

nameInput:

```html
<input type="text" />
```

`Hello! What is your name? <nameInput>` + `{nameInput}` =

```html
Hello! What is your name? <input type="text" />
```

### Escaping

You can use `^` as an escape character.
