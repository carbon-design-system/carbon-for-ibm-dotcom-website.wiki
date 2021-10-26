`core` <!-- category start -->
`UI component`
<!-- category end -->

The [[Video]] component utilizes the embeddable Kaltura player
<sup>[[r2](#resources)]</sup> to play video either on page or in [[Lightbox media viewer]].
Video allows custom override of all content returned by the [[Video service]]
except video duration.

![video-inline](https://images.zenhubusercontent.com/5be09c3a6102900c6d16d991/f12785fc-4133-4ac0-a959-4c5fb2fdfa0b)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Caption](#user-content-1-caption)
- [2. Poster image](#user-content-2-poster-image)
- [3. Lightbox media viewer](#user-content-3-lightbox-media-viewer)
  - [3.A Heading](#user-content-3a-heading)
    - [Logic](#user-content-logic)
  - [3.B Copy](#user-content-3b-copy)
    - [Logic](#user-content-logic)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->4<!-- dependencyCount end -->)</summary><br />

- [[Video service]]
- [[Lightbox media viewer]]
- [[Image]]
- Kaltura player <sup>[[r2](#resources)]</sup>

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (8)</summary><br />

 - [[ CTA block ]]
 - [[ Content block segmented ]]
 - [[ Content block simple ]]
 - [[ Content group simple ]]
 - [[ Content item horizontal ]]
 - [[ Content item ]]
 - [[ Lead space block ]]
 - [[ Lightbox media viewer ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (12)</summary><br />


**[[ CTA ]]** (1)
- <a href="CTA#:~:text=media%20viewer%20to%20play%20the%20Video">media viewer to play the ***Video***</a>

**[[ Content block simple ]]** (1)
- <a href="Content-block-simple#:~:text=Video)%20and%20ends%20with%20a">***Video***) and ends with a</a>

**[[ Content group simple ]]** (1)
- <a href="Content-group-simple#:~:text=optional%20media%20item%20(Image%20with%20caption%20or%20Video)">...optional media item (Image with caption or ***Video***)</a>

**[[ Content item horizontal ]]** (2)
- <a href="Content-item-horizontal#:~:text=here%20is%20can%20be%20an%20Image%20with%20caption%20or%20a%20Video">...here is can be an Image with caption or a ***Video***</a>
- <a href="Content-item-horizontal#:~:text=See%20Image%20with%20media%20and%20Video%20for%20more">See Image with media and ***Video*** for more</a>

**[[ Content item ]]** (2)
- <a href="Content-item#:~:text=Video">***Video***</a>
- <a href="Content-item#:~:text=See%20Video%20for%20more">See ***Video*** for more</a>

**[[ Content section ]]** (1)
- <a href="Content-section#:~:text=See%20Video%20for%20more">See ***Video*** for more</a>

**[[ Lightbox media viewer ]]** (4)
- <a href="Lightbox-media-viewer#:~:text=an%20Image%20or%20Video%20depending%20on%20what%20the%20adopters">an Image or ***Video*** depending on what the adopters</a>
- <a href="Lightbox-media-viewer#:~:text=%602.1.2%60%20%7C%20Video%20%60ID%60%20%7C%20If%20a">`2.1.2` | ***Video*** `ID` | If a</a>
- <a href="Lightbox-media-viewer#:~:text=%60ID%60%20%7C%20If%20a%20Video%20%60ID%60%20is%20provided%20use%20the%20Video%20service%20to">`ID` | If a ***Video*** `ID` is provided use the Video service to...</a>
- <a href="Lightbox-media-viewer#:~:text=is%20provided%20use%20the%20Video%20service%20to%20get%20Video%20data%20and%20render">...is provided use the Video service to get ***Video*** data and render</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.box.com/s/9q7rdj73m32hufcw1xwl1td6nr88rghm)
- r2: [Kaltura player](http://player.kaltura.com/docs/api)

<br />
</details>

<hr width="40%" />

### 1. Caption

`optional` `string`

###### Logic

|       | Condition             | Description                                             |
| :---- | :-------------------- | :------------------------------------------------------ |
| `1.1` | `undefined (default)` | Caption prefilled by [[Video service]]'s provided name. |
| `1.2` | `String` provided     | Adding a custom caption overrides the API call.         |

> Duration is appended after string of text in parenthesis. (e.g.
> `caption string (duration)`)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Poster image

`required` `component`

###### Logic

|       | Condition             | Description                                                                                         |
| :---- | :-------------------- | :-------------------------------------------------------------------------------------------------- |
| `2.1` | `undefined (default)` | Poster [[Image]] <sup>[[2](#2-poster-image)]</sup> prefilled by [[Video service]]'s provided image. |
| `2.1` | [[Image]]             | Adding a custom Poster [[Image]] <sup>[[2](#2-poster-image)]</sup> overrides the API call.          |

###### Events

|       | Events    | Description              |
| :---- | :-------- | :----------------------- |
| `2.3` | `onClick` | Plays video when clicked |

###### Properties & values

|       | Name           | Description                                                                                                                                                                  |
| :---- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `2.4` | `playing-mode` | `Inline (default)` replaces Poster [[Image]] <sup>[[2](#2-poster-image)]</sup>.<br /> `Lightbox` opens [[Lightbox media viewer]] <sup>[[3](#3-lightbox-media-viewer)]</sup>. |
| `2.5` | `aspect-ratio` | `16x9 (default)`, `9x16`, `2x1`, `1x2`, `4x3`, `3x4`, `1x1`                                                                                                                  |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Image]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Lightbox media viewer

`optional` `component`

<img src="https://images.zenhubusercontent.com/5be09c3a6102900c6d16d991/34415287-2c8a-486e-98e5-a2d26cc47f12" width="400px" />

#### 3.A Heading

`optional` `string`

##### Logic

|         | Condition            | Description                                                          |
| :------ | :------------------- | :------------------------------------------------------------------- |
| `3.A.2` | if `string` provided | Pass the `string` to [[Lightbox media viewer]] to override `heading` |

#### 3.B Copy

`optional` `string`

##### Logic

|         | Condition            | Description                                                       |
| :------ | :------------------- | :---------------------------------------------------------------- |
| `3.A.2` | if `string` provided | Pass the `string` to [[Lightbox media viewer]] to override `copy` |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Lightbox media viewer]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
