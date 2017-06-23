## Contents

- 1 [Overview](#overview)  
- 2 [Compatibility](#compatibility)  
- 3 [Setup](#setup)  

<a name="overview" />

### 1. Overview

[Snowplow Azure Data Lake Analytics Extractor][repo] is an ADLA custom extractor that allows you to parse [Snowplow enriched events][enriched-events]. Snowplow’s enrichment process outputs enriched events in a TSV format consisting of 131 fields. Snowplow ADLA Extractor takes an input stream of Snowplow enriched events and empty row as inputs and it then fills the row with transformed event stream's data. It internally uses the [Snowplow .NET Analytics SDK][snowplow-dotnet-sdk] to transform the input stream of TSV.

<a name="compatibility" />

### 2. Compatibility

Snowplow Azure Data Lake Analytics Extractor targets [Microsoft .NET Framework 4.5][dotnet-framework-45].

<a name="setup" />

### 3. Setup

To add the Snowplow Azure Data Lake Analytics Extractor as a dependency to your [U-SQL][u-sql] script, add references to dll files (Assembly Source can be a URI or file path to a DLL file in either an accessible Azure Data Lake Storage or Windows Azure Blob Storage):

```sql
REFERENCE ASSEMBLY [Newtonsoft.Json];
REFERENCE ASSEMBLY [Snowplow.Analytics];
REFERENCE ASSEMBLY [Snowplow.Analytics.Extractor];
```

Done? Now read the [Azure Data Lake Analytics Extractor API](Azure-Data-Lake-Analytics-Event-Extractor) to start extracting events data.

[u-sql]: https://blogs.msdn.microsoft.com/visualstudio/2015/09/28/introducing-u-sql-a-language-that-makes-big-data-processing-easy/

[enriched-events]: https://github.com/snowplow/snowplow/wiki/canonical-event-model
[snowplow-dotnet-sdk]: https://github.com/snowplow/snowplow-dotnet-analytics-sdk
[repo]: https://github.com/snowplow/snowplow-azure-data-lake-analytics-extractor

[dotnet-framework-45]: https://www.microsoft.com/en-in/download/details.aspx?id=30653
