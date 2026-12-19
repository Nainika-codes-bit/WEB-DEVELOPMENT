# Web Development

## DAY01

### What is Html ?

Html stands for HyperText Markup Language. It describes the structre of a web page. Html elments tells the browser how to display the content.

### What are Elements ?

An html element is defines by a start tag, some content and an end tag.

Note - Some html elements have no content. These elements are called empty elements. Empty elements do not have an end tag.

`<tag>`content`<\tag>`

### Heading Tag

The `<h>` tag defines headings (titles and sub-titles) that you want to display on a web page. They are defined with `<h1>` to `<h6>`.

`<h1>` is for the most important heading. `<h6>` is for the least important heading.

Note - use only `<h1>` per page it represents the main topic or title.

### Paragraph Tag

The `<p>` tag defines the paragraph. It always start from a new line, and is ususally a block of text. 

Note - Browsers automatically add some white space before and after a paragraph.

### Horizontal Tag

The `<hr>` tag defines a thematic break and is used to seperate content.

Note - It's an empty tag.

### Break Tag

The `<br>` tag defines a line break.

Note - It's an empty tag.

#

## DAY02

### List Tag

The `<li>` tag is used to group a set of related items in lists.

- Ordered List - An `<ol>` tag is used to mark the list items by numbers.

- Unordered List - An `<ul>` tag is used to marks the items with bullets.

### Nested List 

A Nested List in HTML is a list inside another list.
It is used to show sub-items under a main item.

### Links

The `<a>` tag is used for hyperlinks. It allow users to click their way from page to page.

The link text is the part that will be visible to the reader. Clicking on the link text, will send the reader to the specified URL address.

### Link Attribute 

1. href - href attribute, indicates the link's destination.

2. target - target attribute, specifies where to open the linked document.

- _blank - Opens the document in a new window or tab.

### Image Tag

The `<img>` tag is used to embed an image in a web page.

### Image Attribute

1. src - Specifies the path to the image.

2. alt - Specifies an alternate text for the image.

#

## DAY03

### Relative Path 

A relative path is the path that specifies the location of a file or resource relative to the current html file.

The browser looks for resource inside the folder relative to the current html file.

### Absolute Path 

An absolute path is the complete address of a file or resource that specifies its exact location.

The complete URL specifies the 
exact location of the resource.

#

## DAY04

### Biolerplate Code

`<!DOCTYPE html>`

`<html lang="en">`

`<head>`

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>

`</head>`

`<body>`
    
`</body>`

`</html>`

### 1. `<!DOCTYPE html>`
- It tells the browser that the document uses HTML5.
- It helps the browser display the webpage in standard mode.

### 2. `<html lang="en">`
- It is the root element of an HTML document.
- `lang="en"` specifies that the language of the webpage is English.

### 3. `<head>`
- It contains information about the webpage.
- This information is not directly displayed on the webpage.
- It contains the title, meta tags, CSS links, etc.

### 4. `<meta charset="UTF-8">`
- It defines the character encoding of the webpage.
- UTF-8 supports almost all languages, numbers and special symbols.

### 5. `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- It helps make the webpage responsive on different screen sizes.
- `width=device-width` sets the webpage width according to the device width.
- `initial-scale=1.0` sets the initial zoom level to 100%.

### 6. `<title>Document</title>`
- It defines the title of the webpage.
- The title appears on the browser tab.

### 7. `</head>`
- It closes the head section.

### 8. `<body>`
- It defines the body section of the webpage.
- All visible content, such as headings, paragraphs, images, tables and links, is written inside it.

### 9. `</body>`
- It closes the body section.

### 10. `</html>`
- It closes the HTML document.
- It indicates the end of the HTML page.

#

## DAY05

### Table Tag

The `<table>` tag arrange data into rows and columns.

1. `<tr>` - Defines a row in table.

2. `<th>` - Defines a header cell in a table.

3. `<td>` - Defines a cell in a table.

4. `<caption>` - Defines a table caption.

5. `<thead>` - Groups the header content in a table.

6. `<tbody>` - Groups the body content in a table.

7. `<tfoot>` - Groups the footer content in a table.

### Table Attribute

1. border - Specifies the thickness of the border around a table and its cells.

2. colspan - Specifies how many columns a table cell should span.

3. rowspan - Specifies how many rows a table cell should span.

#

## DAY06

### Multipage Website

A Multipage Website is a website that contains multiple web pages connected through links, allowing users to navigate between different pages.

### id and classes

1. id - An id is a unique name given to an HTML element to identify it.

2. class - A class is a name given to one or more HTML elements to group them together.

#

## DAY07

### Emmet 

An emmet is a shorthand syntax used to quickly generate html code by writing short expressions.

### Form

The `<form>` tag is used to collect user input. The user input is most often sent to a server for processing.

1. `<input>` - It is used to create a field where users can enter data in an form.

2. `<label>` - It is used to define a name for an input field in an form.

### Label Attribute 

for - Connects the label with an input field using the input's id.

### Input Attribute 

1. name - It specifies the name of the input field used to identify its data when submitting a form.

2. value - It specifies the default value of an input field.

3. id - It provides a unique identifier to an input field, which can be used to connect it with a label.

5. placeholder - It displays a short hint inside an input field that tells the user what information to enter.

4. type - It specifies the type of input field.

- text - Creates a field to enter single-line text.

- email - Creates a field to enter an email address.

- password - Creates a field to enter a hidden password.

- radio - Creates a button to select one option from multiple options.

- checkbox - Creates a box that allows users to select one or more options.

- submit - Creates a button that submits the form data to the server when clicked.

#

## DAY08

### Advance Form 

1. `<fieldset>` - It is used to group related form elements together in an form.

2. `<legend>` - It is used to provide a caption or title for the `<fieldset>` element.

3. `<select>` - It is used to create a dropdown list that allows users to select an option.

- `<option>` - It is used inside the to define the available options in a dropdown list.

4. `<button>` - It is used to create a clickable button in an document to perform an action.

#

## DAY09

### Audio Tag

The `<audio>` tag is used to embed audio files in a webpage so users can play audio. It allows users to play audio using built-in controls.

### Audio Attributes 

1. controls - Display built-in audio controls such as play, pause, volume and progress bar.

### Video Tag

The `<video>` tag is used to embed video files in a webpage so users can play videos. It allows users to play, pause and control videos.

### Video Attribrute

1. controls - Display built-in audio controls such as play, pause, volume and progress bar.

### Important

 `<source>` tag - It is used inside the `<audio>` and `<video>` tags to specify the media file location and its format. It allows the browser to choose a supported media file.

### Iframe Tag

The `<iframe>` tag is used to embed another webpage or external content, inside the current webpage.

### Iframe Attributes

- src - It specifies the URL or path of the webpage or content to be displayed inside the iframe.

- allowfullscreen - It allows the embedded content to be displayed in full-screen mode.

- frameborder - It specifies whether a border should be displayed around the iframe.

#

## DAY10

### Block Elements

Block elements are the elements that always start on a new line and take up the full available width of their parent container. eg - `<div>`, `<p>`, `<h>`.

### Inline Elements

Inline elements are the elements that do not start on a new line and take up only the width required by their content. eg - `<span>`, `<a>`.

### Div

A block-level element used to group other HTML elements together and apply CSS styling to them.

### Span

An inline HTML element used to group a small part of text or other inline elements for styling or applying CSS.

#

