`Core` <!-- category start -->
`Layout component`
<!-- category end -->

The [[Content item]] component is a commonly used structure and style of content that’s used across many patterns consisting of a heading, media, copy, and [[CTA]]. Because of its type size and spacing it is typically used lower in a page's hierarchy.

![content-item--static](https://user-images.githubusercontent.com/3793636/121725811-5b03df00-caaf-11eb-98fd-45fbc2c9ba3e.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Heading](#user-content-1-heading)
- [2. Media](#user-content-2-media)
- [3. Copy](#user-content-3-copy)
  - [Ignored properties](#user-content-ignored-properties)
- [4. CTA](#user-content-4-cta)
  - [Properties and values](#user-content-properties-and-values)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->4<!-- dependencyCount end -->)</summary><br />

- [[Markdown utility]]
- [[Image with caption]]
- [[Video]]
- [[CTA]]

<br />
</details>

<!-- usedby start open="true" -->
<details open="true">
  <summary><strong>Used by</strong> (6)</summary><br />

 - [[ Content block card static ]]
 - [[ CTA block ]]
 - [[ Content block segmented ]]
 - [[ Content block simple ]]
 - [[ Content group simple ]]
 - [[ Pictogram item ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start open="true" -->
<details open="true">
  <summary><strong>Back links</strong> (6)</summary><br />


**[[ CTA block ]]** (1)
- <a href="CTA-block#:~:text=via%20a%20primary%20Carbon%20button%2C%20list%20of%20Content%20item%20or%20the%20Link%20list">...via a primary Carbon button, list of ***Content item*** or the Link list</a>

**[[ Content block simple ]]** (1)
- <a href="Content-block-simple#:~:text=the%20Content%20block%2C%20which%20includes%20a%20single%20Content%20item%2C%20optional%20media%20(Image%20with%20caption%20or">...the Content block, which includes a single ***Content item***, optional media (Image with caption or...</a>

**[[ Content group simple ]]** (1)
- <a href="Content-group-simple#:~:text=item%20(Image%20with%20caption%20or%20Video)%20and%20Content%20items%20within%20the%20children">...item (Image with caption or Video) and ***Content item***s within the children</a>

**[[ Content item horizontal ]]** (1)
- <a href="Content-item-horizontal#:~:text=component%20is%20not%20technically%20related%20to%20the%20core%20Content%20item">...component is not technically related to the core ***Content item***</a>

**[[ Content section ]]** (1)
- <a href="Content-section#:~:text=consider%20replacing%20heading%2C%20copy%2C%20and%20CTA%20with%20a%20Content%20item.%20Issue%20right%20now%20is%20hierarchy%20%60H2%60%20vs">...consider replacing heading, copy, and CTA with a ***Content item***. Issue right now is hierarchy `H2` vs</a>

**[[ Pictogram item ]]** (1)
- <a href="Pictogram-item#:~:text=and%20a%20heading%2C%20copy%2C%20and%20link%20via%20the%20Content%20item">...and a heading, copy, and link via the ***Content item***</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/101273188385)

<br />
</details>

<hr width="40%" />

<br />

### 1. Heading
`optional` `string`

An optional short `String` of text to indicate a more focused topic at an `H4` level. 

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Media
`optional` `component`

Provides the adopter with option to use either [[Image with caption]] or [[Video]] here.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Image with caption]] for more information.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Video]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Copy
`optional` `markdown`

An optional `String` of text formatted using the [[Markdown utility]]. It provides the user with detailed content supporting the topic.

###### Ignored properties

> All other options should be included.

|        | props      | values       |
|:-------|:-----------|:-------------|
| `3.1`  | `**bold**` | The bold option should be ignored. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Markdown utility]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 4. CTA

`optional` `component`

An optional [[CTA]] that allows a user to navigate to related content.

###### Properties and values

|        | props      | values       |
|:-------|:-----------|:-------------|
| `4.1`  | `type`     | All types    |
| `4.2`  | `style`    | `text` `button`   |


> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[CTA]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />