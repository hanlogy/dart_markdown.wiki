A footnote definition consists of a label, optionally preceded by up to three spaces of indentation, followed by a colon (`:`), optional spaces or tabs(including up to one line ending), followed by a note content.

#### There cannot be whitespaces between (`]`) and (`:`)

```
Foo[^1]

[^1] : not a note
```

#### The whitespaces between (`:`) and content is optional

```
Foo[^1]

[^1]:this is a note
```

#### The leading whitespaces and trailing whitespaces will be removed from note content

```
Foo[^1]

[^1]:    bar   
```

#### The indention of each line will be removed from note content

```
Foo[^1]

[^1]:
  bar

  biz
```


#### A footnote reference cannot interrupt a paragraph

```
Foo[^1]

Bar
[^1]: This is not a footnote reference.
```

#### The continuation after a blank line needs to have an indentation with at least two whitespaces or with a tab

This example will produce two paragraphs because of the blank line.
```
Foo[^1]

[^1]: line 1

  this is a continuation of line 1
```

```
Foo[^1]

[^1]: line 1

Not part of the note
```

#### A note can start with one blank line, but the indentation is also required
```
Foo[^1]

[^1]:
  bar
```

```
Foo[^1]

[^1]:
not a note
```

```
Foo[^1]

[^1]:

  not a note
```

#### Several link reference definitions can occur one after another, without intervening blank lines
```
Foo[^one]bar[^2]

[^one]: note 1
[^2]: note 2
```

#### Directly followed block elements cannot interrupt a footnote reference
This also means a footnote reference can contain only inline elements.
```
Foo[^1]

[^1]: foo
1. bar
> biz
***
    note is continue
```

#### A footnote definition cannot be nested in other elements
```
Foo[^1]

> [^1]: not a note
```

#### It does not matter whether the footnote definitions have the same order as footnotes.
```
Foo[^1]bar[^2]

[^2]: note 2
[^3]: note 3

Biz[^3]

[^1]: note 1
```