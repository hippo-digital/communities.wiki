# Heading Level 1

## Heading level 2

### Heading level 3

#### Heading level 4

##### Heading level 5

###### Heading level 6

**bold text**

_italicized text_

> blockquote

1. First item
2. Second item
3. Third item

- First item
- Second item
- Third item

`code`

---

[Link referencing this page](./_test)

[Internal link](./)

[External link](https://www.google.com)

[title](https://www.example.com)

![Picture of a kitten](https://placekitten.com/300/300)

## No alt text kitten

![](https://placekitten.com/301/301)

## Intentionally blank alt text kitten

![...](https://placekitten.com/302/302)

| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        |

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

Here's a sentence with a footnote. [^1]

~~The world is flat.~~

- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

That is so funny! :joy:

H~2~O

X^2^

## Error messages for directives

### Empty include

::include

### Include something that does not exist

::include[_does-not-exist.html]

### Include something that doesnt begin with an underscore

::include[layout.html]

### Include itself

::include[_test.md]

### Include sidebar

::include[_Sidebar.md]

### Undefined directives

:undefinedTextDirective[undefinedTextDirective]

::undefinedLeafDirective[undefinedLeafDirective]

:::undefinedContainerDirective[undefinedContainerDirective]
undefinedContainerDirectiveContent
:::

## GitHub references

@NickColley

#7

[^1]: This is the footnote.

From: https://www.markdownguide.org/cheat-sheet/
