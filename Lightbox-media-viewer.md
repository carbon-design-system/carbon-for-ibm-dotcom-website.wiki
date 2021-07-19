`Decorator` <!-- category start -->
`UI component`
<!-- category end -->

The [[Lightbox media viewer]] opens up a piece/series of content over the current page for a closer/detailed look. The background is dimmed to give focus to the content being interacted with. It's great for slideshows and galleries, or anywhere you might not have a lot of room to see the piece of media content in detail.

![image](https://user-images.githubusercontent.com/3793636/119056034-a08d2a80-b98f-11eb-8140-c6a057d69152.png)

<hr width="40%" />

<!-- toc start open="true" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [Events](#user-content-events)
- [1. Expressive Modal](#user-content-1-expressive-modal)
- [2. Viewer](#user-content-2-viewer)
- [2.1 Media](#user-content-21-media)
- [Logic](#user-content-logic)
- [2.2 Heading](#user-content-22-heading)
- [Logic](#user-content-logic)
- [2.3 Copy](#user-content-23-copy)
- [Logic](#user-content-logic)
- [2.4 Content](#user-content-24-content)
- [Logic](#user-content-logic)
- [3. Carousel](#user-content-3-carousel)
- [Logic](#user-content-logic)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->5<!-- dependencyCount end -->)</summary><br />

- [[Expressive modal]]
- [[Carousel]]
- [[Image]]
- [[Video]]
- [[Video service]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (4)</summary><br />

 - [[ CTA ]]
 - [[ Card ]]
 - [[ Image with caption ]]
 - [[ Video ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (6)</summary><br />


**[[ Card ]]** (1)
- <a href="Card#:~:text=Re-evaluate%20Lightbox%20media%20viewer">...Re-evaluate ***Lightbox media viewer***</a>

**[[ Video ]]** (5)
- <a href="Video#:~:text=to%20play%20video%20either%20on%20page%20or%20in%20Lightbox%20media%20viewer.%20Video%20allows%20custom%20override%20of%20all%20content">...to play video either on page or in ***Lightbox media viewer***. Video allows custom override of all content...</a>
- <a href="Video#:~:text=%2F%3E%20%60Lightbox%60%20opens%20Lightbox%20media%20viewer%20%3Csup%3E3%5D(%233-lightbox-media-viewer)%5D%3C%2Fsup%3E.">.../> `Lightbox` opens ***Lightbox media viewer*** <sup>3](#3-lightbox-media-viewer)]</sup>.</a>
- <a href="Video#:~:text=%7C%20if%20%60string%60%20provided%20%7C%20Pass%20the%20%60string%60%20to%20Lightbox%20media%20viewer%20to%20override%20%60heading%60">...| if `string` provided | Pass the `string` to ***Lightbox media viewer*** to override `heading`</a>
- <a href="Video#:~:text=%7C%20if%20%60string%60%20provided%20%7C%20Pass%20the%20%60string%60%20to%20Lightbox%20media%20viewer%20to%20override%20%60copy%60">...| if `string` provided | Pass the `string` to ***Lightbox media viewer*** to override `copy`</a>
- <a href="Video#:~:text=See%20Lightbox%20media%20viewer%20for%20more">...See ***Lightbox media viewer*** for more</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/84558325642)

<br />
</details>

<hr width="40%" />



###### Events

| event  | description  |
|:-----------|:-------------|
| onOpen | Sets the Media Viewer's initial state. Start with the first piece of media unless otherwise specified. |
| onClose | Reset state of Media Viewer. (e.g. stop playing videos) |





### 1. Expressive Modal 

`required` `component`

The [[Expressive modal]] wraps the Viewer <sup>[[2](#2-viewer)]</sup> or [[Carousel]] <sup>[[3](#3-carousel)]</sup> content to be viewed, dims the background, and ultimately launches the experience based on a user's interaction.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Expressive modal]] for more information


<br />[Back to top](#wiki-wrapper)<br /><br /><br />




### 2. Viewer

The viewer contains all the details for a given media object being viewed. It presents a large piece of media to be viewed with supporting `heading` and `copy` to provide the user with more information about what they are looking at.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See design specs <sup>[[r1](#resources)]</sup> for more information

#### 2.1 Media

`required` `component`

Renders an [[Image]] or [[Video]] depending on what the adopters passes.

###### Logic

| | Condition | Description |
|:--- |:--------- |:----------- |
| `2.1.1` | [[Image]]  | If an [[Image]] is provided, render it as the main media piece.  |
| `2.1.2` | [[Video]] `ID` | If a [[Video]] `ID` is provided use the [[Video service]] to get [[Video]] data and render |

#### 2.2 Heading

`optional` `string`

###### Logic

| | Condition | Description |
|:--- |:--------- |:----------- |
| `2.2.1` | `undefined (default)` | `heading` is pre-filled by [[Video service]]'s `name` if provided. |
| `2.2.2` | `String` provided | Adding a custom `heading` overrides any API call. |



#### 2.3 Copy

`optional` `string`

###### Logic

| | Condition | Description |
|:--- |:--------- |:----------- |
| `2.3.1` | `undefined (default)` | `copy` here is pre-filled by [[Video service]]'s `description` if provided. |
| `2.3.2` | `String` provided | Adding a custom `copy` overrides any API call. |



#### 2.4 Content

`optional` `string`

This section outlines how the combined content of `heading` <sup>[[2.2](#22-heading)]</sup>, and `copy` <sup>[[2.3](#23-copy)]</sup> behave together.

###### Logic

| | Condition | Description |
|:--- |:--------- |:----------- |
| `2.4.1` | `y-overflow`  | If content exceeds the height of the viewer area then handle the overflow of content with scrolling and a gradient above and below.|
| `2.4.3` | `y-overflow` `sm` | No overflow needed at the small breakpoint if  [[Carousel]] <sup>[[3](#3-carousel)]</sup> isn't being used |
| `2.4.2` | `y-overflow` `sm` [[Carousel]] <sup>[[3](#3-carousel)]</sup>  | If  [[Carousel]] <sup>[[3](#3-carousel)]</sup> is included at the smallest breakpoint then the above <sup>[2.4.1]</sup> overflow is still in effect. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See design specs <sup>[[r1](#resources)]</sup> for more information

<br />[Back to top](#wiki-wrapper)<br /><br /><br />




### 3. Carousel

`optional` `component`

The [[Carousel]] component can be included to help view, and navigate between one or more pieces of media content.

###### Logic

| | Condition | Description |
|:--- |:--------- |:----------- |
| `3.1` | `2` or more `media` <sup>[[2.1](#21-media)]</sup> | Carousel renders wrapping multiple `viewer` <sup>[[2](#2-viewer)]</sup> to navigate through. |
| `3.2` | `1` or less `media` <sup>[[2.1](#21-media)]</sup> | Carousel does not render. |

<br />[Back to top](#wiki-wrapper)<br /><br /><br />