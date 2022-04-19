`Core` <!-- category start -->
`UI component`
<!-- category end -->

The [[Masthead L0]] component is a required navigational pattern for IBM.com
that displays consistently at the top of each page. It also includes search and
profile services for IBM.com.

![image](https://user-images.githubusercontent.com/3793636/149963869-8d14c5c1-6e71-4388-96b7-ad02bf8e4041.png)

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Logo](#user-content-1-logo)
- [2. Platform label](#user-content-2-platform-label)
- [3. Navigation](#user-content-3-navigation)
- [4. Mobile navigation](#user-content-4-mobile-navigation)
- [5. Search](#user-content-5-search)
- [5.1 Clear CTA](#user-content-51-clear-cta)
- [5.2 Submit CTA](#user-content-52-submit-cta)
- [6. Account](#user-content-6-account)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->5<!-- dependencyCount end -->)</summary><br />

- [[Masthead navigation]]
- [[Search typeahead]]
- [[Masthead account]]
- [[Masthead mobile]]
- [[Carbon tooltip]]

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
  <summary><strong>Back links</strong> (10)</summary><br />


**[[ Masthead account ]]** (1)
- <a href="Masthead-account#:~:text=r1%3A%20Masthead%20L0">r1: ***Masthead L0***</a>

**[[ Masthead mobile ]]** (1)
- <a href="Masthead-mobile#:~:text=r1%3A%20Masthead%20L0">r1: ***Masthead L0***</a>

**[[ Masthead navigation ]]** (1)
- <a href="Masthead-navigation#:~:text=r1%3A%20Masthead%20L0">r1: ***Masthead L0***</a>

**[[ Masthead ]]** (6)
- <a href="Masthead#:~:text=Masthead%20component%20brings%20the%20Masthead%20L0%20and%20Masthead%20L1%20together%20into%20a%20single">Masthead component brings the ***Masthead L0*** and Masthead L1 together into a single...</a>
- <a href="Masthead#:~:text=%600.0.7%60%20%7C%20%60Masthead%20L1%20%3D%3D%3D%20false%60%20%7C%20Masthead%20L0%20gets%20%60primarySticky%60%20state%20if%20Masthead%20L1%20is">...`0.0.7`  | `Masthead L1 === false`             | ***Masthead L0*** gets `primarySticky` state if Masthead L1 is...</a>
- <a href="Masthead#:~:text=L1%20gets%20%60primarySticky%60%20state%20if%20present.%20Masthead%20L0%20gets%20%60secondarySticky%60%20state.">...L1 gets `primarySticky` state if present. ***Masthead L0*** gets `secondarySticky` state.</a>
- <a href="Masthead#:~:text=%601.0.1%60%20%7C%20%60L1%20%3D%3D%3D%20true%60%20%7C%20Hide%20Masthead%20L0%20navigation%20if%20Masthead%20L1">`1.0.1` | `L1 === true` | Hide ***Masthead L0*** navigation if Masthead L1...</a>
- <a href="Masthead#:~:text=See%20Masthead%20L0%20for%20more">See ***Masthead L0*** for more</a>
- <a href="Masthead#:~:text=is%20present%20use%20those%20navigation%20items%20over%20Masthead%20L0%20navigation%20items%20within%20the%20Masthead%20mobile.">...is present use those navigation items over ***Masthead L0*** navigation items within the Masthead mobile....</a>

**[[ Mega menu ]]** (1)
- <a href="Mega-menu#:~:text=is%20a%20component%20that%20is%20used%20in%20tandem%20with%20the%20Masthead%20L0">...is a component that is used in tandem with the ***Masthead L0***</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Box folder](https://ibm.ent.box.com/folder/59063660753)

<br />
</details>

<hr width="40%" />

<br />

#### 1. Logo

`required` `SVG`

Logo CTA that displays the logo of the organization and allows the user to navigate back to the site’s homepage.

###### Modifiers

|         | name      | description                                                  |
| :------ | :-------- | :----------------------------------------------------------- |
| `1.0.0` | `default` | The default IBM logo is used.                                |
| `1.0.1` | `custom`  | A custom logo overrides default if provided by data/adopter. |

###### Logic

|         | name           | description                                                                     |
| :------ | :------------- | :------------------------------------------------------------------------------ |
| `1.0.2` | `startDate`    | `startDate` determines when a custom logo, and tooltip should start displaying. |
| `1.0.3` | `custom`       | `endDate` determines when a custom logo, and tooltip should be removed/hidden.  |
| `1.0.4` | `logo-divider` | Only display divider if Navigation <sup>[3](#3-navigation)</sup> is provided.   |

> This allows for planning and releasing in advance.

###### Events

|         | name      | description                              |
| :------ | :-------- | :--------------------------------------- |
| `1.0.5` | `onClick` | Navigates back to the homepage.          |
| `1.0.6` | `hover`   | Displays tooltip if content is provided. |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Carbon tooltip]] for more details.

<br /><br />

#### 2. Platform label

`optional` `CTA`

Text CTA that displays the name of a platform and allows users to navigate to the platform’s landing page.

###### Events

|         | name      | description                  |
| :------ | :-------- | :--------------------------- |
| `2.0.0` | `onClick` | Navigates to the target URL. |

###### Logic

|         | condition                 | description                                                           |
| :------ | :------------------------ | :-------------------------------------------------------------------- |
| `2.0.1` | `Navigation === true`     | Only display if Navigation <sup>[3](#3-navigation)</sup> is provided. |
| `2.0.2` | `viewport width <= 800px` | Platform name is hidden, moves to [[Masthead mobile]]                 |

<br /><br />

#### 3. Navigation

`optional` `component`

###### Logic

|         | condition                 | description                                        |
| :------ | :------------------------ | :------------------------------------------------- |
| `3.0.0` | `true`                    | Visible by `default`                               |
| `3.0.1` | `false`                   | Hidden if set to explicitly `false`                |
| `3.0.2` | `viewport width <= 800px` | Navigation is hidden, moves to [[Masthead mobile]] |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Masthead navigation]] for more details.

<br /><br />

#### 4. Mobile navigation

`optional` `component`

###### Logic

|         | condition                | description                                                          |
| :------ | :----------------------- | :------------------------------------------------------------------- |
| `4.0.0` | `true`                   | Visible by `default`                                                 |
| `4.0.1` | `false`                  | Hidden if set to explicitly `false`                                  |
| `4.0.2` | `viewport width > 800px` | Mobile navigation is hidden, use to [[Masthead navigation]] instead. |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Masthead mobile]] for more details.

<br /><br />

#### 5. Search

`optional` `component`

###### Logic

|         | condition               | description                                |
| :------ | :---------------------- | :----------------------------------------- |
| `5.0.0` | `open = true`           | Visible by `default`.                      |
| `5.0.1` | `open = false`          | Hidden if set to explicitly `false`        |
| `5.0.1` | `open = true && onLoad` | Value is fixed and search can't be closed. |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Search typeahead]] for more details.

#### 5.1 Clear CTA

###### Events

|         | name    | description         |
| :------ | :------ | :------------------ |
| `5.1.1` | `click` | Clear search value. |

###### Logic

|         | condition               | description                                      |
| :------ | :---------------------- | :----------------------------------------------- |
| `5.1.2` | `click && open = false` | Search input is collapsed and hidden `onClick`.  |
| `5.1.3` | `click && open = true`  | Search input remains open and visible `onClick`. |

#### 5.2 Submit CTA

###### Modifiers

|         | name  | value  | description                                   |
| :------ | :---- | :----- | :-------------------------------------------- |
| `5.0.2` | `cta` | `true` | Fixes prop to include cta in masthead search. |

###### Logic

|         | condition               | description                                                              |
| :------ | :---------------------- | :----------------------------------------------------------------------- |
| `#.#.#` | `click && open = false` | Sets search open state to `true`.                                        |
| `#.#.#` | `click && open = true`  | Submits search query and navigates to search page if valid search query. |

###### Example

<a href="https://user-images.githubusercontent.com/3793636/149965553-60ab7a09-cc47-4868-865d-d655d30503e6.png" target="_blank"><img src="https://user-images.githubusercontent.com/3793636/149965553-60ab7a09-cc47-4868-865d-d655d30503e6.png" width="320px" /></a>

<br /><br />

#### 6. Account

`optional` `component`

###### Logic

|         | condition | description                         |
| :------ | :-------- | :---------------------------------- |
| `6.0.0` | `true`    | Visible by `default`                |
| `6.0.1` | `false`   | Hidden if set to explicitly `false` |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See [[Masthead account]] for more details.
