`Core` <!-- category start -->
`Layout component`
<!-- category end -->

The Layout core component helps us to layout our different components with a
more standard approach using Carbon’s 2x grid <sup>[[r2](#resources)]</sup> and
pre-approved layout types.

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Type](#user-content-1-type)
- [2. Children](#user-content-2-children)
- [3. Nested](#user-content-3-nested)
- [4. Border](#user-content-4-border)
- [5. Sticky](#user-content-5-sticky)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->1<!-- dependencyCount end -->)</summary><br />

- [[Carbon 2x grid]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (4)</summary><br />

 - [[ Content block ]]
 - [[ Content group banner ]]
 - [[ Content section ]]
 - [[ Table of contents ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (8)</summary><br />


**[[ Callout ]]** (1)
- <a href="Callout#:~:text=Should%20there%20be%20a%20dependency%20added%20for%20Layout%20with%20new">Should there be a dependency added for ***Layout*** with new</a>

**[[ Content block ]]** (4)
- <a href="Content-block#:~:text=%7C%20If%20aside%20is%20true%20and%20contains%20children%20then%20Layout%20%3Csup%3E5.3%5D(%2353-layout)%5D%3C%2Fsup%3E%20is%20used%20to%20wrap">...| If aside is true and contains children then ***Layout*** <sup>5.3](#53-layout)]</sup> is used to wrap...</a>
- <a href="Content-block#:~:text=aside%20is%20not%20provided%20or%20missing%20children%20than%20Layout%20%3Csup%3E5.3%5D(%2353-layout)%5D%3C%2Fsup%3E%20is%20NOT%20included.">...aside is not provided or missing children than ***Layout*** <sup>5.3](#53-layout)]</sup> is NOT included....</a>
- <a href="Content-block#:~:text=rendered%20the%20Layout%20component%20helps%20lay%20the%20main%20content%20and%20the">rendered the ***Layout*** component helps lay the main content and the...</a>
- <a href="Content-block#:~:text=See%20Layout%20for%20more">See ***Layout*** for more</a>

**[[ Content section ]]** (3)
- <a href="Content-section#:~:text=_When%20nesting%20children%20use%20with%20the%20Layout%20component's%20%608-4%60%20and">_When nesting children use with the ***Layout*** component's `8-4` and</a>
- <a href="Content-section#:~:text=Content%20Section%20uses%20the%20Layout%20core%20component%20to%20position">Content Section uses the ***Layout*** core component to position</a>
- <a href="Content-section#:~:text=content%20in%20the%20expected%20column%20layout.%20Refer%20to%20Layout">...content in the expected column layout. Refer to ***Layout***</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/109669699777)

<br />
</details>

<hr width="40%" />

<br />

### 1. Type

`required` `string`

The different types allows an adopter to choose an approved layout option. The
different types will layout an adopters content in different ways, and
responsively behave

|     | type   | description                                              | visual                                                                                                                                                                                                                                                                         |
| :-- | :----- | :------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1.1 | `4-12` | Full 16 column layout: 4 columns left, 12 columns right. | <a href="https://user-images.githubusercontent.com/3793636/121963487-c9ef6b00-cd2f-11eb-9845-8f8a17bb44d1.png" target="_blank"><img src="https://user-images.githubusercontent.com/3793636/121963487-c9ef6b00-cd2f-11eb-9845-8f8a17bb44d1.png" alt="4-12" width="300px" /></a> |
| 1.2 | `8-4`  | Intended to be nested within 12 columns.                 | <a href="https://user-images.githubusercontent.com/3793636/121963489-ca880180-cd2f-11eb-9ba3-ee893e03d820.png" target="_blank"><img src="https://user-images.githubusercontent.com/3793636/121963489-ca880180-cd2f-11eb-9ba3-ee893e03d820.png" alt="8-4" width="300px" /></a>  |

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Children

`required` `container`

The children property allows the adopter to place their content within the
correct column to be laid out.

###### Examples

![layout](https://user-images.githubusercontent.com/3793636/122071996-d372e480-cdbc-11eb-8242-38eaee8d583f.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Nested

`optional` `boolean`

The nested option allows a given layout to sit comfortably within the
[[Carbon 2x Grid]] allowing everything to continue to line up properly.

###### Logic

|     | condition          | description                                                                                                                              |           |
| :-- | :----------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :-------- |
| 3.1 | `nested === true`  | If nested is `true` do not include the `.bx—grid` so it can be nested within [[Carbon 2x Grid]]. Everything should still align properly. |           |
| 3.2 | `nested === false` | If `false` render it as a normal [[Carbon 2x Grid]] including the `.bx—grid`                                                             | `default` |

###### Example

![layout--nested](https://user-images.githubusercontent.com/3793636/122094807-2e630680-cdd2-11eb-898d-9bb8c9301b1d.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 4. Border

`optional` `boolean`

The optional border is displayed at the bottom of the [[Layout]] providing a
visual indicator for a change of topic. Typically used when nesting the
component.

###### Logic

|     | condition          | description                                                                  |           |
| :-- | :----------------- | :--------------------------------------------------------------------------- | :-------- |
| 3.1 | `border === true`  | If border is `true` then the component’s border at the bottom should render. |           |
| 3.2 | `border === false` | If border is `false` then the component’s border should NOT render.          | `default` |

###### Example

![layout--border](https://user-images.githubusercontent.com/3793636/122085889-c956e300-cdc8-11eb-8bc5-6d493aefd89d.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 5. Sticky

`optional` `boolean`

Optionally each column can be set to stick or be fixed to the top of the page.

###### Logic

|     | condition              | description                                                                                                          |     |
| :-- | :--------------------- | :------------------------------------------------------------------------------------------------------------------- | :-- |
| 3.1 | `[data-sticky=“true”]` | If a child’s data-sticky attribute is set to `true` then that column becomes sticky. By default it’s `false`.        |     |
| 3.2 | `stickyOffset === #`   | The stickyOffsett number will determine how far from the top of the page in pixels it will begin its sticky journey. |

```html
<Layout type="“4-12”">
  <div data-sticky="“true”">{content for column 1}</div>
  <div>{content for column 2}</div>
</Layout>
```

###### Example

![layout--sticky](https://user-images.githubusercontent.com/3793636/122078202-07043d80-cdc2-11eb-9d30-da25f952c7e3.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
