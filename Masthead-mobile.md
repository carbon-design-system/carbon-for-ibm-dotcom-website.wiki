`Core` <!-- category start -->
`UI component`
<!-- category end -->

The masthead mobile menu should be used at smaller breakpoints, allowing for a better experience and accessibility for those on mobile devices.

<a href="https://user-images.githubusercontent.com/3793636/149967528-e3e7f045-be9e-4689-ba88-20975e079fd0.png" target="_blank"><img src="https://user-images.githubusercontent.com/3793636/149967528-e3e7f045-be9e-4689-ba88-20975e079fd0.png" width="400px" /></a>

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [1. Mobile toggle](#user-content-1-mobile-toggle)
- [2. Menu](#user-content-2-menu)
  - [2.1 menu back button](#user-content-21-menu-back-button)
  - [2.2 menu title](#user-content-22-menu-title)
  - [2.3 menu item](#user-content-23-menu-item)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->2<!-- dependencyCount end -->)</summary><br />

- [[Link with icon]]
- [[Carbon icons]]

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (1)</summary><br />

 - [[ Masthead L0 ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (5)</summary><br />


**[[ Masthead L0 ]]** (3)
- <a href="Masthead-L0#:~:text=%3C%3D%20800px%60%20%7C%20Platform%20name%20is%20hidden%2C%20moves%20to%20Masthead%20mobile">...<= 800px` | Platform name is hidden, moves to ***Masthead mobile***</a>
- <a href="Masthead-L0#:~:text=width%20%3C%3D%20800px%60%20%7C%20Navigation%20is%20hidden%2C%20moves%20to%20Masthead%20mobile">...width <= 800px` | Navigation is hidden, moves to ***Masthead mobile***</a>
- <a href="Masthead-L0#:~:text=See%20Masthead%20mobile%20for%20more">See ***Masthead mobile*** for more</a>

**[[ Masthead L1 ]]** (1)
- <a href="Masthead-L1#:~:text=800px%60%20%7C%20Masthead%20L1%20is%20hidden%2C%20moves%20under%20Masthead%20mobile">...800px` | Masthead L1 is hidden, moves under ***Masthead mobile***</a>

**[[ Masthead ]]** (1)
- <a href="Masthead#:~:text=over%20Masthead%20L0%20navigation%20items%20within%20the%20Masthead%20mobile.">...over Masthead L0 navigation items within the ***Masthead mobile***.</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>

<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [[Masthead L0]]
- r2: [[Masthead L1]]

<br />
</details>

<hr width="40%" />

<br />

###### States

|         | name   | description                 |           |
| :------ | :----- | :-------------------------- | :-------- |
| `0.1.1` | Closed | Closed to hide menu items.  | `default` |
| `0.1.2` | Open   | Opens to reveal menu items. |           |

<br /><br />

#### 1. Mobile toggle

###### Events

|         | name    | description                                                      |
| :------ | :------ | :--------------------------------------------------------------- |
| `1.0.1` | `click` | Toggles open <sup>0.1.2</sup> and closed <sup>0.1.1</sup> state. |

###### Logic

|         | condition           | description                                                                                |
| :------ | :------------------ | :----------------------------------------------------------------------------------------- |
| `1.0.2` | `open/closed state` | Icon transitions depending on the open <sup>0.1.2</sup> and closed <sup>0.1.1</sup> state. |

> ![callout](https://user-images.githubusercontent.com/3793636/117873919-f6faba80-b265-11eb-81a5-039bdcd822e8.png)
> See the design specs <sup>[r1](#resources)</sup> for details

<br /><br />

#### 2. Menu

###### Logic

|         | condition           | description                                                |
| :------ | :------------------ | :--------------------------------------------------------- |
| `2.0.1` | `vertical overflow` | Menu scrolls vertically if the content exceeds its height. |

###### Events

|         | name        | description                                               |
| :------ | :---------- | :-------------------------------------------------------- |
| `2.0.2` | `to child`  | Animates panels right to left revealing the child panel.  |
| `2.0.3` | `to parent` | Animates panels left to right revealing the parent panel. |

<br />

##### 2.1 menu back button

###### Events

|         | name    | description                               |
| :------ | :------ | :---------------------------------------- |
| `2.1.1` | `click` | Triggers to parent event <sup>2.0.3</sup> |

###### Logic

|         | condition    | description     |
| :------ | :----------- | :-------------- |
| `2.1.2` | `level 1`    | Hide element    |
| `2.1.3` | `level 2 <=` | Display element |

<br />

##### 2.2 menu title

The menu title gets its content from its parent item.

<br />

##### 2.3 menu item

The menu item can either be a direct link, or a menu item to a child panel.

###### States

|         | name     | description                                                      |
| :------ | :------- | :--------------------------------------------------------------- |
| `2.3.1` | Selected | Indicates the user is on this, or a descendent of the page link. |

> ![blocker](https://user-images.githubusercontent.com/3793636/117873641-a6835d00-b265-11eb-8433-8c9c73a2e999.png)
> Only one selected state per level. If more then one item is set to slected the first in the list wins out.

###### Modifiers

|         | name     | description                                                                                      |
| :------ | :------- | :----------------------------------------------------------------------------------------------- |
| `2.3.2` | `active` | Sets item to Selected <sup>1.0.1</sup> state. Autogenerated unless adopter explicitly overrides. |

###### Logic

|         | condition                        | description                                                                              |
| :------ | :------------------------------- | :--------------------------------------------------------------------------------------- |
| `2.3.3` | `Descendant with selected state` | If an item's descendent has a selected state, than this item adopts that selected state. |

<br />

###### 2.3.1 menu item link

###### Events

|           | name    | description                 |
| :-------- | :------ | :-------------------------- |
| `2.3.1.1` | `click` | Navigates to targetted URL. |

<br />

###### 2.3.2 menu item menu

###### Events

|           | name    | description                              |
| :-------- | :------ | :--------------------------------------- |
| `2.3.2.1` | `click` | Triggers to child event <sup>2.0.2</sup> |
