`Standard` <!-- category start -->
`Data model`
<!-- category end -->

This ContentModel is a standard content structure to be used across the IBM.com
Library. It defines, and standardizes the content hierarchy in a way that allows
us to be consistent and speak the same language as we build out new components.

<hr width="40%" />

<!-- toc start -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Data model](#user-content-1-data-model)
- [2. SVG data model](#user-content-2-svg-data-model)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->3<!-- dependencyCount end -->)</summary><br />

- [[Image]]
- [[Markdown utility]]
- [[CTA]]

<br />
</details>

<!-- usedby start --><!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (1)</summary><br />


**[[ Writing functional specs ]]** (1)
- <a href="Writing-functional-specs#:~:text=Data%20model%20is%20a%20shared%20architecture%20of%20content%20across%20all">***Data model*** is a shared architecture of content across all...</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details>
  <summary><strong>Resources</strong></summary><br />

<br />
</details>

<hr width="40%" />

<br />

### 1. Data model

| data           | type                                    |
| :------------- | :-------------------------------------- |
| `image`        | [[Image]]                               |
| `svg`          | SVG <sup>[[2](#2-svg-data-model)]</sup> |
| `eyebrow`      | `String`                                |
| `heading`      | `Object`                                |
| `heading.type` | `String`                                |
| `heading.copy` | `String`                                |
| `copy`         | [[Markdown utility]]                    |
| `children`     | `Object`                                |
| `cta`          | [[CTA]]                                 |

<br />[Back to top](#wiki-wrapper)<br /><br /><br />

### 2. SVG data model

|                | data            | type                 |                                                                                         |
| :------------- | :-------------- | :------------------- | :-------------------------------------------------------------------------------------- |
| _`(required)`_ | `src`           | `String` or `Object` | `SVG`                                                                                   |
|                | `...otherProps` | `Attributes`         | Attributes like `ariaLabel`, or `aria-hidden` can be passed in and applied to the `SVG` |

<br />[Back to top](#wiki-wrapper)<br /><br /><br />
