`Core` <!-- category start -->
`Service`
<!-- category end -->

The Video service intakes a Kaltura player <sup>[[r1](#resources)]</sup> `videoId` and fetches the video and associated meta data from Kaltura Media Center.

> ![image](https://user-images.githubusercontent.com/3793636/117873641-a6835d00-b265-11eb-8433-8c9c73a2e999.png) WIP. Need to verify with dev.

<hr width="40%" />

<!-- toc start open="true" depthStart="3" depthEnd="5" -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [Input](#user-content-input)
- [Output](#user-content-output)


<br />
</details>
<!-- toc end -->

<details open="true">
  <summary><strong>Dependencies</strong> (<!-- dependencyCount start -->1<!-- dependencyCount end -->)</summary><br />

- Kaltura API <sup>[[r1](#resources)]</sup>

<br />
</details>

<!-- usedby start -->
<details>
  <summary><strong>Used by</strong> (3)</summary><br />

 - [[ CTA ]]
 - [[ Lightbox media viewer ]]
 - [[ Video ]]


<br />
</details>
<!-- usedby end -->

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong> (15)</summary><br />


**[[ CTA ]]** (9)
- <a href="CTA#:~:text=video%20type%20CTA%20uses%20the%20Video%20service%20to%20populate%20the%20CTA%20and%20Lightbox%20media">video type CTA uses the ***Video service*** to populate the CTA and Lightbox media...</a>
- <a href="CTA#:~:text=%602.1.2%60%20%7C%20%60video.id%20%26%26%20copy%60%20%7C%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20not%20defined.">`2.1.2` | `video.id && copy` | pre-filled by ***Video service***'s `name` if not defined.</a>
- <a href="CTA#:~:text=%602.2.2%60%20%7C%20%60video.id%20%26%26%20copy%60%20%7C%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20not%20defined.">`2.2.2` | `video.id && copy` | pre-filled by ***Video service***'s `name` if not defined.</a>
- <a href="CTA#:~:text=%602.3.2%60%20%7C%20%60video.id%20%26%26%20heading%60%20%7C%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20not%20defined%20or%20explicitly%20set%20to">...`2.3.2` | `video.id && heading` | pre-filled by ***Video service***'s `name` if not defined or explicitly set to...</a>
- <a href="CTA#:~:text=%602.3.4%60%20%7C%20%60video.id%20%26%26%20cta%20copy%60%20%7C%20pre-filled%20by%20Video%20service's%20%60duration%60%20if%20not%20defined%20or%20explicitly%20set%20to">...`2.3.4` | `video.id && cta copy` | pre-filled by ***Video service***'s `duration` if not defined or explicitly set to...</a>
- <a href="CTA#:~:text=%602.4.2%60%20%7C%20%60video.id%20%26%26%20heading%60%20%7C%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20not%20defined.">...`2.4.2` | `video.id && heading` | pre-filled by ***Video service***'s `name` if not defined.</a>
- <a href="CTA#:~:text=%602.4.4%60%20%7C%20%60video.id%20%26%26%20cta%20copy%60%20%7C%20pre-filled%20by%20Video%20service's%20%60duration%60%20if%20not%20explicitly%20set%20to%20%60false%60.">...`2.4.4` | `video.id && cta copy` | pre-filled by ***Video service***'s `duration` if not explicitly set to `false`.</a>
- <a href="CTA#:~:text=%602.5.2%60%20%7C%20%60video.id%20%26%26%20heading%60%20%7C%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20not%20defined.">...`2.5.2` | `video.id && heading` | pre-filled by ***Video service***'s `name` if not defined.</a>
- <a href="CTA#:~:text=%602.5.4%60%20%7C%20%60video.id%20%26%26%20cta%20copy%60%20%7C%20pre-filled%20by%20Video%20service's%20%60duration%60%20if%20not%20explicitly%20set%20to%20%60false%60.">...`2.5.4` | `video.id && cta copy` | pre-filled by ***Video service***'s `duration` if not explicitly set to `false`.</a>

**[[ Lightbox media viewer ]]** (3)
- <a href="Lightbox-media-viewer#:~:text=%60ID%60%20%7C%20If%20a%20Video%20%60ID%60%20is%20provided%20use%20the%20Video%20service%20to%20get%20Video%20data%20and%20render">...`ID` | If a Video `ID` is provided use the ***Video service*** to get Video data and render</a>
- <a href="Lightbox-media-viewer#:~:text=(default)%60%20%7C%20%60heading%60%20is%20pre-filled%20by%20Video%20service's%20%60name%60%20if%20provided.">...(default)` | `heading` is pre-filled by ***Video service***'s `name` if provided.</a>
- <a href="Lightbox-media-viewer#:~:text=(default)%60%20%7C%20%60copy%60%20here%20is%20pre-filled%20by%20Video%20service's%20%60description%60%20if%20provided.">...(default)` | `copy` here is pre-filled by ***Video service***'s `description` if provided.</a>

**[[ Video ]]** (3)
- <a href="Video#:~:text=custom%20override%20of%20all%20content%20returned%20by%20the%20Video%20service%20except%20video">...custom override of all content returned by the ***Video service*** except video</a>
- <a href="Video#:~:text=%7C%20%60undefined%20(default)%60%20%7CCaption%20prefilled%20by%20Video%20service's%20provided%20name.">...| `undefined (default)` |Caption prefilled by ***Video service***'s provided name.</a>
- <a href="Video#:~:text=%3Csup%3E2%5D(%232-poster-image)%5D%3C%2Fsup%3E%20prefilled%20by%20Video%20service's%20provided%20image.">...<sup>2](#2-poster-image)]</sup> prefilled by ***Video service***'s provided image.</a>


<br />
</details>
<!-- backlinks end -->

<a name="resources"></a>
<details open="true">
  <summary><strong>Resources</strong></summary><br />

- r1: [Kaltura API](http://player.kaltura.com/docs/api)

<br />
</details>

<hr width="40%" />

### Input

| Data name | Type |
| --------- | ---- |
| `videoID` | Number |

### Output

| Data name | Type |  
| --------- | ---- |
| Name | Text |
| Description | Text |
| Duration | Number |
| Poster image | Image |

