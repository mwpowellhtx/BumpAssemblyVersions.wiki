## Bump version specification elements

After determining the [_versions to include_](../wiki/BumpVersionSpecs), the next thing is to decide on which elements to involve in the overall strategy. In doing so, there are _four_, sometimes _five_, such elements which which may be configured, _Major_, _Minor_, _Patch_, _Build_, and, sometimes, _Release_.

Consumers choose not only the [_Version Provider_](../wiki/VersionProviders), which will be covered in a subsequent section, but also the [_Version Provider Attributes_](../wiki\VersionProviders), which require a little more in depth presentation up front.

Version elements in order of significants, most significant first:

|Element|Provider Template|
|---|---|
|`Major`|MajorProviderTemplate|
|`Minor`|MinorProviderTemplate|
|`Patch`|PatchProviderTemplate|
|`Build`|BuildProviderTemplate|
|`Release`|ReleaseProviderTemplate|

### Version provider attributes

Unless otherwise indicated, attributes must all be prefixed with the desired [_version element_](#bump-version-specification-elements), i.e. `[Major|Minor|Patch|Build|Release]ProviderTemplate`. The `ProviderTemplate` suffix itself [_is always required_](../wiki/VersionProviders), which instructs the algorithm which versioning components to which to apply strategies. Whereas the prefixes are optional, through which consumers may be more specific where to apply the strategies.

|Element Attribute|Type|Values|Description|
|---|---|---|---|
|`CreateNew` <sup>\[[3](#spec-only-attribute)\]</sup>|`Boolean`|`true \| false`|Indicates whether the version may be created afresh when it is discovered not to exist prior to build.|
|`DefaultVersion` <sup>\[[3](#spec-only-attribute)\]</sup>|`Text`|`MAJOR.MINOR[.PATCH[.BUILD]][-RELEASE]`|Generally given in the specified form. `MAJOR` and `MINOR` elements are both required no matter what. `PATCH` and `BUILD` are both optional, but if `BUILD` is present, so must `PATCH`. `RELEASE` is entirely optional regardless.|
|`IncludeWildcard` <sup>\[[1](#bump-version-spec-attribs) [2](#version-provider-attrib-prefixes)\]</sup>|`Boolean`|`true \| false`|Indicates whether any of the elements may be the wildcard (`\*`). This is assumed to be the last unspecified version element; for example, if _Major_ and _Minor_ elements are specified, then _Patch_ is assumed to be the wildcard.|
|`MayReset` <sup>\[[1](#bump-version-spec-attribs) [2](#version-provider-attrib-prefixes)\]</sup>|`Boolean`|`true \| false`|Indicates whether the [_version element_](#bump-version-element-specifications) may reset. Reset occurs when any of the more significant elements have changed in any way.|
|`UseUtc` <sup>\[[1](#bump-version-spec-attribs) [2](#version-provider-attrib-prefixes)\]</sup>|`Boolean`|`true \| false`|Indicates whether to use [_coordinated universal time_](https://en.wikipedia.org/wiki/Coordinated_Universal_Time), namely [`DateTime.UtcNow`](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.utcnow), or the [_converted universal time_](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.touniversaltime) of the task at the time of the build.|
|`Label` <sup>\[[4](#release-increment-version-provider-specific)\]</sup> |`Text`|`[a-zA-Z]+`|Any textual label decorating the release label version provider.|
|`ValueWidth` <sup>\[[4](#release-increment-version-provider-specific)\]</sup> |`Integer`|`[0-9]+`|Any integer numeric value indicating desired width of the release label incremental value.|
|`ShouldDiscard` <sup>\[[4](#release-increment-version-provider-specific)\]</sup> |`Boolean`|`true \| false`|Indicates whether the release label, whatever it happened to be, should be discarded.|

---
<sup>\[<a name="bump-version-spec-attribs">1</a>\] Attributes provided without _Version Provider Prefixes_ <sup>\[[2](#version-provider-attrib-prefixes)\]</sup> apply for all _elements_ given by the [_Specification_](../wiki/BumpVersionSpecs).</sup>

<sup>\[<a name="version-provider-attrib-prefixes">2</a>\] Some Bump Version Attributes may be specified for individual Version Providers as follows: `[Major|Minor|Patch|Template|Release]ProviderTemplate AttributeName`. As indicated here, this prefix is optional; when not specified, the attribute applies for the whole [_Specification_](../wiki/BumpVersionSpecs).</sup>

<sup>\[<a name="spec-only-attribute">3</a>\] These attributes are all [_Specification_](../wiki/BumpVersionSpecs) only attributes. That is, they apply for the _Specification_ as a whole and are not part of the individual specification _elements_.</sup>

<sup>\[<a name="release-increment-version-provider-specific">4</a>\] These attributes apply only for the `PreReleaseIncrementVersionProvider`.</sup>