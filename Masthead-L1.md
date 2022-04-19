`Core` <!-- category start -->
`UI component`
<!-- category end -->

The [[Masthead L1]] component is an optional navigational pattern for IBM.com
that allows adopters to add an additional micro navigation across a
topic/category of pages.

![image](https://user-images.githubusercontent.com/3793636/149961723-1f080e10-7224-4f9a-81a4-62f358d8cb61.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Site name](#user-content-1-site-name)
- [2. Navigation](#user-content-2-navigation)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->1<!-- dependencyCount end -->)</summary><br />

- [[Masthead navigation]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (1)</summary><br />

 - [[ Masthead ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (7)</summary><br />


**[[ Masthead mobile ]]** (1)
- <a href="Masthead-mobile#:~:text=r2%3A%20Masthead%20L1">r2: ***Masthead L1***</a>

**[[ Masthead navigation ]]** (1)
- <a href="Masthead-navigation#:~:text=r2%3A%20Masthead%20L1">r2: ***Masthead L1***</a>

**[[ Masthead ]]** (5)
- <a href="Masthead#:~:text=component%20brings%20the%20Masthead%20L0%20and%20Masthead%20L1%20together%20into%20a%20single%20component%20for%20adopters%20to">...component brings the Masthead L0 and ***Masthead L1*** together into a single component for adopters to...</a>
- <a href="Masthead#:~:text=%7C%20Masthead%20L0%20gets%20%60primarySticky%60%20state%20if%20Masthead%20L1%20is%20not%20present.">...| Masthead L0 gets `primarySticky` state if ***Masthead L1*** is not present.</a>
- <a href="Masthead#:~:text=%3D%3D%3D%20true%60%20%7C%20Hide%20Masthead%20L0%20navigation%20if%20Masthead%20L1%20%3Csup%3E%5B2%5D(%232-masthead-l1)%3C%2Fsup%3E%20is%20present.">...=== true` | Hide Masthead L0 navigation if ***Masthead L1*** <sup>[2](#2-masthead-l1)</sup> is present.</a>
- <a href="Masthead#:~:text=%601.1.1%60%20%7C%20%60L1%20navigation%20%3D%3D%3D%20true%60%20%7C%20If%20Masthead%20L1's%20%3Csup%3E%5B2%5D(%232-masthead-l1)%3C%2Fsup%3E%20navigation%20is">`1.1.1` | `L1 navigation === true` | If ***Masthead L1***'s <sup>[2](#2-masthead-l1)</sup> navigation is...</a>
- <a href="Masthead#:~:text=See%20Masthead%20L1%20for%20more">See ***Masthead L1*** for more</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/118448193520)

<br />
</details>

<hr width="40%" />

<br />

###### Logic

|         | condition                 | description                                                |
| :------ | :------------------------ | :--------------------------------------------------------- |
| `0.0.1` | `viewport width <= 800px` | [[Masthead L1]] is hidden, moves under [[Masthead mobile]] |

<br />

#### 1. Site name

`required` `CTA`

The site name is an optional link that links the user to a parent hierarchical structure within the IBM IA

###### Events

|         | name      | description                  |
| :------ | :-------- | :--------------------------- |
| `1.0.0` | `onClick` | Navigates to the target URL. |

<br /><br />

#### 2. Navigation

`optional` `component`

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Masthead navigation]] for more details.
