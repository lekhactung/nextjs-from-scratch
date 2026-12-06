# STAGE 2 - DAY 1

## HTML Basic

Stage 2 will turn your simple page into a structured, responsive Learning Tracker. We’ll begin with HTML, then introduce how CSS works before using it.

HTML means HyperText Markup Language:

- Hypertext refers to content connected through links.
- Markup labels content with a role, such as a heading, paragraph, list, or form.

HTML describes the structure and meaning of a document. Choosing`<h1>`tells the browser that something is a main heading. CSS controls its presentation, including size and color. [MDN introduces HTML here.](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)

The computer processes it through the browser:

```
File bytes → decoded text → HTML parser → DOM → styling and layout → painted page
```

The CPU executes the browser’s program. That program reads your HTML as input and constructs the document.

You already recognize this element:

```
<p>TO BE A REACTJS DEVELOPER</p>
```

**The whole expression is an element**. `<p>` and `</p>` are its opening and closing tags, surrounding its content.

Now let’s give your page an explicit document structure:

```
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>My Learning Tracker</title>
  </head>
  <body>
    <h1>My first page</h1>
    <p>This is my first paragraph.</p>
    <br>
    <p>TO BE A REACTJS DEVELOPER</p>
  </body>
</html>
```

Read it from the outside inward:
Part |Purpose
--|--
`<!doctype html>` |Tells the browser to use standards mode for rendering the document.
`<html>`|The root element containing the document’s other elements.
`lang="en"`| Declares English as the document’s primary human language.
`<head>`| Contains metadata: information about the document.
`<meta charset="UTF-8">` |Declares the character encoding used to represent text as bytes. Save the file using UTF-8.
`<title>`| Supplies the document title shown in the browser tab.
`<body>` |Contains the page content, including your headings and paragraphs.

`lang="en"` is an **attribute**—additional information written inside an opening tag. Here, `lang` is the attribute’s name and `en` is its value. [MDN explains document metadata and language.](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Webpage_metadata)

Notice two more things:

- Elements can contain other elements. This is nesting: your paragraphs are inside `<body>`, which is inside `<html>`.
- `<meta>` and `<br>` are **void elements**. They do not wrap content and have no closing tag.
  Update `[your HTML file]` with this structure, save it, and reload the browser.

Then change only the text inside `<title>` to My Developer Journey, save, and reload again.

## Section, Heading and List

Let’s organize your Learning Tracker using `sections, headings, and lists.`

A `<section> `groups content about one topic. Give it a heading that explains that topic:

```
<section>
  <h2>My learning goal</h2>
  <p>Become a React developer.</p>
</section>
```

Here, `<h2>` represents a section heading beneath your page’s `<h1>`. Use heading levels to express the document’s hierarchy.

When the browser parses this example, it builds these relationships in the DOM:

- `<section>` is the parent of `<h2>` and `<p>`.
- `<h2>` and `<p>` are its children.
- They are **siblings** because they share the same parent.

The tags establish those relationships. Indentation helps you see them while reading the source. Close an inner element before closing its containing element.

For your learning sequence, use an ordered list:

```
<ol>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ol>
```

`<ol>` means ordered list: the sequence matters.

`<li> `means list item.

The browser normally displays the numbering automatically. The list structure is represented in the DOM.

Now apply these pieces to `[your HTML file]`. Work inside its existing `<body>`:

1. Set the page’s `<h1>` to **My Learning Tracker.**
2. Create a section with an `<h2>` called **My learning goal**, containing your goal paragraph.
3. Create a second section with an `<h2>` called **My learning order**.
4. Inside that second section, create an ordered list containing **HTML, CSS, JavaScript, TypeScript, React, Node.js, and Next.js.**
5. Make the two sections siblings inside `<body>`.

Combine the examples yourself rather than copying a complete solution. Save, reload the page, and review your changes with:

```
git diff
```

The trailing : in your terminal looks like Git’s `pager`—a viewer for longer output. If it’s still open, press **q** to return to PowerShell. You can display a diff directly with:

```
git --no-pager diff
```

After adding the paragraph, save and reload the page. Check that your goal appears under its heading and that all seven topics appear in the numbered list.

Then record this project milestone:

```
git add index.html
git commit -m "Add learning tracker structure and topics"
git status
```

## Hyperlinks

Next, let’s add **hyperlinks**—elements that let users navigate to another resource.

HTML uses **the anchor element**, `<a>`, for links. Here’s one inside a list item:

```
<li>
    <a href="https://react.dev/learn">React documentation</a>
</li>
```

Read it in parts:
Part |Purpose
--|--
`<a>` |Creates the anchor element.
href | An attribute specifying the destination URL.
"https://react.dev/learn"| The attribute’s value: where to navigate.
React documentation| The visible, clickable text.
`</a>` |Closes the anchor element.

When the browser parses this markup, it creates an anchor in the DOM and stores its destination. Activating the link tells the browser to navigate to that URL. This navigation behavior is built into the browser.

By default, the destination opens in the same tab. The browser’s **Back** button returns you to your tracker. Use descriptive link text so people can understand the destination

Now add a third section to `[your page]`:

1. Give it an `<h2>` named **Learning resources.**
2. Inside it, create a `<ul>`—an **unordered list**. This suits a collection of resources whose sequence isn’t important. It uses `<li>` items just like your ordered list.
3. Add these three resources, with each anchor inside its own `<li>`:
   - [MDN web development lessons](https://developer.mozilla.org/en-US/docs/Learn_web_development)
   - [React documentation](https://react.dev/learn)
   - [Node.js introduction](https://nodejs.org/learn/getting-started/introduction-to-nodejs)

Use each page’s address as its href value.()

Save and reload. Test each link, then return using Back. Also try pressing Tab to focus a link and Enter to follow it.

## Navigation

Next, we’ll add navigation within your page.

An `id` **attribute** identifies one element. Its value must be unique within the document. For example, change your goal section’s opening tag to:

```
<section id="goal">
```

Now you can link to it using:

```
<a href="#goal">My goal</a>
```

The `#goal` part is a **URL fragment**. When you activate this link, the browser finds the element whose `id` is `goal` and brings it into view. The destination’s spelling must match the ID

Notice the distinction:

- `id="goal"` names the destination element.
- `href="#goal"` points to that destination.
  Each ID belongs to one element on the page.

Group your navigation links inside `<nav>`, which identifies a navigation area. You can place a list inside it.

```
<nav>
    <ul>
        <li><a href="#goal">My goal</a></li>
    </ul>
</nav>
```

Apply this to `[your page]`:

1. Give your three existing sections these IDs:
   Section| ID
   --|--
   My learning goal |goal
   My learning order |order
   Learning Resources |resources
2. Put a `<nav>` immediately after your `<h1>.`
3. Extend the example to include links to all three sections.
4. Save, reload, and test each navigation link.
   Watch the address bar: it should end with` #goal`, `#order`, or `#resources`. A short page may have little visible scrolling, so check the fragment too.

## Semantic regions

Next, we’ll organize the page into semantic regions. “Semantic” means the elements describe the purpose of their contents.

| Element    | Purpose in your tracker                                      |
| ---------- | ------------------------------------------------------------ |
| `<header>` | Introductory content: your page heading and navigation.      |
| `<main>`   | The page’s primary content: your three learning sections.    |
| `<footer>` | Closing information, such as a short note about the project. |

The browser creates DOM elements for these tags. Their meanings also help assistive software, such as screen readers, identify the page’s major regions.

Remember the distinction:` <head>` **contains document metadata**; `<header>` **contains introductory content inside** `<body>.`

Your simplified DOM structure should become:

```
body
├── header
│   ├── h1
│   └── nav
├── main
│   ├── section: learning goal
│   ├── section: learning order
│   └── section: learning resources
└── footer
    └── p
```

Apply this to `[your file]`:

1. Create a `<header>` inside `<body>`. Move your existing `<h1>` and complete `<nav>` into it. This brings the navigation to the top.
2. After `</header>`, create one `<main>` containing all three existing sections.
3. After `</main>`, add:
   `<footer>`
   `<p>`Built while learning web development.`</p>`
   ` </footer>`
4. Make `<header>`, `<main>`, and `<footer>` siblings directly inside `<body>`.
   Save, reload, and test your navigation links again after moving the elements.

Record this milestone before the next edit:

```
git add index.html
git commit -m "Add learning resources, navigation, and page landmarks"
```

## Text inputs and lable

Next, we’ll introduce **text inputs and labels**—the beginning of your task-entry interface.

An `<input>` is a browser-provided control for receiving user input. With `type="text"`, it creates a single-line text field. The browser supplies its text-editing behavior.

```
<label for="task-title">Task title</label>
<input id="task-title" type="text">
```

Read the connection carefully:
Part| Meaning
--|--
`<label>`| Provides a human-readable description of the field.
for="task-title"| Associates the label with the control having that ID.
id="task-title" |Identifies this particular input.
type="text" |Selects a single-line text field.

`<input> `is a `void element`, so it has no closing tag.

The matching **for** and **id** values establish a connection in the document. Clicking the label focuses the input—making it ready for typing. That association also helps screen readers identify the field’s purpose

When you type, the browser updates the input’s current value. **Typing into the field does not rewrite your saved HTML file.**

Apply this to `[your page]`:

1. Add a fourth section inside `<main>`.
2. Give it an `<h2>` named Practice tasks, with id="tasks".
3. Add the label and input shown above beneath that heading.
4. Add a navigation item pointing to #tasks.
5. Save and reload. Click Task title, then type Learn semantic HTML.

This step builds the input interface. We’ll add task-creation behavior during JavaScript.

## Checkboxes

Next, let’s add checkboxes for marking tasks complete.

Changing an input’s `type` tells the browser which control to create. With `type="checkbox"`, the browser supplies checked/unchecked behavior—including mouse and keyboard interaction.

Here is one task-list item:

```
<li>
    <input id="task-structure" type="checkbox" checked>
    <label for="task-structure">Build the HTML structure</label>
</li>
```

The new attribute, `checked`, sets the checkbox’s default state.

It is a `boolean attribute`, representing true or false:

- Present: checked by default.
- Absent: unchecked by default.

To make the default unchecked, remove the attribute

When someone activates the checkbox, the browser updates its current checked state. That interaction does not rewrite your saved HTML source.

In `[your page]`, add a `<ul>` below the text input in the Practice tasks section. Build these items:

| Task                        | Default state |
| --------------------------- | ------------- |
| Build the HTML structure    | Checked       |
| Add learning-resource links | Checked       |
| Style the tracker with CSS  | Unchecked     |

Give each checkbox its own unique ID and a matching label. Use the example to construct the other two items yourself.

Save and reload. Test clicking both the boxes and their labels. You can also `Tab` to a checkbox and press `Space` to toggle it.

## Form and submit form

The final task-entry structure before CSS is a form and submit button.

A `<form>` groups controls for collecting and submitting information. The browser associates its inputs with that form and can collect their` names and current values` when it is submitted.

Replace your existing text-input pair with:

```
<form id="task_form">
    <label for="task_input">Enter a new task:</label>
    <input id="task_input" name="title" type="text">
    <button type="submit" disabled>Add task</button>
</form>
```

The input now has two identifiers with different jobs:
Attribute |Purpose
--|--
`id="task_input"`| Identifies the element and connects it to its label.
`name="title"` |Names the data field used in form submission.

For example, entering `Learn CSS` would provide a field named title with the value **Learn CSS.**

The button introduces two attributes:

- `type="submit"` makes it a button for submitting its associated form.
- `disabled` makes it inactive. This is a boolean attribute, using the presence/absence rule you learned with `checked`.

We’re leaving the button disabled while building the interface. During JavaScript, we’ll enable it and implement adding tasks to your list.

In `[your file]`:

1. Put this form beneath the Practice tasks heading.
2. Place your existing `<ul id="task_list">` after the closing `</form>`, inside the same section.
3. Save and reload. Check that you can type, the button is inactive, and the existing checkboxes still toggle.

# CSS Basics

We’re now beginning the CSS part of Stage 2.

CSS means Cascading Style Sheets. It describes presentation: colors, fonts, spacing, and layout. A stylesheet is a collection of styling rules. The cascade determines which declaration wins when multiple declarations apply to the same property.

The browser processes CSS as text, just as it processes HTML. It parses the rules into the `CSS Object Model—CSSOM`, then uses them with the DOM to determine the page’s appearance.

![](./assets/mermaid-diagram.png)
The CPU executes the browser’s styling and rendering code; your CSS supplies the rules it processes. This is a simplified view of the [browser’s rendering pipeline.](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/Critical_rendering_path)

Here is your first CSS rule:

```
h1 {
   color: blue;
}
```

Read each part:
Part |Meaning
--|--
h1 |A **selector** matching` <h1>` elements.
{ ... }| The **declaration block** containing styling instructions.
color |The **property** controlling text color.
blue |The property’s **value**, here a named color.
color: blue;| One complete **declaration**. The colon separates property and value; the semicolon ends it.

Now connect a stylesheet to your tracker:

1. Create this text file beside your HTML file:

```
   /YOURPATH\styles.css
```

2. Write the `h1` rule above into it.
3. Inside the `<head>` of `[your HTML file]`, add:

```
   <link rel="stylesheet" href="styles.css">
```

`<link>` is a **void element**. `rel="stylesheet"` identifies the resource’s relationship to the document. `href="styles.css"` locates it relative to your HTML file—in this case, the same folder.

4. Using the same pattern, write another CSS rule yourself that makes all `<h2> `headings **green**.

Save and reload, then record this milestone:

```
git add index.html style.css
git commit -m "Add task controls and heading styles"
```

This stages both the HTML and CSS files before recording their versions together.

## Selector pattern

Next, let’s learn selectors: patterns the browser matches against DOM elements to decide which styling rules apply.
Selector |Matches
--|--
`h2` | All `<h2>` elements—a type selector.
`.goal-text` | Elements with `class="goal-text"`—a class selector.
`#goal` | The element with i`d="goal"`—an ID selector.

A **class** is a reusable label you assign to elements. Multiple elements can share a class; each ID must be unique within the document

Add a class to your existing goal paragraph in `index.html`

```
<p class="goal-text">TO BE A REACTJS DEVELOPER</p>
```

Then add this rule to `style.css`

```
.goal-text {
    color: purple;
}
```

The browser checks which elements have that class and applies the declaration to matching elements. The dot belongs to the CSS selector; the HTML class value is simply `goal-text`.

Now practice an ID selector yourself:

1. Target your existing heading with id="goal".
2. Give it this declaration:

```
   font-style: italic;
```

> This makes its text slanted.

Save both files and reload. You should see:

- The goal paragraph in purple.
- The goal heading still green, now also italic.
- Other section headings green with their normal font style.

**CSS resolves declarations separately for each property**. One element can receive styling from several matching rules.

What happens when two matching rules assign different colors?

The browser considers specificity—a weight determined by the selector. For the simple, ordinary rules in your stylesheet:

```
ID selector → class selector → type selector
```

Higher specificity takes priority. When competing declarations otherwise have equal priority and specificity, the later declaration wins.

Let’s test specificity in `style.css`

Update your existing `#goal `rule:

```
#goal {
    color: navy;
    font-style: italic;
}
```

Move that complete rule above your existing h2 rule.

Save and reload.

The goal heading should become navy and italic, while the other section headings stay green.

Although `h2 { color: green; }` now appears later,` #goal` has greater specificity and wins for that heading’s color.

## Source order

Next, test **source order**—the order declarations appear in the stylesheet.

When competing declarations have equal priority and specificity, the later declaration wins. Two ordinary `h2` rules in your stylesheet meet those conditions

Temporarily append this to the bottom of `style.css`

```
h2 {
    color: purple;
}
```

Save and reload. Then move that purple rule above your existing green h2 rule and reload again.

Compare the results:
Order of the two h2 rules |Goal heading |Other `<h2>` headings
--|--|--
Green, then purple| Navy| Purple
Purple, then green| Navy| Green

The goal heading remains navy because its matching `#goal` rule has greater specificity. For the other headings, the identical `h2` selectors tie, so source order decides their color.

After testing, remove the temporary purple `h2` rule.

## Inheritance

For an inherited property such as `color`, a child normally uses its parent’s computed value when it has no value established directly on itself. The browser follows the DOM’s parent–child relationships.

Add this to `[style.css]`

```
#task_list {
    color: teal;
}
```

Your task labels should become teal through this chain:

`ul#task_list` → each `<li>` → its `<label>`

Now give one child its own color:

1. In `[index.html]`, find the list item containing **Style the tracker with CSS**.

2. Add a class to that item’s opening tag:
   ```
   <li class="next-task">
   ```
3. Write a `.next-task` rule yourself tha=t sets `color` to `purple`.

The third list item will use its own purple color, and its label will inherit that value.

**Why doesn’t the parent’s ID selector beat the child’s class selector?** They target different elements. Specificity compares competing declarations for the **same element**. Here, the child’s own color takes precedence over inheriting its parent’s color.

After saving and reloading, expect:

- First task label: **teal**
- Second task label: **teal**
- Third task label: **purple**

## CSS Box Model

Next is the **CSS box model**. The browser lays out elements such as your `<section>` elements as rectangular boxes with four areas:

- **Content**: the text, controls, and other content.
- **Padding**: space between the content area and border.
- **Border**: the edge surrounding the content and padding.
- **Margin**: space outside the border

These conceptual layers run from outside to inside:
![](<./assets/mermaid-diagram(1).png>)

After resolving CSS declarations, the browser’s **layout engine** uses these measurements to calculate box sizes and positions. Painting then draws their contents, backgrounds, and borders.

With content-box sizing, an assigned width describes the content area. For example:

```
Content width:             200px
Left and right padding:  +  32px  (16px each)
Left and right borders:  +   4px  (2px each)
Border-box width:          236px
```

Margins sit outside that width. The `box-sizing` property controls how assigned dimensions are interpreted; we’ll explore its alternative next

Now let’s turn your four learning sections into **panels**, applying your knowledge of reusable classes.

In `[index.html]`, add this class to each section’s opening tag:

```
   <section class="panel">
```

Then add to `[style.css]` :

```
   .panel {
      padding: 16px;
      border: 2px solid gray;
      margin-bottom: 16px;
   }
```

Read the declarations:

| Declaration            | Effect                                       |
| ---------------------- | -------------------------------------------- |
| padding: 16px          | Adds inside space on all four sides.         |
| border: 2px solid gray | Creates a 2px-thick, continuous gray border. |
| margin-bottom: 16px    | Adds outside space below the panel.          |

`px` **means CSS pixels**, a unit used for layout. Padding, borders, and margins do not inherit by default.

Save both files and reload. You should see four bordered sections with space inside them and gaps between them.

Then change only the padding from **16px** to **24px** and observe how the inside space grows while the bottom margin remains **16px**.

## box-sizing

Next, let’s explore `box-sizing`, which controls what an assigned width or height includes.

| Value         | What width includes                                       |
| ------------- | --------------------------------------------------------- |
| `content-box` | The content area. Padding and borders add to the outside. |
| `border-box`  | Content, padding, and borders together.                   |

Margins remain outside both measurements.

We’ll use one panel as a sizing experiment.

In `[index.html]`, give only the first section a second class:

```
   <section class="panel sizing-demo">
```

An element can have multiple classes separated by spaces. This section now matches both `.panel` and `.sizing-demo`.

Adding this to `[style.css]` :

```
   .sizing-demo {
      width: 200px;
      box-sizing: content-box;
   }
```

Save and reload. Using your current padding and border:

```
200px content + 32px padding + 4px borders = 236px
```

Now change just:

```
   box-sizing: border-box;
```

Reload again. The whole border box now fits inside the assigned 200px, leaving less room for content:

```
200px total − 32px padding − 4px borders = 164px content
```

| Mode        | Content width | Border-box width |
| ----------- | ------------- | ---------------- |
| content-box | 200px         | 236px            |
| border-box  | 164px         | 200px            |

The browser performs this calculation during layout. Text may wrap differently as its available content width changes.

## flexible and centered

The **viewport** is the browser’s visible page area. When its width changes, the browser recalculates layout. Your block-level sections can use the available width, while a maximum width prevents the page from becoming excessively wide.

Add this to `[style.css]`:

```
   body {
      max-width: 900px;
      margin: 0 auto;
      padding: 16px;
   }
```

Here’s how the browser interprets it:

| Declaration      | Meaning                                                                            |
| ---------------- | ---------------------------------------------------------------------------------- |
| max-width: 900px | Caps the body’s content width at 900px. It can still become narrower.              |
| margin: 0 auto   | Sets top/bottom margins to zero and lets the browser calculate left/right margins. |
| padding: 16px    | Adds inside space around the page’s content.                                       |

When spare horizontal space exists, the automatic margins share it equally, centering the body. See MDN’s explanations of [maximum width](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/max-width) and [margin shorthand](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin).

Because you’re using **content-box**, the maximum body width including padding is:

```
900px content + 16px left padding + 16px right padding = 932px
```

Now make your first panel flexible too. Inside `.sizing-demo`, change:

```
width : auto
```

Use this alongside your active `box-sizing: content-box`. For this normal block box, `auto` lets the browser calculate a width that fits the available space, accounting for padding and borders.

Save and reload, then resize your browser:

- Wide window: the page has a capped width and sits centrally.
- Narrow window: the page becomes narrower, with text wrapping as needed.
- The first panel should now fit the page like the other panels.

## Flexbox

Next is **Flexbox**, a CSS layout system for arranging elements along a row or column.

When you set `display: flex` on a parent, it becomes a flex container. Its direct children become flex items. The browser then uses its Flexbox layout algorithm to size and position those children

For your menu:

- **Container**: the `<ul>` inside `<nav>`.
- **Items**: its four direct `<li>` children.
- **Default** direction: a row in your page’s left-to-right layout.

Add this to `[style.css]`

```
nav ul {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
    list-style: none;
    padding: 0;
    margin: 0;
}
```

The selector `nav ul` introduces a descendant selector. Its space means “match `<ul>` elements inside a `<nav>` ancestor.” This targets your navigation list

Read the declarations:

| Declaration     | Effect                                                                  |
| --------------- | ----------------------------------------------------------------------- |
| `display: flex` | Makes the list a flex container.                                        |
| `flex-wrap:`    | wrap Allows items to continue onto additional rows when space runs out. |
| ` gap: 16px`    | Adds space between items and between wrapped rows.                      |
| `list-style:`   | none Removes the list markers.                                          |
| `padding: 0 `   | Removes the list’s default indentation.                                 |
| `margin: 0`     | Removes its default outside margins.                                    |

The list-marker setting is documented in [MDN’s list-style reference.](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/list-style)

Save, reload, and resize your browser:

- In a wide window, the menu links should sit in one row.
- In a narrow window, they should wrap onto more rows.
- Your learning-order, resource, and task lists should retain their existing layouts.
  Finally, use your existing CSS knowledge to add 16px of bottom margin to `<nav>`, separating the menu from the panels.

## Flexbox distribute unused space

Your menu uses the default `flex-direction: row`. In your English page, its main axis runs horizontally, from left to right. The property `justify-content` controls how items are positioned along that axis.

The browser calculates the items’ sizes and gaps, then distributes any remaining space according to this property.

| Value           | Result in your menu                                                        |
| --------------- | -------------------------------------------------------------------------- |
| `flex-start`    | Links group at the left.                                                   |
| `center`        | Links group in the center.                                                 |
| `space-between` | First and last links reach opposite edges; extra space goes between links. |

Add this declaration inside your existing `nav ul` rule:

```
justify-content: center;
```

Save and refresh with a wide browser window. The links should move toward the center while retaining their 16px gaps.

Then replace that declaration with:

```
justify-content: space-between;
```

The links should spread across the available width. Your `gap: 16px` still provides spacing; space-between distributes additional room between them.

Try narrowing the window too: each wrapped row distributes its own available space.

Now we’ll use `align-items` to align elements of different heights.

Flexbox has two axes. With your current default row direction:
Axis| Direction on your page| Property
--|--|--
Main axis| Horizontal |`justify-content`
Cross axis| Vertical |`align-items`

The cross axis runs perpendicular to the main axis. These directions change when you change flex-direction.

Your task form already contains three direct children: a label, an input, and a button. Making the form a flex container turns those three elements into flex items.

Add this to `[style.css]`

```
#task_form {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
}

#task_input {
    padding: 8px;
}
```

You already know the first three declarations. The new one, `align-items: center`, centers each item vertically within its flex row.

The input’s padding makes its box taller, helping you see the alignment. During layout, the browser calculates the items’ sizes, determines the row’s height, and positions each item within it.

Save and refresh with a wide browser window. The label and button should sit around the vertical middle of the taller input.

Then try this temporary change:

```
align-items: flex-start;
```

The items should align at the top of the row instead.

## fonts, text size, and line spacing.

Let’s make your tracker easier to read with **fonts, text size, and line spacing.**

A font contains data describing character shapes and measurements. The browser uses that data to measure text, work out where lines wrap, and draw the characters.

We’ll introduce three CSS properties:
Property |Purpose
--|--
`font-family`| Chooses the font used to display text.
`font-size` |Controls the text size.
`line-height` |Controls the height allocated to each line of text.

For example:

```
font-family: Arial, sans-serif;
```

The comma separates font choices. The browser tries Arial first; sans-serif provides a fallback category if needed.

You’ve already used `px`. Now meet `rem`, a unit based on the font size of the root element—your `<html>` element.

If the root font size is 16px:
Value| Calculation| Result
--|--|--
`1rem` |1 × 16| 16px
`1.25rem` |1.25 × 16| 20px
`2rem` |2 × 16| 32px

The root size is commonly `16px`, but browser settings can change it. 1rem means one root font size, rather than always meaning `16px`

A unitless `line-height` works as a multiplier:

```
line-height: 1.5;
```

For text sized `16px`, that gives a line height of `24px`. That is the total line height, not an additional `24px` **gap**.

Update your existing body rule in `[style.css]` to:

```
body {
    max-width: 900px;
    margin: 0 auto;
    padding: 16px;
    font-family: Arial, sans-serif;
    font-size: 1rem;
    line-height: 1.5;
}
```

Save and refresh. Notice the letter shapes and spacing in your learning-order list.

Then temporarily change `font-size` to `1.25rem`. The text should grow, and the unitless line height should scale with it.

Now let’s make your form controls use those same font settings.

You’ve already seen inheritance with text color. Font properties also normally inherit, but browsers give some form controls their own default font styles. This can make input and button text look different from nearby labels.

Add this rule:

```
input,
button {
    font: inherit;
}
```

There are two new ideas here.

**The comma creates a selector list.** The browser applies this rule to every matching `input` and every matching `button`. Writing selectors on separate lines simply makes the list easier to read.

`font: inherit` takes font settings from the parent. `font` is a shorthand covering several properties, including `font-family`, `font-size`, and `line-height`. Using `inherit` makes those settings come from the element’s parent.

In your page:

1. The form receives the font settings inherited through its ancestors from `body`.
2. Your new rule tells its input and button to inherit the form’s font settings.
3. The browser uses those settings when laying out and drawing their text.
   This also means future font changes can flow through the page without repeating the same values in several rules.

Try this experiment:

1. Add the rule, save, and refresh.
2. Type a few words into the task input and compare their size with the label.
3. Temporarily change the body’s `font-size` to `1.25rem`. The label, input text, and button text should grow together.
4. Restore `font-size`: `1rem`;.

## responsive design

Now we’ll begin **responsive design**: making a page adapt to the space available on different devices.

The **viewport** is the browser’s area for displaying a webpage. Before calculating the layout, the browser needs to know how wide that area is.

On phones, a browser may use a wide virtual viewport and shrink the resulting page to fit the screen. This helps older desktop layouts fit, but can make their text tiny.

We can give the browser viewport instructions through HTML metadata.

In `[index.html]`, add this inside `<head>`, immediately after your charset declaration:

Here’s what each part means:
Part| Meaning
--|--
name="viewport"| Identifies this as viewport metadata.
width=device-width| Requests a viewport matching the device’s width in CSS pixels.
initial-scale=1 |Sets the initial zoom scale to 100%.

A **CSS pixel** is a layout measurement; it does not necessarily equal one physical screen pixel.

This metadata establishes the viewing width. Your existing `max-width`, automatic widths, and Flexbox wrapping then help the content fit that space.

Try it in **Chrome**:

1. Save the HTML file and open your page.
2. Press F12 to open DevTools.
3. Click the phone/tablet icon named Toggle device toolbar.
4. Choose Responsive from the dimensions dropdown.
5. Set the width to 375, then refresh.
6. Compare that with widths of 768 and 1024.

This simulates different viewing sizes on your computer.

Watch how the menu links and form controls wrap as the available space changes.

## media queries

Now let’s introduce **media queries**: conditions that control when a group of CSS rules applies. We’ll use the viewport’s width as our condition.

Your form currently uses a row layout and wraps when needed. We’ll deliberately switch it to a full-width vertical layout when the viewport is **600 CSS pixels** wide or narrower.

Add this at the bottom of `[style.css]`, outside your existing rules:

```
@media (max-width: 600px) {
    #task_form {
        flex-direction: column;
        align-items: stretch;
    }
}
```

Here’s how the browser reads it:
Part| Meaning
--|--
`@media`| Starts a conditional group of CSS rules.
`(max-width: 600px)`| Checks whether the viewport width is at most `600px`.
`#task_form` |Selects your task form when that condition matches.
`flex-direction: column`| Arranges its items vertically.
`align-items: stretch` |Lets the items with automatic widths stretch across the form.

Remember the Flexbox axes: changing to `column` makes the main axis vertical and the cross axis horizontal. Consequently, `align-items` now controls horizontal alignment.

The earlier form rule still supplies `display: flex`, wrapping, and the 8px gap. This new rule changes particular properties while its condition matches. Its later position lets `align-items: stretch `override your earlier `align-items: center`.

The width where we choose to change the layout is called a breakpoint. We chose `600px` for this exercise; it measures the available viewport width, so resizing a desktop browser works too.

Save, refresh, and test:
Viewport width |Expected form layout
--|--
`375px`| Vertical, with stretched controls
`600px` |Vertical, with stretched controls
`601px` |Original row layout, with wrapping available
`1024px`| Original row layout

After loading your saved change, resizing should update the layout automatically.

## CSS Grid

Grid arranges elements in **rows and column**s. It’s useful for your four tracker panels: on a wide screen, we can display them in two columns.

When you apply `display: grid` to `<main>`, it becomes a `grid container`. Its four direct child sections become `grid items`. The browser calculates the columns, places the sections in their HTML order, and creates rows as needed.

First, update your existing .panel rule in `[style.css]`:

```
.panel {
    padding: 16px;
    border: 2px solid grey;
    margin-bottom: 0;
}
```

Grid will provide the spacing between panels through `gap`, so we’re removing their additional bottom margin.

Then add these rules below your existing CSS, keeping your form media query:

```
main {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

@media (min-width: 800px) {
    main {
        grid-template-columns: 1fr 1fr;
    }
}
```

`grid-template-columns` **describes the columns**. Each space-separated value defines one column:

| Declaration                    | Layout                             |
| ------------------------------ | ---------------------------------- |
| `grid-template-columns: 1fr`     | One flexible column                |
| `grid-template-columns: 1fr 1fr` | Two equally sized flexible columns |

`fr` **means a fraction of the available grid space**. In the two-column layout, the browser accounts for the gap and gives each column an equal share of the remaining width.

The new condition, `min-width: 800px`, means **800px or wider**. This gives us a narrow-screen layout first, with an enhancement for wider screens—a common approach called **mobile-first design.**

Your form continues using Flexbox inside its panel. Different containers can use different layout systems.

Save, refresh, and test:
- At `375px` and `799px`: four panels stacked in one column.
- At `800px` and `1024px`: two columns, with two panels in each row.

## psuedo-class

A **pseudo-class** is a keyword attached to a CSS selector using `:`. It lets a rule match an element in a particular state. The browser tracks these states and updates the matching styles as you interact.

We’ll use two:
Pseudo-class	|When it matches
--|--
`:hover`|	A pointer is over the element.
`:focus-visible`|	The element has focus and the browser determines that a visible focus indicator is needed—typically during keyboard navigation.

**Focus** identifies the element currently receiving keyboard interaction. For example, pressing **Tab** moves focus to a link; pressing **Enter** activates it. A visible indicator helps you see where that action will happen.

Add these rules at the bottom of `[style.css]`, outside your media queries:

```
nav a:hover {
    background-color: lightblue;
    color: navy;
}

nav a:focus-visible,
input:focus-visible {
    outline: 3px solid navy;
    outline-offset: 3px;
}
```

Read the selectors like this: 

- `nav a:hover:` navigation links while hovered.
- `nav a:focus-visible:` navigation links needing a visible focus indicator.
- `input:focus-visible:` inputs needing a visible focus indicator.
The comma shares the outline declarations between the last two selectors.

The comma shares the outline declarations between the last two selectors.

The new properties work as follows:
- `background-color` fills the element’s background.
- o`utline: 3px solid navy` draws a solid navy line around it without taking up layout space.
- `outline-offset: 3px` leaves space between the element’s border and that outline.

Save and test both interactions:
1. Return to the normal desktop view by switching off Device Mode.
2. Refresh, then hover over a navigation link. Its background should become light blue.
3. Click a blank area of the page, then press **Tab** repeatedly. Watch for outlines around navigation links and inputs.
4. Press **Enter** while a navigation link has focus. It should jump to its corresponding section.

## CSS custom properties

Next, we’ll use **CSS custom properties**, often called **CSS variables**, to reuse colors across your tracker.

A custom property gives a value a name. Instead of repeating `navy` in several rules, we can name that color once and reference it wherever needed.

Add this at the top of `[style.css]`:
```
:root {
    --accent-color: navy;
    --page-background: aliceblue;
    --panel-background: white;
}
```

The names beginning with `--` are custom properties you define.

`:root` selects your `<html>` element. These custom properties inherit through its descendants, making them available throughout your page.

To use one, write:
```
color: var(--accent-color);
```

When calculating the element’s styles, the browser resolves `--accent-color` and uses its value—currently `navy`—for `color`. Defining a custom property makes a value available; referencing it applies that value to a property.

Now update your existing rules:
1. Inside each of `h1`, `h2`, `#goal`, and `nav a:hover`, replace its current color declaration with:
```
   color: var(--accent-color);
```
2. In your shared focus rule, replace the outline declaration with:
```  
   outline: 3px solid var(--accent-color);
```
3. Add this inside your existing body rule:
```
   background-color: var(--page-background);
```
4. Add these inside your existing .panel rule:
```
   background-color: var(--panel-background);
   border-radius: 8px;
``` 

`border-radius: 8px` rounds all four corners of each panel.

Save and refresh. You should see a pale blue page, white panels with rounded corners, and navy headings.

Then change just this declaration in `:root`:
```
--accent-color: darkgreen;
```
Refresh and test a hovered link and keyboard focus. The headings, hovered-link text, and focus outlines should all use the new accent.

## Final usability review 

We’ve reached **Stage 2’s final usability review.**

**Accessibility** means designing a website so people with disabilities can read, understand, navigate, and operate it. Keyboard navigation and readable, enlarged text are two practical examples.

Your HTML already gives the browser useful information: links are navigation controls, checkboxes have checked states, and labels identify their associated inputs. The browser provides their built-in interactions.

Let’s check that these parts work together.
1. **Keyboard**

   In normal desktop view, click a blank area, then use:
   - **Tab** to move forward through interactive elements.
   - **Shift + Tab** to move backward.
   - **Enter** to activate a focused navigation link.
   - **Space** to toggle a focused checkbox.
   You should see where focus is. The disabled Add Task button should be skipped.
2. **Labels**

   Click the text “**Enter a new task:**”. The input should receive focus.

   Click a task’s label text. Its checkbox should toggle.

   This works because each label’s `for` matches its input’s `id`. That association also helps screen readers identify controls.
3. **Zoom**

   With Device Mode off, use **Ctrl + +** until the browser shows **200%** zoom.

   Check that text remains readable, content stays available, and controls don’t overlap. The layout may switch to fewer columns as the available CSS width decreases.

   Restore normal zoom with Ctrl + 0

4. **Narrow screen**

   In Device Mode, test `375px` again. Check that the panels, navigation, and form fit without requiring sideways scrolling.