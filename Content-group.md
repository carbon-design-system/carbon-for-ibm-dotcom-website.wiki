`Core` <!-- category start -->
`Layout component`
<!-- category end -->

The [[Content group]] is a component that can be used inside of [[Content block]] level component. It can have 1 or more children, but generally only one type of child should be used within this component.

![content-group--static](https://user-images.githubusercontent.com/3793636/121752904-cf9e4400-cad6-11eb-9d48-c7e3b0132749.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Heading](#user-content-1-heading)
- [2. Copy](#user-content-2-copy)
  - [Ignored properties](#user-content-ignored-properties)
- [3. Children](#user-content-3-children)
  - [Example](#user-content-example)
- [3. CTA](#user-content-3-cta)
  - [Properties and values](#user-content-properties-and-values)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->2<!-- dependencyCount end -->)</summary><br />

- [[Markdown utility]]
- [[CTA]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (5)</summary><br />

 - [[ Content block segmented ]]
 - [[ Content group banner ]]
 - [[ Content group cards ]]
 - [[ Content group pictograms ]]
 - [[ Content group simple ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (2)</summary><br />


**[[ Content group pictograms ]]** (1)
- <a href="Content-group-pictograms#:~:text=be%20used%20within%20a%20Content%20block.%20It%20includes%20Content%20group%20with%20any%20number%20of%20Pictogram%20items">...be used within a Content block. It includes ***Content group*** with any number of Pictogram items</a>

**[[ Content group simple ]]** (1)
- <a href="Content-group-simple#:~:text=Content%20group%20simple%20is%20a%20decorator%20of%20the%20Content%20group%2C%20which%20includes%20an%20optional%20media%20item%20(Image">...Content group simple is a decorator of the ***Content group***, which includes an optional media item (Image...</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/99478674482)

<br />
</details>

<hr width="40%" />

<br />

### 1. Heading 

`required` `string`

An optional short `String` of text to indicate a change in topic at an `H3` heading level. 

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 2. Copy

`optional` `markdown`

An optional `String` of text formatted using the [[Markdown utility]]. It provides the user with detailed content supporting the topic.

###### Ignored properties

> All other options should be included.

|        | props      | values       |
|:-------|:-----------|:-------------|
| `3.1`  | `**bold**` | The bold option should be ignored. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Markdown utility]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 3. Children 

`optional` `container`

An optional container area that child components, and other content types can be passed into.

###### Example
![content-group](https://user-images.githubusercontent.com/3793636/121752225-4b978c80-cad5-11eb-85a3-80d1e92da9ec.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 3. CTA

`optional` `component`

An optional [[CTA]] that allows a user to navigate to related content.

###### Properties and values

|        | props      | values       |
|:-------|:-----------|:-------------|
| `4.1`  | `type`     | `local`      |
| `4.2`  | `style`    | `cardlink`   |

> ![image](https://user-images.githubusercontent.com/3793636/117874180-493bdb80-b266-11eb-8945-dde0d95431d6.png) Should we open this up to allow a few more options?

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[CTA]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />