`Core` <!-- category start -->
`Layout component`
<!-- category end -->

The [[Content block]] is a reusable core component used to help you build more
complex patterns by placing them within the [[Carbon 2x grid]] or a
[[Content section]]. Many of the options available at this level are optional
providing you with more flexibility.

<!-- ![image](https://user-images.githubusercontent.com/3793636/119082616-0eebe000-b9c4-11eb-8e2a-fcabf8dad107.png) -->

![content-block-static](https://user-images.githubusercontent.com/3793636/121604082-82a36a80-ca0f-11eb-9b51-e44712b477f2.jpg)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Heading](#user-content-1-heading)
- [2. Copy](#user-content-2-copy)
- [3. Children](#user-content-3-children)
- [4. CTA](#user-content-4-cta)
- [5. Aside](#user-content-5-aside)
  - [5.3 Layout](#user-content-53-layout)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->5<!-- dependencyCount end -->)</summary><br />

- [[Data model]]
- [[Markdown utility]]
- [[Link list]]
- [[Layout]]
- [[CTA]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (11)</summary><br />

 - [[ Content block accordion ]]
 - [[ CTA block ]]
 - [[ Card section offset ]]
 - [[ Content block cards ]]
 - [[ Content block horizontal ]]
 - [[ Content block media ]]
 - [[ Content block mixed groups ]]
 - [[ Content block segmented ]]
 - [[ Content block simple ]]
 - [[ Lead space block ]]
 - [[ Logo grid ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (18)</summary><br />


**[[ CTA ]]** (1)
- <a href="CTA#:~:text=Content%20block">***Content block***</a>

**[[ Content block accordion ]]** (1)
- <a href="Content-block-accordion#:~:text=Content%20block%20accordion%20is%20made%20up%20of%20a%20Content%20block%20with">Content block accordion is made up of a ***Content block*** with</a>

**[[ Content block cards ]]** (1)
- <a href="Content-block-cards#:~:text=the%20Card%20group%20inside%20the%20Content%20block%20children">the Card group inside the ***Content block*** children</a>

**[[ Content block horizontal ]]** (3)
- <a href="Content-block-horizontal#:~:text=Content%20block%20provides%20us%20the%20visual%20consistency%20of%20our%20other">***Content block*** provides us the visual consistency of our other...</a>
- <a href="Content-block-horizontal#:~:text=See%20Content%20block%20for%20more">See ***Content block*** for more</a>
- <a href="Content-block-horizontal#:~:text=or%20more_**%20within%20the%20Content%20block">or more_** within the ***Content block***</a>

**[[ Content block media ]]** (1)
- <a href="Content-block-media#:~:text=Content%20block%20media%20is%20a%20decorator%20of%20the%20Content%20block%2C">...Content block media is a decorator of the ***Content block***,</a>

**[[ Content block mixed groups ]]** (1)
- <a href="Content-block-mixed-groups#:~:text=block%20mixed%20groups%20component%20leverages%20the%20Content%20block">...block mixed groups component leverages the ***Content block***</a>

**[[ Content block simple ]]** (1)
- <a href="Content-block-simple#:~:text=Content%20block%20simple%20is%20a%20decorator%20of%20the%20Content%20block%2C">...Content block simple is a decorator of the ***Content block***,</a>

**[[ Content group cards ]]** (1)
- <a href="Content-group-cards#:~:text=a%20Content%20block.%20It%20includes%20a%20section%20heading%20with%20any%20number">a ***Content block***. It includes a section heading with any number...</a>

**[[ Content group pictograms ]]** (1)
- <a href="Content-group-pictograms#:~:text=Content%20block.%20It%20includes%20Content%20group%20with%20any%20number">***Content block***. It includes Content group with any number...</a>

**[[ Content group ]]** (1)
- <a href="Content-group#:~:text=Content%20block%20level%20component.%20It%20can%20have%201%20or%20more%20children%2C">***Content block*** level component. It can have 1 or more children,...</a>

**[[ Content section ]]** (1)
- <a href="Content-section#:~:text=Is%20this%20an%20%60H2%60%20even%20when%20it%20has%20a%20child%20of%20Content%20block%20that%20is%20also">Is this an `H2` even when it has a child of ***Content block*** that is also</a>

**[[ Lead space block ]]** (1)
- <a href="Lead-space-block#:~:text=Content%20block">***Content block***</a>

**[[ Link list ]]** (1)
- <a href="Link-list#:~:text=of%20a%20main%20Content%20block">of a main ***Content block***</a>

**[[ Writing functional specs ]]** (3)
- <a href="Writing-functional-specs#:~:text=Check%20out%20Content%20block%20to%20see%20how%20it%20leverages%20the%20anatomy">Check out ***Content block*** to see how it leverages the anatomy</a>
- <a href="Writing-functional-specs#:~:text=See%20the%20example%20below%20to%20see%20how%20Content%20block%20was%20abstracted">See the example below to see how ***Content block*** was abstracted</a>
- <a href="Writing-functional-specs#:~:text=_An%20example%20using%20Content%20block">_An example using ***Content block***</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/99481428439)

<br />
</details>

<hr width="40%" />

<br />

### 1. Heading

`optional` `string`

An optional short `String` of text to indicate a change in topic at an `H2`
heading level.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. Copy

`optional` `markdown`

An optional `String` of text formatted using the [[Markdown utility]]. It
provides the component with a high level overview of its content.

###### Only include

> All other options should be ignored.

|       | props             | description                                        |
| :---- | :---------------- | :------------------------------------------------- |
| `2.1` | `*italic*`        | The italic option should be included.              |
| `2.2` | `<p>new line</p>` | The new line paragraph feature should be included. |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Markdown utility]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 3. Children

`optional` `container`

An optional container area that child components, and other content types can be
passed into.

###### Example

![content-block](https://user-images.githubusercontent.com/3793636/121601206-3f46fd00-ca0b-11eb-9b38-7113fb525854.gif)

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 4. CTA

`optional` `component`

An optional [[CTA]] that allows a user to navigate to related content.

###### Properties and values

|       | props   | values                       |
| :---- | :------ | :--------------------------- |
| `4.1` | `type`  | All types                    |
| `4.2` | `style` | All styles except for `card` |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[CTA]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 5. Aside

`optional` `container`

An optional secondary container for child components, and other content types.
The content provided in this container should be secondary supporting content
towards the component's main content.

###### Logic

|       | condition         | description                                                                                                      |
| :---- | :---------------- | :--------------------------------------------------------------------------------------------------------------- |
| `5.1` | `aside === true`  | If aside is true and contains children then [[Layout]] <sup>[[5.3](#53-layout)]</sup> is used to wrap content.   |
| `5.2` | `aside === false` | If the aside is not provided or missing children than [[Layout]] <sup>[[5.3](#53-layout)]</sup> is NOT included. |

###### Example

![content-block-aside](https://user-images.githubusercontent.com/3793636/121902980-72c8a680-cced-11eb-8635-1531dff0b4e2.gif)

#### 5.3 Layout

`built-in` `component`

If rendered the [[Layout]] component helps lay the main content and the Aside
<sup>[[5](#5-aside)]</sup> container next to each other properly within the [[Carbon 2x grid]].

###### Properties and values

|         | props    | values |
| :------ | :------- | :----- |
| `5.3.1` | `type`   | `8-4`  |
| `5.3.2` | `nested` | `true` |

> ![image](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Layout]] for more information.

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
