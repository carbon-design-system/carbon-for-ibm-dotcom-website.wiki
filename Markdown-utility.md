<!-- category start -->
`Utility`
<!-- category end -->

The [[Markdown utility]] is a light text formatting utility that will convert a limited set of markdown to valid HTML markup. Each markdown conversion option can be turned on or off. By default, this utility will use Carbon classes and strips out extraneous `HTML` tags.

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Markdown allowed](#user-content-1-markdown-allowed)
  - [logic](#user-content-logic)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->2<!-- dependencyCount end -->)</summary><br />

- [[Carbon link]]
- [[Carbon list]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (7)</summary><br />

 - [[ Data model ]]
 - [[ Footnotes ]]
 - [[ Content block ]]
 - [[ Content group ]]
 - [[ Content item horizontal ]]
 - [[ Content item ]]
 - [[ Card ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (7)</summary><br />


**[[ Content block ]]** (2)
- <a href="Content-block#:~:text=optional%20%60String%60%20of%20text%20formatted%20using%20the%20Markdown%20utility.%20It%20provides%20the%20component%20with%20a%20high%20level">optional `String` of text formatted using the ***Markdown utility***. It provides the component with a high level...</a>
- <a href="Content-block#:~:text=See%20Markdown%20utility%20for%20more">...See ***Markdown utility*** for more</a>

**[[ Content group ]]** (2)
- <a href="Content-group#:~:text=optional%20%60String%60%20of%20text%20formatted%20using%20the%20Markdown%20utility.%20It%20provides%20the%20user%20with%20detailed%20content">optional `String` of text formatted using the ***Markdown utility***. It provides the user with detailed content...</a>
- <a href="Content-group#:~:text=See%20Markdown%20utility%20for%20more">...See ***Markdown utility*** for more</a>

**[[ Content item ]]** (2)
- <a href="Content-item#:~:text=optional%20%60String%60%20of%20text%20formatted%20using%20the%20Markdown%20utility.%20It%20provides%20the%20user%20with%20detailed%20content">optional `String` of text formatted using the ***Markdown utility***. It provides the user with detailed content...</a>
- <a href="Content-item#:~:text=See%20Markdown%20utility%20for%20more">...See ***Markdown utility*** for more</a>

**[[ Data model ]]** (1)
- <a href="Data model#:~:text=%60copy%60%20%7C%20Markdown%20utility">`copy`          | ***Markdown utility***</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/101190012021)

<br />
</details>

<hr width="40%" />

<br />

### 1. Markdown allowed

String will be input into the utility, where it will search for particular string patterns and convert them to the corresponding valid HTML markup.


###### logic

|        | type            | markup                   | description  |
|:-------|:----------------|:-------------------------|:-------------|
| `1.1`  | *italic*        | `*italic*` or `_italic_` | Renders content between a single `*` or `_` as *italic*. (e.g. `<em>`*text*`</em>`)               |
| `1.2`  | **bold**        | `**bold**` or `__bold__` | Renders content between a double `*` or `_` as **bold** . (e.g. `<strong>`**text**`</strong>`)    |
| `1.3`  | paragraph       | `\n\n`                   | Renders content before double new line as a paragraph (e.g. `<p>`...content...`</p>`)             |
| `1.4`  | unordered list  | ` - list item 1`<br />` * list item 2`   | Renders one or more lines starting with `-` or `*` as an unordered list.          |
| `1.5`  | ordered list    | ` 1. list item 1`<br />` 2. list item 2` | Renders one or more lines starting with a number `1.` or `*` as an ordered list.  |
| `1.6`  | Hyperlink       | `[text](url)`            | Renders content as an inline [[Carbon link]]  |


