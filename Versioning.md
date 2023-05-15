# Introduction

There are two recommended versioning schemes, semantic versioning and calendar versioning.

## Semantic versioning

[Semantic versioning](https://semver.org/), which uses the familiar MAJOR.MINOR.PATCH numeric version string.

From the website summary:

> Given a version number MAJOR.MINOR.PATCH, increment the:
> 
> MAJOR version when you make incompatible API changes
> MINOR version when you add functionality in a backwards compatible manner
> PATCH version when you make backwards compatible bug fixes
>
> Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.

## Calendar versioning

[Calendar versioning](https://calver.org) uses date based versioning. There is a wider spread of usage, but an example is Ubuntu which uses YY.0M, e.g. 4.10 was their first release in October 2004.

From the website summary:

> Different projects use different systems for versioning, but common practices have emerged. For instance, point-separated numbers (e.g., 3.1.4) are all but given. Another common versioning pattern incorporates a time-based element, usually part of the release date.
>
> This date-based approach has come to be called Calendar Versioning, or CalVer for short.

## Models

In the absence of an existing versioning scheme [calendar versioning](https://calver.org/) is the preferred versioning scheme. Models do not usually have a clear API, which is a specific requirement of semantic versioning. Calendar versioning has the benefit of being able to infer the time when the code was released, which is useful by itself, but also has utility for comparing with known efforts within the community, e.g. important studies, CMIP and IPCC releases etc.

The recommended version is `YYYY.0M.MINOR` where `MINOR` is a zero-padded 3 digit number incremented for subsequent versions in the same year+month. It is 3 digits rather than 2 to remove ambiguity that it might represent zero-padded day (see [related discussion](https://github.com/ACCESS-NRI/ACCESS-OM/issues/6#issuecomment-1478909140)). There can be a Spack release tag. e.g. `YYYY.0M.MINOR-RELEASE`.

## Software

Software should us semantic versioning where possible.