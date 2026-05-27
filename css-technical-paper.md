# CSS Technical Paper

A structured reference guide covering important CSS concepts including the Box Model, Positioning, Specificity, Responsive Design, Flexbox, Grid, Pseudo-Classes, Pseudo-Elements, and Common HTML Meta Tags.

---

# 1. Box Model

The CSS Box Model explains how every HTML element is treated as a rectangular box on a webpage.

It consists of four parts:

- Content
- Padding
- Border
- Margin

## Content

The content area contains the actual text, images, or other data inside the element.

- Width and height apply to the content area by default.
- Can be styled using colors, backgrounds, fonts, and more.

```css
width: 200px;
height: 100px;
```

## Padding

Padding is the space between the content and the border.

- Increases spacing inside the element.
- Can be applied individually to each side.

```css
padding: 10px;
```

## Border

The border surrounds the padding and content.

- Can have different widths, styles, and colors.

```css
border: 1px solid black;
```

## Margin

Margin is the space outside the border.

- Creates distance between elements.

```css
margin: 10px;
```

## Box Model Structure

```text
Margin
 └── Border
      └── Padding
           └── Content
```

---

# 2. Inline vs Block Elements

HTML elements are categorized into block-level elements and inline elements.

## Block Elements

Block elements:

- Take up the full width of their parent container.
- Always start on a new line.

### Examples

- `<div>`
- `<p>`
- `<h1>`

```html
<div>This is a block element.</div>
```

## Inline Elements

Inline elements:

- Take up only as much width as required by their content.
- Do not start on a new line.

### Examples

- `<span>`
- `<a>`
- `<img>`

```html
<span>This is an inline element.</span>
```

---

# 3. CSS Positioning

CSS positioning controls how elements are placed on a webpage.

## Relative Positioning

Relative positioning moves an element relative to its original position.

```css
.box {
  position: relative;
  top: 20px;
  left: 30px;
}
```

### Features

- Original space is preserved.
- Element shifts from its normal position.
- Useful for small adjustments.

## Absolute Positioning

Absolute positioning removes an element from the normal document flow.

```css
.box {
  position: absolute;
  top: 50px;
  left: 100px;
}
```

### Features

- Positioned relative to the nearest positioned ancestor.
- Original space is not preserved.
- Commonly used for overlays, popups, and custom layouts.

---

# 4. Common CSS Structural Classes

Structural classes help organize webpage layout and structure.

They are mainly used for:

- Page layout
- Sections
- Containers
- Alignment
- Responsive structure

## `.container`

Used to wrap the entire webpage content.

```css
.container {
  width: 90%;
  margin: auto;
}
```

### Purpose

- Centers content
- Maintains consistent width

## `.wrapper`

Wraps sections or groups of elements.

```css
.wrapper {
  padding: 20px;
}
```

## `.header`

Represents the top section of a webpage.

```css
.header {
  background: black;
  color: white;
  padding: 20px;
}
```

## `.navbar`

Represents the navigation section.

```css
.navbar {
  display: flex;
  justify-content: space-between;
}
```

## `.main`

Represents the main content area.

```css
.main {
  padding: 20px;
}
```

## `.sidebar`

Represents a side section.

```css
.sidebar {
  width: 250px;
}
```

## `.content`

Main page content section.

```css
.content {
  flex: 1;
}
```

## `.section`

Used to divide a webpage into sections.

```css
.section {
  margin-bottom: 40px;
}
```

## `.row`

Used in Flexbox or Grid layouts.

```css
.row {
  display: flex;
}
```

## `.column`

Represents columns inside a row.

```css
.column {
  flex: 1;
}
```

## `.footer`

Represents the bottom section of a webpage.

```css
.footer {
  background: #222;
  color: white;
  text-align: center;
}
```

## Example Layout Structure

```html
<div class="container">

  <header class="header">
    Header
  </header>

  <nav class="navbar">
    Navigation
  </nav>

  <div class="row">

    <aside class="sidebar">
      Sidebar
    </aside>

    <main class="content">
      Main Content
    </main>

  </div>

  <footer class="footer">
    Footer
  </footer>

</div>
```

---

# 5. Common CSS Styling Classes

Styling classes are reusable classes used to apply visual styles.

They help control:

- Colors
- Fonts
- Spacing
- Alignment
- Borders
- Buttons
- Shadows
- Layout appearance

## Text Styling Classes

### Center Text

```css
.text-center {
  text-align: center;
}
```

### Bold Text

```css
.bold {
  font-weight: bold;
}
```

### Italic Text

```css
.italic {
  font-style: italic;
}
```

### Uppercase Text

```css
.uppercase {
  text-transform: uppercase;
}
```

---

## Color Classes

### Text Color

```css
.text-primary {
  color: blue;
}
```

### Background Color

```css
.bg-dark {
  background: black;
  color: white;
}
```

---

## Spacing Classes

### Margin

```css
.m-1 {
  margin: 10px;
}
```

### Padding

```css
.p-1 {
  padding: 10px;
}
```

---

## Border Classes

### Border

```css
.border {
  border: 1px solid black;
}
```

### Rounded Corners

```css
.rounded {
  border-radius: 10px;
}
```

---

## Shadow Classes

```css
.shadow {
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}
```

---

## Display Classes

### Flexbox

```css
.d-flex {
  display: flex;
}
```

### Grid

```css
.d-grid {
  display: grid;
}
```

### Hide Element

```css
.hidden {
  display: none;
}
```

---

## Button Classes

### Button

```css
.btn {
  padding: 10px 20px;
  border: none;
  cursor: pointer;
}
```

### Primary Button

```css
.btn-primary {
  background: blue;
  color: white;
}
```

---

## Width & Height Classes

### Width

```css
.w-100 {
  width: 100%;
}
```

### Height

```css
.h-100 {
  height: 100%;
}
```

---

# 6. CSS Specificity

CSS Specificity is a priority system used by browsers to determine which CSS rule should be applied when multiple selectors target the same element.

The selector with the higher specificity value takes precedence.

## Specificity Priority Order

When selectors have the same specificity, the rule written later in the stylesheet is applied.

```text
Inline Style
ID Selector
Class / Attribute / Pseudo-class
Element Selector
Universal Selector (*)
```

## 1. Inline Style

Written directly inside an HTML element.

```html
<p style="color:red;">Hello</p>
```

### Specificity Value

```text
1000
```

---

## 2. ID Selector

Uses `#id`.

```css
#title {
  color: blue;
}
```

### Specificity Value

```text
100
```

---

## 3. Class Selector

Includes:

- `.class`
- `[attribute]`
- `:hover`

```css
.text {
  color: green;
}
```

### Specificity Value

```text
10
```

---

## 4. Element Selector

Uses HTML tag names.

```css
p {
  color: black;
}
```

### Specificity Value

```text
1
```

---

# 7. CSS Media Queries (Responsive Design)

Media Queries are used to create responsive webpages for different screen sizes.

They help websites adapt to:

- Mobile phones
- Tablets
- Laptops
- Desktops

## Syntax

```css
@media (condition) {

  selector {
    property: value;
  }

}
```

## Basic Example

```css
body {
  background: white;
}

@media (max-width: 600px) {

  body {
    background: lightblue;
  }

}
```

### Result

- Above 600px → White background
- 600px and below → Light blue background

---

## Types of Media Queries

## 1. max-width

Applies styles for smaller screens.

```css
@media (max-width: 768px) {

  .container {
    width: 100%;
  }

}
```

### Meaning

Apply styles when the screen width is 768px or smaller.

---

## 2. min-width

Applies styles for larger screens.

```css
@media (min-width: 768px) {

  .container {
    width: 80%;
  }

}
```

### Meaning

Apply styles when the screen width is 768px or larger.

---

## 3. Range-Based Query

```css
@media (min-width: 600px) and (max-width: 900px) {

  body {
    background: lightgray;
  }

}
```

### Meaning

Apply styles between 600px and 900px.

---

# 8. Flexbox and Grid

Flexbox and Grid are modern CSS layout systems used for building responsive layouts.

- **Flexbox** → One-dimensional layout system
- **Grid** → Two-dimensional layout system

---

## Flexbox

Flexbox is a one-dimensional layout system used to arrange items in rows or columns.

## Flex Container

```css
.container {
  display: flex;
}
```

## Basic Example

```html
<div class="container">

  <div class="box">1</div>
  <div class="box">2</div>
  <div class="box">3</div>

</div>
```

```css
.container {
  display: flex;
  gap: 20px;
}

.box {
  padding: 40px;
  background: lightblue;
}
```

## Main Flexbox Properties

### 1. flex-direction

Defines the direction of items.

```css
flex-direction: row;
```

### Values

- row
- column
- row-reverse
- column-reverse

---

### 2. justify-content

Aligns items horizontally.

```css
justify-content: center;
```

### Values

- flex-start
- center
- space-between
- space-around
- space-evenly

---

### 3. align-items

Aligns items vertically.

```css
align-items: center;
```

---

### 4. gap

Adds spacing between items.

```css
gap: 20px;
```

---

### 5. flex-wrap

Allows items to move onto the next line.

```css
flex-wrap: wrap;
```

---

## CSS Grid

CSS Grid is a two-dimensional layout system.

It works with:

- Rows
- Columns

## Grid Container

```css
.container {
  display: grid;
}
```

## Basic Grid Example

```html
<div class="grid">

  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>

</div>
```

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 20px;
}

.item {
  padding: 40px;
  background: lightgreen;
}
```

## Main Grid Properties

### 1. grid-template-columns

Defines columns.

```css
grid-template-columns: 1fr 1fr 1fr;
```

---

### 2. grid-template-rows

Defines rows.

```css
grid-template-rows: 100px 100px;
```

---

### 3. gap

Adds spacing between rows and columns.

```css
gap: 20px;
```

---

### 4. grid-column

Controls column span.

```css
grid-column: 1 / 3;
```

---

### 5. grid-row

Controls row span.

```css
grid-row: 1 / 3;
```

---

# 9. Common HTML Header Meta Tags

Meta tags are placed inside the `<head>` section of an HTML document.

They provide information about the webpage to:

- Browsers
- Search engines
- Social media platforms
- Mobile devices

Meta tags improve:

- SEO (Search Engine Optimization)
- Responsive behavior
- Character encoding
- Social sharing
- Browser compatibility

---

# Basic HTML Head Structure

```html
<!DOCTYPE html>
<html lang="en">

<head>

  <meta charset="UTF-8">

  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <meta name="description" content="CSS Technical Paper">

  <meta name="keywords" content="HTML, CSS, Flexbox, Grid">

  <meta name="author" content="Your Name">

  <title>CSS Technical Paper</title>

</head>

<body>

</body>
</html>
```

---

# Common Meta Tags

## 1. Character Encoding

Defines the character set used in the webpage.

```html
<meta charset="UTF-8">
```

### Purpose

- Supports special characters and symbols
- Recommended standard encoding for modern websites

---

## 2. Viewport Meta Tag

Makes the webpage responsive on different devices.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Purpose

- Ensures proper scaling on mobile devices
- Important for responsive design

---

## 3. Description Meta Tag

Provides a short description of the webpage.

```html
<meta name="description" content="CSS Technical Paper">
```

### Purpose

- Used by search engines
- Improves SEO

---

## 4. Keywords Meta Tag

Defines keywords related to the webpage content.

```html
<meta name="keywords" content="HTML, CSS, Flexbox, Grid">
```

### Purpose

- Helps describe webpage topics
- Less important in modern SEO but still commonly used

---

## 5. Author Meta Tag

Specifies the author of the webpage.

```html
<meta name="author" content="Your Name">
```

### Purpose

- Identifies webpage creator

---

## 6. Refresh Meta Tag

Automatically refreshes or redirects a webpage.

```html
<meta http-equiv="refresh" content="5">
```

### Purpose

- Refreshes page every 5 seconds

### Redirect Example

```html
<meta http-equiv="refresh" content="5; url=https://example.com">
```

---

## 7. Compatibility Meta Tag

Improves compatibility with older browsers.

```html
<meta http-equiv="X-UA-Compatible" content="IE=edge">
```

### Purpose

- Ensures latest rendering mode in Internet Explorer

---

# Open Graph Meta Tags

Used for social media sharing previews.

## Example

```html
<meta property="og:title" content="CSS Technical Paper">

<meta property="og:description" content="Learn CSS concepts including Flexbox and Grid">

<meta property="og:image" content="image.jpg">

<meta property="og:url" content="https://example.com">
```

### Purpose

- Improves appearance when shared on social platforms

---

# Favicon Link

Adds website icon in browser tabs.

```html
<link rel="icon" href="favicon.ico">
```

---

# External CSS Link

Connects external CSS files.

```html
<link rel="stylesheet" href="style.css">
```

---

# 10. Pseudo-Classes and Pseudo-Elements

Pseudo-classes and pseudo-elements are special keywords in CSS used to style elements based on their state or specific parts of an element.

- **Pseudo-class (`:`)** → Styles an element in a special state.
- **Pseudo-element (`::`)** → Styles a specific part of an element.

---

# Pseudo-Classes

Pseudo-classes are used to define the special state of an element.

## Syntax

```css
selector:pseudo-class {
  property: value;
}
```

---

## Common Pseudo-Classes

### 1. `:hover`

Applies styles when the user moves the mouse over an element.

```css
button:hover {
  background: blue;
  color: white;
}
```

### Example

```html
<button>Hover Me</button>
```

---

### 2. `:focus`

Applies styles when an input field or element gains focus.

```css
input:focus {
  border: 2px solid blue;
}
```

---

### 3. `:active`

Applies styles when an element is being clicked.

```css
button:active {
  transform: scale(0.95);
}
```

---

### 4. `:visited`

Styles links that have already been visited.

```css
a:visited {
  color: purple;
}
```

---

### 5. `:first-child`

Selects the first child element.

```css
li:first-child {
  color: red;
}
```

---

### 6. `:last-child`

Selects the last child element.

```css
li:last-child {
  color: green;
}
```

---

### 7. `:nth-child()`

Selects elements based on position.

```css
li:nth-child(2) {
  color: blue;
}
```

### Example

```css
li:nth-child(odd) {
  background: lightgray;
}
```

---

### 8. `:not()`

Selects all elements except the specified one.

```css
p:not(.special) {
  color: gray;
}
```

---

# Pseudo-Elements

Pseudo-elements are used to style specific parts of an element.

## Syntax

```css
selector::pseudo-element {
  property: value;
}
```

---

## Common Pseudo-Elements

### 1. `::before`

Inserts content before an element.

```css
h1::before {
  content: "★ ";
  color: gold;
}
```

---

### 2. `::after`

Inserts content after an element.

```css
h1::after {
  content: " ★";
  color: green;
}
```

---

### 3. `::first-letter`

Styles the first letter of text.

```css
p::first-letter {
  font-size: 32px;
  color: red;
}
```

---

### 4. `::first-line`

Styles the first line of text.

```css
p::first-line {
  font-weight: bold;
}
```

---

### 5. `::selection`

Styles highlighted text selected by the user.

```css
::selection {
  background: black;
  color: white;
}
```

---

# Difference Between Pseudo-Class and Pseudo-Element

| Pseudo-Class | Pseudo-Element |
|--------------|----------------|
| Uses single colon `:` | Uses double colon `::` |
| Styles element states | Styles specific parts of elements |
| Example: `:hover` | Example: `::before` |

---

# Conclusion

CSS provides powerful tools for designing responsive and visually appealing webpages. Understanding concepts such as the Box Model, Positioning, Specificity, Media Queries, Flexbox, Grid, Pseudo-Classes, Pseudo-Elements, and HTML Meta Tags helps developers build modern, responsive, and maintainable web layouts efficiently.

---

# References

1. W3Schools — CSS Tutorial  
    https://www.w3schools.com/css/

2. W3Schools — HTML Meta Tags  
    https://www.w3schools.com/tags/tag_meta.asp

3. CSS Tricks — Complete Guide to Flexbox  
    https://css-tricks.com/snippets/css/a-guide-to-flexbox/

4. GeeksforGeeks — CSS Tutorial  
    https://www.geeksforgeeks.org/css-tutorial/

5. GeeksforGeeks — CSS Box Model  
    https://www.geeksforgeeks.org/css-box-model/

6. GeeksforGeeks — CSS Media Queries  
    https://www.geeksforgeeks.org/css-media-queries/
