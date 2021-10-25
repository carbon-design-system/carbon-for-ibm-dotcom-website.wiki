`Decorator` <!-- category start -->
`UI component`
<!-- category end -->

The [[Lightbox media viewer]] opens up a piece/series of content over the
current page for a closer/detailed look. The background is dimmed to give focus
to the content being interacted with. It's great for slideshows and galleries,
or anywhere you might not have a lot of room to see the piece of media content
in detail.

![annotated-lightbox-media-viewer](https://user-images.githubusercontent.com/3793636/127394547-ab241756-45c8-496d-846e-c69fcc1725ea.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Expressive Modal](#user-content-1-expressive-modal)
- [2. Viewer](#user-content-2-viewer)
  - [2.1 Media](#user-content-21-media)
  - [2.2 Heading](#user-content-22-heading)
  - [2.3 Copy](#user-content-23-copy)
  - [2.4 Heading and copy](#user-content-24-heading-and-copy)
- [3. Carousel](#user-content-3-carousel)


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
  <summary><strong>Back links</strong> (15)</summary><br />


**[[ CTA ]]** (4)
- <a href="CTA#:~:text=Lightbox%20media%20viewer's%20content%20if%20not%20provided%2C%20and%20launches%20within">***Lightbox media viewer***'s content if not provided, and launches within...</a>
- <a href="CTA#:~:text=link%20type%20is%20clicked%2C%20it%20should%20launch%20the%20Lightbox%20media%20viewer%20and%20begin%20playing%20the%20video.">...link type is clicked, it should launch the ***Lightbox media viewer*** and begin playing the video.</a>
- <a href="CTA#:~:text=The%20Lightbox%20media%20viewer's%20data%20model%20and%20component%20should%20be%20used">The ***Lightbox media viewer***'s data model and component should be used</a>
- <a href="CTA#:~:text=addition%20to%20the%20style%20chosen%20from%20below.%20See%20Lightbox%20media%20viewer">addition to the style chosen from below. See ***Lightbox media viewer***</a>

**[[ Card ]]** (1)
- <a href="Card#:~:text=Re-evaluate%20Lightbox%20media%20viewer">Re-evaluate ***Lightbox media viewer***</a>

**[[ Image with caption ]]** (5)
- <a href="Image-with-caption#:~:text=%601.0.1%60%20%7C%20%60onClick%20%26%26%204.0.2%60%20%7C%20Launches%20the%20Lightbox%20media%20viewer%20%3Csup%3E4%5D(%234-lightbox-media-viewer)%5D%3C%2Fsup%3E%20if">`1.0.1` | `onClick && 4.0.2` | Launches the ***Lightbox media viewer*** <sup>4](#4-lightbox-media-viewer)]</sup> if...</a>
- <a href="Image-with-caption#:~:text=%7C%20%604.0.2%60%20%7C%20String%20of%20text%20is%20passed%20to%20Lightbox%20media%20viewer's'%20%3Csup%3E4%5D(%234-lightbox-media-viewer)%5D%3C%2Fsup%3E">...| `4.0.2`   | String of text is passed to ***Lightbox media viewer***'s' <sup>4](#4-lightbox-media-viewer)]</sup>...</a>
- <a href="Image-with-caption#:~:text=button%20icon%20is%20displayed%20only%20if%20the%20Lightbox%20media%20viewer">button icon is displayed only if the ***Lightbox media viewer***</a>
- <a href="Image-with-caption#:~:text=%7C%20%60false%60%20%7C%20%60default%60%20disables%20the%20the%20use%20of%20Lightbox%20media%20viewer">...| `false`   | `default` disables the the use of ***Lightbox media viewer***</a>
- <a href="Image-with-caption#:~:text=See%20Lightbox%20media%20viewer%20for%20more">See ***Lightbox media viewer*** for more</a>

**[[ Video ]]** (5)
- <a href="Video#:~:text=to%20play%20video%20either%20on%20page%20or%20in%20Lightbox%20media%20viewer">...to play video either on page or in ***Lightbox media viewer***</a>
- <a href="Video#:~:text=%2F%3E%20%60Lightbox%60%20opens%20Lightbox%20media%20viewer%20%3Csup%3E3%5D(%233-lightbox-media-viewer)%5D%3C%2Fsup%3E.">.../> `Lightbox` opens ***Lightbox media viewer*** <sup>3](#3-lightbox-media-viewer)]</sup>.</a>
- <a href="Video#:~:text=%7C%20if%20%60string%60%20provided%20%7C%20Pass%20the%20%60string%60%20to%20Lightbox%20media%20viewer%20to%20override%20%60heading%60">...| if `string` provided | Pass the `string` to ***Lightbox media viewer*** to override `heading`</a>
- <a href="Video#:~:text=%7C%20if%20%60string%60%20provided%20%7C%20Pass%20the%20%60string%60%20to%20Lightbox%20media%20viewer%20to%20override%20%60copy%60">...| if `string` provided | Pass the `string` to ***Lightbox media viewer*** to override `copy`</a>
- <a href="Video#:~:text=See%20Lightbox%20media%20viewer%20for%20more">See ***Lightbox media viewer*** for more</a>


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

<br />

###### Events

| event   | description                                                                                            |
| :------ | :----------------------------------------------------------------------------------------------------- |
| onOpen  | Sets the Media Viewer's initial state. Start with the first piece of media unless otherwise specified. |
| onClose | Reset state of Media Viewer. (e.g. stop playing videos)                                                |

<br /><br /><br />

### 1. Expressive Modal

`required` `component`

The [[Expressive modal]] wraps the Viewer
<sup>[[2](#2-viewer)]</sup> or [[Carousel]] <sup>[[3](#3-carousel)]</sup>
content to be viewed, dims the background, and ultimately launches the
experience based on a user's interaction.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Expressive modal]] for more information

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Viewer

The viewer contains all the details for a given media object being viewed. It
presents a large piece of media to be viewed with supporting `heading` and
`copy` to provide the user with more information about what they are looking at.

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See design specs <sup>[[r1](#resources)]</sup> for more information

<br />

<img src="https://user-images.githubusercontent.com/3793636/127394541-5e5aebd5-200e-40c5-ba74-dcd2a6cde8f9.png" />

<br /><br />

#### 2.1 Media

`required` `component`

Renders an [[Image]] or [[Video]] depending on what the adopters passes.

###### Logic

|         | Condition      | Description                                                                                |
| :------ | :------------- | :----------------------------------------------------------------------------------------- |
| `2.1.1` | [[Image]]      | If an [[Image]] is provided, render it as the main media piece.                            |
| `2.1.2` | [[Video]] `ID` | If a [[Video]] `ID` is provided use the [[Video service]] to get [[Video]] data and render |

#### 2.2 Heading

`optional` `string`

###### Logic

|         | Condition             | Description                                                        |
| :------ | :-------------------- | :----------------------------------------------------------------- |
| `2.2.1` | `undefined (default)` | `heading` is pre-filled by [[Video service]]'s `name` if provided. |
| `2.2.2` | `String` provided     | Adding a custom `heading` overrides any API call.                  |

#### 2.3 Copy

`optional` `string`

###### Logic

|         | Condition             | Description                                                                 |
| :------ | :-------------------- | :-------------------------------------------------------------------------- |
| `2.3.1` | `undefined (default)` | `copy` here is pre-filled by [[Video service]]'s `description` if provided. |
| `2.3.2` | `String` provided     | Adding a custom `copy` overrides any API call.                              |

#### 2.4 Heading and copy

`optional` `string`

This section outlines how the combined content of `heading`
<sup>[[2.2](#22-heading)]</sup>, and `copy` <sup>[[2.3](#23-copy)]</sup> behave
together.

###### Logic

|         | Condition                                                    | Description                                                                                                                                         |
| :------ | :----------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `2.4.1` | `y-overflow`                                                 | If content exceeds the height of the viewer area then handle the overflow of content with scrolling and a gradient above and below.                 |
| `2.4.3` | `y-overflow` `sm`                                            | No overflow needed at the small breakpoint if [[Carousel]] <sup>[[3](#3-carousel)]</sup> isn't being used                                           |
| `2.4.2` | `y-overflow` `sm` [[Carousel]] <sup>[[3](#3-carousel)]</sup> | If [[Carousel]] <sup>[[3](#3-carousel)]</sup> is included at the smallest breakpoint then the above <sup>[2.4.1]</sup> overflow is still in effect. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See design specs <sup>[[r1](#resources)]</sup> for more information

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Carousel

`optional` `component`

The [[Carousel]] component can be included to help view, and navigate between
one or more pieces of media content.

###### Logic

|       | Condition                                         | Description                                                                                  |
| :---- | :------------------------------------------------ | :------------------------------------------------------------------------------------------- |
| `3.1` | `2` or more `media` <sup>[[2.1](#21-media)]</sup> | Carousel renders wrapping multiple `viewer` <sup>[[2](#2-viewer)]</sup> to navigate through. |
| `3.2` | `1` or less `media` <sup>[[2.1](#21-media)]</sup> | Carousel does not render.                                                                    |

###### Example

![lightbox-media-viewer](https://user-images.githubusercontent.com/3793636/127399627-d851f48a-6555-4e01-8bb4-c5b05a0cb7e3.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
