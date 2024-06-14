## Version providers

The prefixed `ProviderTemplate` attribute is always required. The attribute value itself may be any unique prefix selecting one of the following _Version Providers_. For instance, `DayOfYearVersionProvider`, then you may shorten that to `DayOfYear` or even `DayOf`, and the task will select the correct provider. You may not, however, shorten that to `Day` as that would lead to a confusion between `DayOfYearVersionProvider` and `DayVersionProvider`, in this particular instance. Rinse and repeat for the several [_Version Elements_](../wiki/BumpVersionSpecElements).

|Version Provider|Description|
|----------------|-----------|
|`DayOfYearVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Day of Year in the form `d`.|
|`DayVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Day of the Month in the form `d`.|
|`DeltaDays1900VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `1900`.|
|`DeltaDays1970VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `1970`.|
|`DeltaDays1980VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `1980`.|
|`DeltaDays1990VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `1990`.|
|`DeltaDays2000VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `2000`.|
|`DeltaDays2010VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `2010`.|
|`DeltaDays2020VersionProvider` <sup>\[[1](#date-time-based-version-provider)\]</sup>|Yields the number of Days that occurred since `2020`.|
|`HourMinuteMultipartVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Hour and Minute multipart element in the form `hhMM`.|
|`IncrementVersionProvider` <sup>\[[2](#version-provider-may-reset)\]</sup>||
|`MinutesSinceMidnightVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Minutes Since Midnight element.|
|`MonthDayOfMonthMultipartVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Month and Day of the Month multipart element in the form `MMDD`.|
|`MonthVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Month element in the form `M`.|
|`NoOpVersionProvider` <sup>\[[3](#version-provider-for-internal-use-only)\]</sup>|The _No Op_ provider is used when no provider was specified. It assumes a pass through for whatever the [version element](#bump-version-element-specifications) might have been.|
|`PreReleaseIncrementVersionProvider` <sup>\[[2](#version-provider-may-reset)\]</sup>||
|`SecondsSinceMidnightVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Seconds Since Midnight element.|
|`ShortYearDayOfYearMultipartVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Short Year and Day of Year multipart element in the form `YYDDD`.|
|`ShortYearVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Short Year element in the form `YY`.|
|`UnknownVersionProvider` <sup>\[[3](#version-provider-for-internal-use-only)\]</sup>|The _Unknown_ provider is used when an unknown specification was given by the consumer. There is no fall back position other than to assume failure at that point.|
|`YearDayOfYearMultipartVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Year and Day of Year multipart element in the form `YYYYDDD`.|
|`YearVersionProvider` <sup>\[[1](#date-time-based-version-provider) [4](#version-provider-right-justified-zero-padded)\]</sup>|Yields the Year element in the form `YYYY`.|

---
<sup>\[<a name="date-time-based-version-provider">1</a>\] All _Version Providers_ support a `Timestamp`, but some depend on it as essential to their operation. In addition, you may specify whether to [`UseUtc`](../wiki/BumpVersionSpecElements#version-provider-attributes) either for the individual [_Elements_](../wiki/BumpVersionSpecElements) or for the [_Specification_](../wiki/BumpVersionSpecs) as a whole.</sup>

<sup>\[<a name="version-provider-may-reset">2</a>\] Some *Version Providers* support whether it `May Reset`, either for the individual [_Elements_](../wiki/BumpVersionSpecElements) or for the [_Specification_](../wiki/BumpVersionSpecs) as a whole. If any of the *more significant* providers `Changed` in any way, then the affected provider will reset.</sup>

<sup>\[<a name="version-provider-for-internal-use-only">3</a>\] Some _Version Providers_ are `For Internal Use Only`.</sup>

<sup>\[<a name="version-provider-right-justified-zero-padded">4</a>\] All version providers yield right justified zero padded textual results using an intuitive, appropriate number of digits.</sup>