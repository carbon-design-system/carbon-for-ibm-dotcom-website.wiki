<!-- category start -->
`Layout component`
<!-- category end -->

The [[Content section]] is a core component that can be used as a section level wrapper. It includes a heading and optional children. 

![content-section--static](https://user-images.githubusercontent.com/3793636/121749433-45eb7800-cad0-11eb-95a0-0cbe868e6489.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Heading](#user-content-1-heading)
- [2. Copy](#user-content-2-copy)
- [3. CTA](#user-content-3-cta)
  - [Properties and values](#user-content-properties-and-values)
- [4. Children](#user-content-4-children)
  - [Example](#user-content-example)
- [5. Layout](#user-content-5-layout)
  - [Properties and values](#user-content-properties-and-values)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->2<!-- dependencyCount end -->)</summary><br />

- [[Layout]]
- [[CTA]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (4)</summary><br />

 - [[ CTA section ]]
 - [[ Card section carousel ]]
 - [[ Card section ]]
 - [[ Link list section ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (2)</summary><br />


**[[ Card section carousel ]]** (1)
- <a href="Card-section-carousel#:~:text=Card%20section%20carousel%20combines%20the%20Content%20section%2C%20Carousel%20components%2C%20and%20CTA%20Cards">Card section carousel combines the ***Content section***, Carousel components, and CTA Cards...</a>

**[[ Content block ]]** (1)
- <a href="Content-block#:~:text=placing%20them%20within%20the%20Carbon%202x%20grid%20or%20a%20Content%20section.%20Many%20of%20the%20options%20available%20at%20this%20level%20are">...placing them within the Carbon 2x grid or a ***Content section***. Many of the options available at this level are...</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/101351204820)

<br />
</details>

<hr width="40%" />

<br />


> ![image](https://user-images.githubusercontent.com/3793636/117874180-493bdb80-b266-11eb-8945-dde0d95431d6.png) Should consider replacing heading, copy, and CTA with a [[Content item]]. Issue right now is hierarchy `H2` vs `H4`?


<br />


### 1. Heading

`optional` `string`

An optional short `String` of text to be displayed as an `H2` level heading, and indicates a change in section.

> ![image](https://user-images.githubusercontent.com/3793636/117874180-493bdb80-b266-11eb-8945-dde0d95431d6.png) Is this an `H2` even when it has a child of [[Content block]] that is also an `H2`, or is it more of an either or situation?

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 2. Copy

`optional` `string`

An optional short `String` of text that describes the section in a little more detail.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 3. CTA 

`optional` `component`

An optional section level [[CTA]] that allows a user to navigate to related content.

###### Properties and values

|        | props      | values       |
|:-------|:-----------|:-------------|
| `4.1`  | `type`     | All except for `jump`    |
| `4.2`  | `style`    | `text`       |


> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[CTA]] for more information.


<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 4. Children

`optional` `container`

An optional container area that child components, and other content types can be passed into.

> *When nesting children use with the [[Layout]] component's `8-4` and nested option set to `true` for proper alignment to the [[Carbon 2x grid]].*
 
###### Example
![content-section](https://user-images.githubusercontent.com/3793636/121746387-6d8c1180-cacb-11eb-81e3-da65edd99019.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />


### 5. Layout

`built-in` `component`

The [[Content Section]] uses the [[Layout]] core component to position itself and body content in the expected column layout. Refer to [[Layout]] functional specs for details

###### Properties and values

|        | props     | values  |
|:-------|:----------|:--------|
| `5.1`  | `type`    | `4-12`  |
| `5.2`  | `nested`  | `false` |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)  See [[Video]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
