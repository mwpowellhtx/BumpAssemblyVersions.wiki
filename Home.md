## Overview

[`BumpAssemblyVersions`](https://github.com/mwpowellhtx/BumpAssemblyVersions) is an *MSBuild 15+* based task that bumps the versions of a *Visual Studio* project. Testing done on *CSharp* projects only, i.e. `.csproj` or `AssemblyInfo.cs` files, at this time. We support both the SDK style `.csproj` as well as legacy project files, although the protocol recommendations are a bit different between the two styles.

![BumpAssemblyVersion (NuGet)](https://img.shields.io/nuget/v/BumpAssemblyVersions?label=BumpAssemblyVersions%20(NuGet))

### Objectives

I wanted to automate a seamless version bumping mechanism for my projects as I continued to work on them, yet with a variety of strategies and choices in terms of how I decided to bump the versions. Along these lines, I evaluated a couple of projects as potential fits for this purpose, both of which informed my approaching the problem at hand, but neither of which adequately solved the issue in its entirety, in my professional opinion.

I took a look at [_MSBump_](https://github.com/BalassaMarton/MSBump), which in and of itself, basically did what I wanted it to do. However, it lacked in terms of the versions I can influence, and in terms of the breadth of bumping strategies. Credit where it is due, at the time of this writing, it seems as though the repository has been public archived; we are unaware of any direct migration paths from this particular package source, outside `BumpAssemblyVersions`, of course, which we strongly recommend.

I also took a look at [_Precision Infinity Automatic Versions_](https://marketplace.visualstudio.com/items?itemName=PrecisionInfinity.AutomaticVersions), which did offer the breadth of versioning strategies, but which was too invasive, in my opinion, in terms of hooking into my projects, let alone the painful installation procedure. As far as we are aware, at the time of this writing, `AV` has released in a `v2` since we last discovered its existence.

[VS marketplace shields issue]: <> (Expose version etc from Visual Studio Marketplace badges https://github.com/badges/shields/issues/10246)

![MSBump (NuGet)](https://img.shields.io/nuget/v/MSBump?label=MSBump%20(NuGet))
![Precision Infinity Automatic Versions (Visual Studio Marketplace)](https://img.shields.io/visual-studio-marketplace/d/PrecisionInfinity.AutomaticVersions?label=Precision%20Infinity%20Automatic%20Versions%20(Visual%20Studio%20Marketplace))

Take aways from this, at least in this professional's opinion, gone are the days of installed extensions, I think. If you are not delivering at least a [`VSIX`](https://learn.microsoft.com/en-us/visualstudio/extensibility/shipping-visual-studio-extensions), let alone a simple [_development only NuGet package_](https://learn.microsoft.com/en-us/nuget/quickstart/install-and-use-a-package-in-visual-studio), chances are your product will be left in the stone ages. Perhaps a naive outlook; I do think the tools `NuGet` package delivery is better, at least in some cases.

Given these two points, I drew from the best of both of these and delivered [`BumpAssemblyVersions`](https://github.com/mwpowellhtx/BumpAssemblyVersions), which has the flexibility of a development only `NuGet` available assembly version bumping package, as well as a breadth of version bumping strategies.

## Table of contents

1. [Usage](Usage.md)
1. [Target files](TargetFiles.md)
1. [Bump version specifications](BumpVersionSpecs.md)
1. [Bump version specification elements](BumpVersionSpecElements.md)
1. [Version providers](VersionProviders.md)
