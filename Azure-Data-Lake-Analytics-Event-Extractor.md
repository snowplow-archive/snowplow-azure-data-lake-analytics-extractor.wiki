## Overview
[Azure Data Lake][azure-data-lake] is a secure and scalable data storage and analytics service. Azure Data Lake provides [Azure Data Lake Analytics (ADLA)][azure-data-lake-analytics] service to simplify big data analytics and [Azure Data Lake Store (ADLS)][azure-data-lake-store] to store data.

## Azure Data Lake Analytics Extractor
[Snowplow Azure Data Lake Analytics Extractor][repo] is an ADLA custom extractor that allows you to parse [Snowplow enriched events][enriched-events]. Snowplow’s enrichment process outputs enriched events in a TSV format consisting of 131 fields. Snowplow ADLA Extractor takes an input stream of Snowplow enriched events. It internally uses the [Snowplow .NET Analytics SDK][snowplow-dotnet-sdk] to transform the input stream of TSV.

This extractor has been developed as a second step towards our [RFC, Porting Snowplow to Microsoft Azure][azure-rfc].

EventExtractor implements [IExtractor][usql-extractor] interface:
```csharp
[SqlUserDefinedExtractor]
public class EventExtractor : IExtractor
{
  public override IEnumerable<IRow> Extract(IUnstructuredReader input, IUpdatableRow output)
  {
      //checks for schema types
      //Transform the data using JSONEventTransformer
      //Map JSON to U-SQL types
  }
}
```

<a name="mapping-table" />

## Mapping from JToken to U-SQL types

| JToken Type                    | U-SQL type                        |                     
|--------------------------------|-----------------------------------|
| JSON Object                    | SqlMap<string, string>            |
| JSON Array                     | SqlArray<string>                  |
| String                         | string                            |
| Integer                        | int? or long?                     |
| Date                           | DateTime?                         |
| Float                          | double?                           |
| Other types                    | string                            |
| Boolean                        | bool?                             |

**Note:** int?, long?, DateTime?, double? and bool? indicate they can be null values.

## Usage

To use Snowplow Event Extractor in U-SQL:
```sql
DROP ASSEMBLY IF EXISTS [Newtonsoft.Json];
CREATE ASSEMBLY [Newtonsoft.Json] FROM #ASSEMBLY_SOURCE;

DROP ASSEMBLY IF EXISTS [Snowplow.Analytics];
CREATE ASSEMBLY [Snowplow.Analytics] FROM #ASSEMBLY_SOURCE;

DROP ASSEMBLY IF EXISTS [Snowplow.Analytics.Extractor];
CREATE ASSEMBLY [Snowplow.Analytics.Extractor] FROM #ASSEMBLY_SOURCE;

REFERENCE ASSEMBLY [Newtonsoft.Json];
REFERENCE ASSEMBLY [Snowplow.Analytics];
REFERENCE ASSEMBLY [Snowplow.Analytics.Extractor];
```
We need to register our assemblies using [CREATE ASSEMBLY][create-assembly-doc]. The ASSEMBLY_SOURCE in the above script refers to the .NET assembly DLL. We can upload the DLL's to our existing Azure Data Lake Store. We prefer uploading it to a separate Azure Blob Storage that acts as a centralised repository for all our DLL's.

Consider the sample tsv:
```tsv
angry-birds	web	2017-01-26 00:01:25.292	2013-11-26 00:02:05	2013-11-26 00:03:57.885	page_view	c6ef3124-b53a-4b13-a233-0088f79dcbcb	41828	cloudfront-1	js-2.1.0	clj-tomcat-0.1.0	serde-0.5.2	jon.doe@email.com	92.231.54.234	2161814971	bc2e92ec6c204a14	3	ecdff4d0-9175-40ac-a8bb-325c49733607	US	TX	New York	94109	37.443604	-122.4124	Florida	FDN Communications	Bouygues Telecom	nuvox.net	Cable/DSL	http://www.snowplowanalytics.com	On Analytics		http	www.snowplowanalytics.com	80	/product/index.html	id=GTM-DLRG	4-conclusion															{    "schema": "iglu:com.snowplowanalytics.snowplow/contexts/jsonschema/1-0-0",    "data": [      {        "schema": "iglu:org.schema/WebPage/jsonschema/1-0-0",        "data": {          "genre": "blog",          "inLanguage": "en-US",          "datePublished": "2014-11-06T00:00:00Z",          "author": "Devesh Shetty",          "breadcrumb": [            "blog",            "releases"          ],          "keywords": [            "snowplow",            "javascript",            "tracker",            "event"          ]        }      },      {        "schema": "iglu:org.w3/PerformanceTiming/jsonschema/1-0-0",        "data": {          "navigationStart": 1415358089861,          "unloadEventStart": 1415358090270,          "unloadEventEnd": 1415358090287,          "redirectStart": 0,          "redirectEnd": 0,          "fetchStart": 1415358089870,          "domainLookupStart": 1415358090102,          "domainLookupEnd": 1415358090102,          "connectStart": 1415358090103,          "connectEnd": 1415358090183,          "requestStart": 1415358090183,          "responseStart": 1415358090265,          "responseEnd": 1415358090265,          "domLoading": 1415358090270,          "domInteractive": 1415358090886,          "domContentLoadedEventStart": 1415358090968,          "domContentLoadedEventEnd": 1415358091309,          "domComplete": 0,          "loadEventStart": 0,          "loadEventEnd": 0        }      }    ]  }						{    "schema": "iglu:com.snowplowanalytics.snowplow/contexts/jsonschema/1-0-0",    "data": {      "schema": "iglu:com.snowplowanalytics.snowplow/link_click/jsonschema/1-0-1",      "data": {        "targetUrl": "http://www.example.com",        "elementClasses": ["foreground"],        "elementId": "exampleLink"      }    }  }																										1	0																																					{    "schema": "iglu:com.snowplowanalytics.snowplow\/contexts\/jsonschema\/1-0-1",    "data": [      {        "schema": "iglu:com.snowplowanalytics.snowplow\/ua_parser_context\/jsonschema\/1-0-0",        "data": {          "useragentFamily": "IE",          "useragentMajor": "7",          "useragentMinor": "0",          "useragentPatch": null,          "useragentVersion": "IE 7.0",          "osFamily": "Windows XP",          "osMajor": null,          "osMinor": null,          "osPatch": null,          "osPatchMinor": null,          "osVersion": "Windows XP",          "deviceFamily": "Other"        }      }    ]  }	2b15e5c8-d3b1-11e4-b9d6-1681e6b88ec1	2013-11-26 00:03:57.886	com.snowplowanalytics.snowplow	link_click	jsonschema	1-0-0	e3dbfa9cca0412c3d4052863cefb547f	2013-11-26 00:03:57.886
```

- Following is a base U-SQL script that uses a Event Extractor:
```sql
REFERENCE ASSEMBLY [Newtonsoft.Json];
REFERENCE ASSEMBLY [Snowplow.Analytics];
REFERENCE ASSEMBLY [Snowplow.Analytics.Extractor];

DECLARE @input_file string = @"\enriched-event.tsv";

@rs0 =
    EXTRACT
        [event] string,
        app_id string,
        platform string,
        etl_tstamp DateTime?,
        collector_tstamp DateTime?,
        dvce_created_tstamp DateTime?,
        event_id string,
        txn_id int?,
        name_tracker string,
        v_tracker string,
        v_collector string,
        v_etl string,
        user_id string,
        user_ipaddress string,
        user_fingerprint string,
        domain_userid string,
        domain_sessionidx int?,
        network_userid string,
        geo_country string,
        geo_region string,
        geo_city string,
        geo_zipcode string,
        geo_location string,
        geo_latitude double?,
        geo_longitude double?,
        geo_region_name string,
        ip_isp string,
        ip_organization string,
        ip_domain string,
        ip_netspeed string,
        page_url string,
        page_title string,
        page_referrer string,
        page_urlscheme string,
        page_urlhost string,
        page_urlport int?,
        page_urlpath string,
        page_urlquery string,
        page_urlfragment string,
        refr_urlscheme string,
        refr_urlhost string,
        refr_urlport int?,
        refr_urlpath string,
        refr_urlquery string,
        refr_urlfragment string,
        refr_medium string,
        refr_source string,
        refr_term string,
        mkt_medium string,
        mkt_source string,
        mkt_term string,
        mkt_content string,
        mkt_campaign string,
        se_category string,
        se_action string,
        se_label string,
        se_property string,
        se_value string,
        tr_orderid string,
        tr_affiliation string,
        tr_total double?,
        tr_tax double?,
        tr_shipping double?,
        tr_city string,
        tr_state string,
        tr_country string,
        ti_orderid string,
        ti_sku string,
        ti_name string,
        ti_category string,
        ti_price double?,
        ti_quantity int?,
        pp_xoffset_min int?,
        pp_xoffset_max int?,
        pp_yoffset_min int?,
        pp_yoffset_max int?,
        useragent string,
        br_name string,
        br_family string,
        br_version string,
        br_type string,
        br_renderengine string,
        br_lang string,
        br_features_pdf bool?,
        br_features_flash bool?,
        br_features_java bool?,
        br_features_director bool?,
        br_features_quicktime bool?,
        br_features_realplayer bool?,
        br_features_windowsmedia bool?,
        br_features_gears bool?,
        br_features_silverlight bool?,
        br_cookies bool?,
        br_colordepth string,
        br_viewwidth int?,
        br_viewheight int?,
        os_name string,
        os_family string,
        os_manufacturer string,
        os_timezone string,
        dvce_type string,
        dvce_ismobile bool?,
        dvce_screenwidth int?,
        dvce_screenheight int?,
        doc_charset string,
        doc_width int?,
        doc_height int?,
        tr_currency string,
        tr_total_base double?,
        tr_tax_base double?,
        tr_shipping_base double?,
        ti_currency string,
        ti_price_base double?,
        base_currency string,
        geo_timezone string,
        mkt_clickid string,
        mkt_network string,
        etl_tags string,
        dvce_sent_tstamp DateTime?,
        refr_domain_userid string,
        refr_device_tstamp DateTime?,
        domain_sessionid string,
        derived_tstamp DateTime?,
        event_vendor string,
        event_name string,
        event_format string,
        event_version string,
        event_fingerprint string,
        true_tstamp DateTime?,
        contexts_org_schema_web_page_1 string,
        contexts_org_w3_performance_timing_1  string,
        unstruct_event_com_snowplowanalytics_snowplow_link_click_1  string
    FROM @input_file
    USING new Snowplow.Analytics.Extractor.Event.EventExtractor();
```
If there are any problems in the input TSV (such as unparseable fields or numeric fields) or in the schema (such as invalid columnTypes), the **Extract** method will throw a **SnowplowEventExtractionException**. This exception contains a list of error messages - one for every problematic field in the input or invalid columnType in the schema.

Even though we only wish to fetch event, app_id, platform, etl_tstamp, txn_id, geo_city, br_features_pdf from the enriched event, we must specify **all the fields** in the  [EXTRACT][extract-docs] statement. We can now select the required fields. 

```sql
@final_rs = 
        SELECT
            [event], 
            app_id, 
            platform, 
            etl_tstamp, 
            txn_id, 
            geo_city, 
            br_features_pdf
        FROM @rs0;
```
Now that we have obtained our result which is referenced by the rowset variable **final_rs**, we can then output it to an another file **res.tsv**.

```sql
OUTPUT @final_rs 
TO "/output/rs.tsv"
USING Outputters.Tsv();
```

## Handling self-describing JSONs

The most complex piece of processing is the handling of the self-describing JSONs found in the enriched event's unstruct_event, contexts and derived_contexts fields.

**Snowplow.Analytics.Extractor.Function.EventFunctions** is a U-SQL Function developed to aid in parsing such complex fields.

```sql
REFERENCE ASSEMBLY [Newtonsoft.Json];
REFERENCE ASSEMBLY [Snowplow.Analytics];
REFERENCE ASSEMBLY [Snowplow.Analytics.Extractor];

USING EventFunctions = Snowplow.Analytics.Extractor.Function.EventFunctions;
```
In the above script we are assigning Snowplow.Analytics.Extractor.Function.EventFunctions to EventFunctions.

### Fetching contexts

Consider contexts found in the tsv:
```json
{
	"schema": "iglu:com.snowplowanalytics.snowplow/contexts/jsonschema/1-0-0",
	"data": [{
		"schema": "iglu:org.schema/WebPage/jsonschema/1-0-0",
		"data": {
			"genre": "blog",
			"inLanguage": "en-US",
			"datePublished": "2014-11-06T00:00:00Z",
			"author": "Devesh Shetty",
			"breadcrumb": ["blog", "releases"]
		}
	}, {
		"schema": "iglu:org.w3/PerformanceTiming/jsonschema/1-0-0",
		"data": {
			"navigationStart": 1415358089861,
			"unloadEventStart": 1415358090270,
			"unloadEventEnd": 1415358090287,
			"redirectStart": 0,
			"redirectEnd": 0
		}
	}]
}
```

Following is a U-SQL script that fetches context after extracting contexts with the help of **EventExtractor**:

```sql
@rs_context =
    SELECT
        EventFunctions.GetContext(contexts_org_schema_web_page_1) AS context_web
    FROM @rs0;

@rs_data = 
    SELECT
      context_web[0]["genre"] AS genre,
      context_web[0]["inLanguage"] AS language,
      context_web[0]["datePublished"] AS date_published,
      context_web[0]["author"] AS author,
      EventFunctions.GetArray(context_web[0]["breadcrumb"]) AS breadcrumb
    FROM @rs_context;

@final_rs =
    SELECT
        genre,
        language,
        date_published,
        author,
        breadcrumb[0] AS crumb1,
        breadcrumb[1] AS crumb2
    FROM @rs_data;

```

Snowplow.Analytics.Extractor.Function.EventFunctions has helper functions like GetContext and GetArray to fetch context and array respectively.

```chsarp
public static SqlArray<SqlMap<string, string>> GetContext(string json)
{
  //return array of map
}

public static SqlArray<string> GetArray(string json)
{
 //return array of string
}
```
U-SQL supports two [complex types][u-sql-complex-types] namely: SqlArray and SqlMap. SqlArray or SQL.ARRAY is a collection of similar objects and SqlMap or SQL.MAP stores items as a key-value pair.

### Fetching unstructured event
Consider unstructured event found in the tsv:

```json
{
    "schema": "iglu:com.snowplowanalytics.snowplow/contexts/jsonschema/1-0-0",
    "data": {
      "schema": "iglu:com.snowplowanalytics.snowplow/link_click/jsonschema/1-0-1",
      "data": {
        "targetUrl": "http://www.example.com",
        "elementClasses": ["foreground"],
        "elementId": "exampleLink"
      }
    }
}
```

Following is U-SQL script to fetch unstructured events:

```sql
@rs_unstruct =
    SELECT
        EventFunctions.GetUnstructuredEvent(unstruct_event_com_snowplowanalytics_snowplow_link_click_1) AS unstruct_event
    FROM @rs0;

@final_rs = 
    SELECT
        unstruct_event["targetUrl"] AS target_url,
        unstruct_event["elementClasses"] AS element_class,
        unstruct_event["elementId"] AS element_id
    FROM @rs_unstruct;
```
Snowplow.Analytics.Extractor.Function.EventFunctions also has helper functions like GetUnstructuredEvent and GetObject to fetch unstructured event and object respectively.

```chsarp
public static SqlMap<string, string> GetUnstructuredEvent(string json, params string[] paths)
{
  //fetch map of key-value pair
}

public static SqlMap<string, string> GetObject(string json, params string[] paths)
{
  //fetch map of key-value pair
}
```
GetUnstructuredEvent() and GetObject() take an optional path parameter. They can be field names, path expressions, recursive children and even nested fields.

```sql
@rs_unstruct =
    SELECT
      EventFunctions.GetUnstructuredEvent(unstruct_event_com_snowplowanalytics_snowplow_link_click_1, "targetUrl", "elementClasses") AS unstruct_event
    FROM @rs0;
```
[azure-data-lake]: https://azure.microsoft.com/en-in/solutions/data-lake/
[azure-data-lake-analytics]: https://azure.microsoft.com/en-in/services/data-lake-analytics/
[azure-data-lake-store]: https://azure.microsoft.com/en-in/services/data-lake-store/
[u-sql]: https://blogs.msdn.microsoft.com/visualstudio/2015/09/28/introducing-u-sql-a-language-that-makes-big-data-processing-easy/
[usql-extractor]: https://msdn.microsoft.com/en-us/library/azure/mt621320.aspx

[enriched-events]: https://github.com/snowplow/snowplow/wiki/canonical-event-model
[snowplow-dotnet-sdk]: https://github.com/snowplow/snowplow-dotnet-analytics-sdk
[repo]: https://github.com/snowplow/snowplow-azure-data-lake-analytics-extractor

[azure-rfc]: http://discourse.snowplowanalytics.com/t/porting-snowplow-to-microsoft-azure/1178

[u-sql-guide]: https://docs.microsoft.com/en-us/azure/data-lake-analytics/data-lake-analytics-u-sql-programmability-guide
[create-assembly-doc]: https://msdn.microsoft.com/en-us/library/azure/mt763293.aspx
[declare-docs]: https://msdn.microsoft.com/en-us/library/azure/mt809285.aspx
[extract-docs]: https://msdn.microsoft.com/en-us/library/azure/mt621320.aspx
[output-docs]: https://msdn.microsoft.com/en-us/library/azure/mt621334.aspx
[outputters-tsv-docs]: https://msdn.microsoft.com/en-us/library/azure/mt764101.aspx
[u-sql-complex-types]: https://msdn.microsoft.com/en-us/library/azure/mt764126.aspx
