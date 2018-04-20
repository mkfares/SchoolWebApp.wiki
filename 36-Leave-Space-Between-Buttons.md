To leave blank space between two buttons, you have multiple choices:

1. Add an html space entity **&nbsp;** between them (The semicolon is part of the character entity)

   [Short list of HTML character entities](https://www.w3schools.com/html/html_entities.asp)

   [All HTML character entities](https://dev.w3.org/html5/html-author/charref)

2. Use CSS Styles
```HTML
<input class="btn btn-right-space" value="Submit" type="button">
<input class="btn btn-right-space" value="Cancel" type="button">
```
```CSS
.btn-right-space {
    margin-right: 5px;
}
```