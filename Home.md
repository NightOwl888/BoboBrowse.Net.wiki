BoboBrowse.Net is a faceted browse engine implemented on a top of Lucene.Net. Originally ported from wonderful Java library developed by John Wang (http://javasoze.github.com/bobo/ ). While Lucene.Net is good with unstructured data, BoboBrowse.Net fills in the missing piece to handle semi-structured and structured data.

Since this is for the most part a line-by-line port of the Java version of Bobo-Browse, this guide isn't intended to be a complete replacement for the original documentation, but is to supplement the Java documentation that is currently available in order to get .NET developers up to speed on the differences.

### Differences Between the Java Version and This One ###

For the most part, we remained true to the original API, but some refactoring was done in order to account for differences between Java and .NET conventions, generics, and scoping. Here are some general rules to follow when following the documentation samples that are based on the Java version.

1. All types from the com.browseengine.bobo.api Java package are in the root namespace BoboBrowse.Net, other packages follow the same conventions as they do in Java.
2. Casing of all methods and properties were changed to be [Pascal case](http://c2.com/cgi/wiki?PascalCase).
3. Many set[Method] and get[Method] methods were changed to be properties. So, if you don't see a corresponding method, you should look for a property with the same name (minus the set or get prefix). For example, the BrowseRequest.setCount() method was changed to be a property named BrowseRequest.Count.
4. All interface names were changed to follow the .NET convention of starting with an "I" prefix. For example, the FacetCountCollector interface is now named IFacetCountCollector.
5. Since the generic type `FacetHandler<D>` is referenced in Java as a raw `FacetHandler` type or with a wildcard generic `FacetHandler<?>`, which isn't allowed in .NET, an `IFacetHandler` interface was created in order to pass the type from one place to another without the need to also refer to the generic type `D`. So, wherever you see `FacetHandler` or `FacetHandler<?>` as a variable type in the Java documentation, you would need to use `IFacetHandler` and wherever you see `FacetHandler<D>` in the Java documentation, you would use `FacetHandler<D>` in .NET.
6. The Close() method was renamed to Dispose() in addition to implementing IDisposable to follow the .NET conventions for garbage collection. So instead of calling Close() explicitly in a try-catch block, you should use a **using** statement in .NET.

It is helpful to have a working understanding of Lucene.Net, since Bobo-Browse uses Lucene.Net IndexReader in order to obtain index data. You would use Lucene.Net to build an index first as shown in [Create a Browse Index](https://linkedin.jira.com/wiki/display/BOBO/Create+a+Browse+Index), then use Bobo-Browse to create a browse request.

### Concepts ###

Here are some of the basic concepts or objects to understand:
- **BrowseSelection:** A selection or filter to be applied, e.g. Color=Red
- **FacetSpec:** Specifies how facets are to be returned on the result object, e.g. Top 10 facets of car types ordered by count with a min count of 5
- **BrowseRequest:** A set of BrowseSelections, a keyword text query, and a set of FacetSpecs.
- **BrowseFacet:** a facet, (a string value with a hit count)
- **BrowseResult:** Result of a browse operation.
- **FacetHandler:** A plugin into the browse engine that knows how to manipulate facet data.
- **BoboIndexReader:** A Lucene.Net IndexReader containing a List of FacetHandlers.

###Example###

```cs
// define facet handlers

// color facet handler
SimpleFacetHandler colorHandler = new SimpleFacetHandler("color");

// category facet handler
SimpleFacetHandler categoryHandler = new SimpleFacetHandler("category");


// opening a lucene index
Directory idx = FSDirectory.Open(new System.IO.DirectoryInfo("myidx"));

using (IndexReader reader = IndexReader.Open(idx, true))
{

	// decorate it with a bobo index reader
	using (BoboIndexReader boboReader = BoboIndexReader.GetInstance(
		reader, new IFacetHandler[] { colorHandler, categoryHandler }))
	{
		// creating a browse request
		BrowseRequest br = new BrowseRequest();
		br.Count = 10;
		br.Offset = 0;

		// add a selection
		BrowseSelection sel = new BrowseSelection("color");
		sel.AddValue("red");
		br.AddSelection(sel);

		// parse a query
		QueryParser parser = new QueryParser(Lucene.Net.Util.Version.LUCENE_30, 
			"contents", new StandardAnalyzer(Lucene.Net.Util.Version.LUCENE_30));
		Query q = parser.Parse("cool car");
		br.Query = q;

		// add the facet output specs
		FacetSpec colorSpec = new FacetSpec();
		colorSpec.OrderBy = FacetSpec.FacetSortSpec.OrderHitsDesc;

		FacetSpec categorySpec = new FacetSpec();
		categorySpec.MinHitCount = 2;
		categorySpec.OrderBy = FacetSpec.FacetSortSpec.OrderHitsDesc;

		br.SetFacetSpec("color", colorSpec);
		br.SetFacetSpec("category", categorySpec);

		// sort by color in descending order
		SortField colorSort = new SortField("color", SortField.STRING, true);    

		br.Sort = new SortField[] { colorSort };

		// perform browse
		IBrowsable browser = new BoboBrowser(boboReader);

		using (BrowseResult result = browser.Browse(br))
		{
			// search query result
			int totalHits = result.NumHits;
			BrowseHit[] hits = result.Hits;

			IDictionary<string, IFacetAccessible> facetMap = result.FacetMap;
			// obtain facet result
			IFacetAccessible colorFacets = facetMap["color"];
			IEnumerable<BrowseFacet> facetVals = colorFacets.GetFacets();
			foreach (BrowseFacet bf in facetVals)
			{
				Console.WriteLine(bf.Value + " " + bf.FacetValueHitCount);
			}
			// cleaning up
		}
	}
}
```

### Prebuilt Facet Handler Types ###

The following is a list of pre-defined facet handlers. Note that the API is extensible - you need only inherit FacetHandler&lt;FacetDataCache&gt; or FacetHander&lt;FacetDataNone&gt; to build your own facet handlers if none of the built-in types suits your needs.

<table cellpadding="0" cellspacing="0" border="0">
<tbody>
<tr>
<th>FacetHandler Type</th><th>Description</th>
</tr>
<tr>
<td>SimpleFacetHandler</td>
<td>Used when there is a discrete set of facet values, for example: color, with values: red,green,blue,white,black.
Each document can have only 1 value in this field. When being indexed, this field should not be tokenized.</td>
</tr>
<tr>
<td>MultiValueFacetHandler</td>
<td>Similar to SimpleFacetHandler, MultiValueFacetHandler allows a document to have multiple values. When being indexed, this field can be tokenized. Or alternatively, one can index multiple values in multiple document fields under the same field name.</td>
</tr>
<tr>
<td>CompactMultiValueFacetHandler</td>
<td>Same as MultiValueFacetHandler, multiple values are allowed, the total possible values are limited to 32. However, this is more efficient than MultiValueFacetHandler and has a smaller memory footprint.</td>
</tr>
<tr>
<td>PathFacetHandler</td>
<td>Used to denote facet values with hierarchical structure, for example: "A/B/C/D"
Multiple values in this field are allowed if c-tor parameter multiValue set to true. When being indexed, this field should not be tokenized.</td>
</tr>
<tr>
<td>RangeFacetHandler</td>
<td>Used to denote a range of facet, e.g. dates, prices etc.
Each document can have only 1 value in this field. When being indexed, this field should not be tokenized. Furthermore, the values need to be formatted to ensure sorting by lexical order is the same as the value order. <b>IMPORTANT:</b> Lucene.Net's NumericField type is not supported.</td>
</tr>
<tr>
<td>ComboFacetHandler</td>
<td>Combines the values of 2 or more dependent facet handlers into a single facet.</td>
</tr>
<tr>
<td>GeoFacetHandler</td>
<td>A facet handler that has 2 dependent facet handlers - one for longitude and one for latitude values. BrowseSelection values are specified as formatted strings in the format "30,75:100", where 30 is the latitude, 75 is the longitude, and 100 are the number of miles or kilometers (depending on the miles flag set in the constructor). Results are those facets that have latitude and longitude values that fall within the radius of the selection.</td>
</tr>
<tr>
<td>BucketFacetHandler</td>
<td>Can be used to cherry pick specific values that are used to define a "bucket". For example, your documents contain individual values 1 through 5. You wan to put the odd numbers in one bucket and the even numbers in another bucket. You can specify the first bucket as an array `new string[] { "1", "3", "5" }` and the second bucket as 'new string[] { "2", "4" }`.</td>
</tr>
<tr>
<td>FilteredRangeFacetHandler</td>
<td>To Be Documented</td>
</tr>
<tr>
<td>AttributesFacetHandler</td>
<td>To Be Documented</td>
</tr>
<tr>
<td>SimpleGroupbyFacetHandler</td>
<td>To Be Documented</td>
</tr>
<tr>
<td>VirtualSimpleFacetHandler</td>
<td>To Be Documented</td>
</tr>
<tr>
<td>MultiValueWithWeightFacetHandler</td>
<td>To Be Documented</td>
</tr>
</tbody>
</table>

### Prebuilt Runtime Facet Handlers ###

In addition to static facet handlers, which must be defined with pre-determined values, there are also runtime facet handlers. Runtime facet handlers can be injected using a custom RuntimeFacetHandlerFactory or by calling BoboBrowser.SetFacetHandler() and can contain calculated or changing values such as the current time.

They can also be used as a standard facet handlers (if setting the values statically is sensible) because they  support the IFacetHandler interface.

<table cellpadding="0" cellspacing="0" border="0">
<tbody>
<tr>
<th>FacetHandler Type</th><th>Description</th>
</tr>
<tr>
<td>DynamicTimeRangeFacetHandler</td>
<td>A specialized range facet handler that uses blocks of time measured from the current time. The blocks are specified as a single value in the format dddhhmmss. (ddd: days (000-999), hh : hours (00-23), mm: minutes (00-59), ss: seconds (00-59)). The time ranges must be specified in ascending order and each block assumes the time range from the previous block + 1 second to the current block is the range. The current time is specified as the number of milliseconds since January 1, 1970 in universal coordinated time (UTC). For convenience, there is a GetTime() extension method in the BoboBrowse.Net.Support namespace that can be used to convert any DateTime to this format. For example, you can use DateTime.Now.GetTime() for the current time.</td>
</tr>
<tr>
<td>HistogramFacetHandler<T></td>
<td>HistogramFacetHandler<T> is a runtime facet handler that works on top of a number based facet handler, called the data facet handler. T must be a numeric data type. T and the type of the term list of the data facet handler must match. If the the data facet handler is an instance of RangeFacetHandler, it should not have the predefined ranges, otherwise loading of HistogramFacetHandler will fail.<br/><br/>
You must specify the name of the data facet handler, the range (start and end) of values you want to collect a histogram and the unit (the width of a "bin") when you construct the HistogramFacetHandler object.<br/><br/>

public HistogramFacetHandler(String name, String dataHandlerName, T start, T end, T unit)<br/><br/>

HistogramFacetHandler supports BrowseSelection. It simply passes the selection to the data facet handler to build a filter. ExpandSelection of FacetSpec must be set to true to collect counts of hits that don't match the selection.<br/><br/>
The facet values returned by the count collector of HistogramFacetHandler are the bin numbers starting from 0. They are not the values from the data facet handlers. It is applications responsibility to map the bin numbers to intervals of the actual values.</td>
</tr>
<tr>
<td>GeoSimpleFacetHandler</td>
<td>To Be Documented</td>
</tr>
</tbody>
</table>



## Resources ##

### Bobo-Browse Resources ###

- [Bobo-Browse Wiki Home](https://linkedin.jira.com/wiki/display/BOBO/Home)
- [Getting Started](https://linkedin.jira.com/wiki/display/BOBO/Getting+Started)
- [Create a Browse Index](https://linkedin.jira.com/wiki/display/BOBO/Create+a+Browse+Index)
- [Facet Query](https://linkedin.jira.com/wiki/display/BOBO/Facet+Query)
- [Facet Sorting](https://linkedin.jira.com/wiki/display/BOBO/Facet+Sorting)
- [Composite Facet Handlers](https://linkedin.jira.com/wiki/display/BOBO/Composite+FacetHandlers)
- [Facet-based Boosting of Score](https://linkedin.jira.com/wiki/display/BOBO/Facet+based+Boosting+of+Score)
- [Histogram Facet Handler](https://linkedin.jira.com/wiki/display/BOBO/HistogramFacetHandler)
- [Score Adjustment Using Facets](https://linkedin.jira.com/wiki/display/BOBO/Score+adjustment+using+Facets)
- [Search the Bobo-Browse Code Repository](https://linkedin.jira.com/wiki/display/BOBO/Search+the+Bobo-Browse+code+repository)
- [Bobo Test Data](https://linkedin.jira.com/wiki/display/BOBO/Bobo+Test+Data)
- [Bobo-Browse (Java) Source Code Repository (r2.5.0 - current)](https://github.com/senseidb/bobo)
- [Bobo-Browse (Java) Source Code Repository (r2.0.2 - r2.5.0-rc1)](https://code.google.com/p/bobo-browse/)
- [Bobo-Browse (Java) Source Code Repository (r1.2.2 - r1.3.9)](http://sourceforge.net/projects/bobo-browse/)
- [Bobo-Browse Discussion Forum (2.x version)](https://bobo.codeplex.com/discussions)
- [Bobo-Browse Issues (2.x version)](https://bobo.codeplex.com/workitem/list/basic)
- [Bobo-Browse Issues (2.x version based on Lucene.Net 3.0.3)](https://github.com/zhengchun/Bobo-Browse.Net/issues)

### Lucene Resources ###

- [Lucene.Net Home Page](http://lucenenet.apache.org/index.html)
- [Links to different Lucene.Net resources](http://lucenenet.apache.org/links.html)
- [Using Lucene.NET search engine library in .NET applications](http://dotnet.dzone.com/news/using-lucenenet-search-engine)
- [Search Lucene Index in .Net C# with sorting options](http://www.logiclabz.com/c/search-lucene-index-in-net-c-with-sorting-options.aspx)
- [Lucene query language](http://drupal.org/node/375446)
- [Lucene in Action, second edition (highly recommended)](http://www.manning.com/hatcher3/)