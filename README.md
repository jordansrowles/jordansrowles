# Jordan Rowles

.NET developer in the UK, mostly working on search, storage and native interop.

## LeanCorpus

[LeanCorpus](https://github.com/jordansrowles/LeanCorpus) is my main project: an
embeddable full-text and vector search engine for .NET, with no external runtime
dependencies and Native AOT support. The monorepo contains:

| Part | What it does |
|---|---|
| **[LeanCorpus](https://www.nuget.org/packages/LeanCorpus/)** | The engine: segment-based indexing, memory-mapped reads and atomic commits |
| **[Rowles.Text](https://www.nuget.org/packages/Rowles.Text/)** | Standalone text analysis: tokenisers, filters and stemmers |
| **[Source generator](https://www.nuget.org/packages/LeanCorpus.SourceGen/)** | Turns annotated C# models into document mappers and schemas |
| **Language packs** | Dictionaries for Chinese, Japanese, Korean, Thai, Lao, Burmese and Khmer |
| **Compression** | Optional LZ4, Snappy and Zstandard codecs for stored fields |
| **Hosting** *(preview)* | Dependency injection and configuration binding |
| **[Orchard Core](https://www.nuget.org/packages/LeanCorpus.OrchardCore.Search/)** *(preview)* | Search provider for the Orchard Core CMS |
| **Community Server** *(planned for 5.0)* | HTTP and gRPC server with a Blazor admin UI |

[Documentation](https://leancorpus.com) · [NuGet](https://www.nuget.org/packages/LeanCorpus/)

## Other projects

- **[Rowles.NativeABI](https://github.com/jordansrowles/Rowles.NativeABI)**: call .NET
  code from C or C++ without a wrapper for every method. Grew out of LeanCorpus.
- **[Morphogenesis](https://github.com/jordansrowles/Morphogenesis)**: reproducible 2D
  Cellular Potts Model simulations in .NET.
- **[CarbonIntensityUK](https://github.com/jordansrowles/CarbonIntensityUK)**: .NET
  client for the UK Carbon Intensity API.

[jordansrowles.com](https://jordansrowles.com)
