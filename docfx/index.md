# Overview

AssemblyRefScanner scans a directory tree for managed assemblies that reference a given assembly, type, or member.

Install the global tool from NuGet:

[![NuGet package](https://img.shields.io/nuget/v/AssemblyRefScanner.svg)](https://www.nuget.org/packages/AssemblyRefScanner)

```console
dotnet tool update -g AssemblyRefScanner
```

## Highlights

- Search for references to an assembly by simple name
- Find assemblies that reference multiple versions of the same dependency
- Search for references to a type or member
- Group assemblies by target framework

See [Features](docs/features.md) for the full list.

## Getting started

[Get started](docs/getting-started.md) with installation and a first example.
