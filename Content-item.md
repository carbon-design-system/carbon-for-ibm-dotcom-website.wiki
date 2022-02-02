`Core` <!-- category start -->
`Layout component`
<!-- category end -->

The [[Content item]] component is a commonly used structure and style of content
that’s used across many patterns consisting of a heading, media, copy, and
[[CTA]]. Because of its type size and spacing it is typically used lower in a
page's hierarchy.

![content-item--static](https://user-images.githubusercontent.com/3793636/121725811-5b03df00-caaf-11eb-98fd-45fbc2c9ba3e.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Heading](#user-content-1-heading)
- [2. Media](#user-content-2-media)
- [3. Copy](#user-content-3-copy)
- [4. CTA](#user-content-4-cta)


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
 - [[ Content group simple ]]
 - [[ Content block simple ]]
 - [[ Pictogram item ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start open="true" -->
<details open="true">
  <summary><strong>Back links</strong> (6)</summary><br />


**[[ CTA block ]]** (1)
- <a href="CTA-block#:~:text=Content%20item%20or%20the%20Link%20list">***Content item*** or the Link list</a>

**[[ Content block simple ]]** (1)
- <a href="Content-block-simple#:~:text=a%20single%20Content%20item%2C%20optional%20media%20(Image%20with%20caption">a single ***Content item***, optional media (Image with caption</a>

**[[ Content group simple ]]** (1)
- <a href="Content-group-simple#:~:text=Content%20items%20within%20the%20children">***Content item***s within the children</a>

**[[ Content item horizontal ]]** (1)
- <a href="Content-item-horizontal#:~:text=component%20is%20technically%20not%20related%20to%20the%20core%20Content%20item">...component is technically not related to the core ***Content item***</a>

**[[ Content section ]]** (1)
- <a href="Content-section#:~:text=consider%20replacing%20heading%2C%20copy%2C%20and%20CTA%20with%20a%20Content%20item">...consider replacing heading, copy, and CTA with a ***Content item***</a>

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

An optional short `String` of text to indicate a more focused topic at an `H4`
level.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Media

`optional` `component`

Provides the adopter with option to use either [[Image with caption]] or
[[Video]] here.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Image with caption]] for more information.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Video]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Copy

`optional` `markdown`

An optional `String` of text formatted using the [[Markdown utility]]. It
provides the user with detailed content supporting the topic.

###### Ignored properties

> All other options should be included.

|       | props      | values                             |
| :---- | :--------- | :--------------------------------- |
| `3.1` | `**bold**` | The bold option should be ignored. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Markdown utility]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 4. CTA

`optional` `component`

An optional [[CTA]] that allows a user to navigate to related content.

###### Properties and values

|       | props   | values          |
| :---- | :------ | :-------------- |
| `4.1` | `type`  | All types       |
| `4.2` | `style` | `text` `button` |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[CTA]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
