`Core` <!-- category start -->
`UI component`
<!-- category end -->

The [[Image]] component is a wrapper that at its base adds an image to the page.
It allows adopters to pass in multiple images it can render depending on the
various breakpoints standardizing the image data model.

![image](https://user-images.githubusercontent.com/3793636/119055904-6c196e80-b98f-11eb-98fb-0cda87182535.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->

<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->1<!-- dependencyCount end -->)</summary><br />

- `<picture>` <sup>[r2](#resources)</sup>

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (8)</summary><br />

 - [[ Data model ]]
 - [[ Logo grid ]]
 - [[ universal banner ]]
 - [[ Background media ]]
 - [[ Card ]]
 - [[ Image with caption ]]
 - [[ Video ]]
 - [[ Lightbox media viewer ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (18)</summary><br />


**[[ Card in card ]]** (1)
- <a href="Card-in-card#:~:text=functionality%20to%20it.%20The%20Image%20expands%20to%20full%20width%20while">functionality to it. The ***Image*** expands to full width while</a>

**[[ Card ]]** (1)
- <a href="Card#:~:text=link%20with%20or%20without%20an%20Image%20and%20just%20an%20icon%20for%20its%20call">link with or without an ***Image*** and just an icon for its call</a>

**[[ Data model ]]** (1)
- <a href="Data model#:~:text=%60image%60%20%7C%20Image">`image`        | ***Image***</a>

**[[ Image with caption ]]** (4)
- <a href="Image-with-caption#:~:text=component%20wraps%20the%20responsive%20Image%20component%20we%E2%80%99ve%20built%20and">component wraps the responsive ***Image*** component we’ve built and</a>
- <a href="Image-with-caption#:~:text=See%20Image%20for%20more">See ***Image*** for more</a>
- <a href="Image-with-caption#:~:text=Image%20here%20mirrors%20the">***Image*** here mirrors the</a>
- <a href="Image-with-caption#:~:text=here%20mirrors%20the%20Image%20%3Csup%3E%5B1%5D(%231-image)%3C%2Fsup%3E%20component">here mirrors the ***Image*** <sup>[1](#1-image)</sup> component</a>

**[[ Lightbox media viewer ]]** (3)
- <a href="Lightbox-media-viewer#:~:text=an%20Image%20or%20Video%20depending%20on%20what%20the%20adopters">an ***Image*** or Video depending on what the adopters...</a>
- <a href="Lightbox-media-viewer#:~:text=%602.1.1%60%20%7C%20Image%20%7C%20If%20an">`2.1.1` | ***Image***      | If an</a>
- <a href="Lightbox-media-viewer#:~:text=%7C%20If%20an%20Image%20is%20provided%2C%20render%20it%20as%20the%20main%20media%20piece.">| If an ***Image*** is provided, render it as the main media piece....</a>

**[[ Video ]]** (5)
- <a href="Video#:~:text=%602.1%60%20%7C%20%60undefined%20(default)%60%20%7C%20Poster%20Image%20%3Csup%3E%5B2%5D(%232-poster-image)%3C%2Fsup%3E%20prefilled%20by">`2.1` | `undefined (default)` | Poster ***Image*** <sup>[2](#2-poster-image)</sup> prefilled by...</a>
- <a href="Video#:~:text=%602.1%60%20%7C%20Image%20%7C%20Adding%20a%20custom%20Poster">`2.1` | ***Image***             | Adding a custom Poster</a>
- <a href="Video#:~:text=%7C%20Adding%20a%20custom%20Poster%20Image%20%3Csup%3E%5B2%5D(%232-poster-image)%3C%2Fsup%3E%20overrides%20the">| Adding a custom Poster ***Image*** <sup>[2](#2-poster-image)</sup> overrides the...</a>
- <a href="Video#:~:text=%7C%20%60Inline%20(default)%60%20replaces%20Poster%20Image%20%3Csup%3E%5B2%5D(%232-poster-image)%3C%2Fsup%3E.%3Cbr%20%2F%3E">...| `Inline (default)` replaces Poster ***Image*** <sup>[2](#2-poster-image)</sup>.<br />...</a>
- <a href="Video#:~:text=See%20Image%20for%20more">See ***Image*** for more</a>

**[[ universal banner ]]** (3)
- <a href="universal-banner#:~:text=optional%20Image%20component%20at%20various">optional ***Image*** component at various</a>
- <a href="universal-banner#:~:text=%601.0.1%60%20%7C%20%60%40sm%60%20%60%40md%60%20%7C%20Image%20is%20hidden">`1.0.1` | `@sm` `@md` | ***Image*** is hidden</a>
- <a href="universal-banner#:~:text=See%20Image%20for%20more">See ***Image*** for more</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/94834513317)
- r2:
  [`<picture>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture)
- r3: [[Carbon 2x grid]]

<br />
</details>

<hr width="40%" />

<br />

### 1. Data model

|            | name                   | type      | description                                                             |
| :--------- | :--------------------- | :-------- | :---------------------------------------------------------------------- |
| `required` | `defaultSrc`           | `String`  | Default image URL (usually image for largest breakpoint)                |
|            | `sources[]`            | `Array`   | `Array` of image `Objects`                                              |
|            | `sources[].src`        | `Array`   | Image URL for given breakpoint                                          |
|            | `sources[].breakpoint` | `Number`  | min-width breakpoint to render the image.                               |
| `required` | `alt`                  | `String`  | Alternative text                                                        |
|            | `longDescription`      | `String`  | Additional long form text visible to screen readers, hidden from users. |
|            | `border`               | `Boolean` | Optional border                                                         |

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
