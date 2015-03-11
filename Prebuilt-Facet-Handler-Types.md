The following is a list of pre-defined facet handlers. Note that the API is extensible - you need only inherit FacetHandler&lt;FacetDataCache&gt; or FacetHander&lt;FacetDataNone&gt; to build your own facet handlers if none of the built-in types suits your needs.

> **TIP:** A lot can be learned about how the facet handlers function by analyzing the unit tests in the [BoboTestCase.cs file](https://github.com/NightOwl888/BoboBrowse.Net/blob/master/src/BoboBrowse.Net/BoboBrowse.Tests/BoboTestCase.cs). There are one or more tests for each facet handler that demonstrate the correct input, configuration, and expected output.

---
> **IMPORTANT:** When using numeric data types, they need to be indexed as formatted strings (typically with padded leading zeros). You can specify the type and output formatting by passing a PredefinedTermListFactory&lt;T&gt; to the constructor of the facet handler. Lucene.Net's NumericField type is not supported in this scenario; use Field instead.

### SimpleFacetHandler
Used when there is a discrete set of facet values, for example: color, with values: red,green,blue,white,black.
Each document can have only 1 value in this field. When being indexed, this field should not be tokenized.

### MultiValueFacetHandler
Similar to SimpleFacetHandler, MultiValueFacetHandler allows a document to have multiple values. When being indexed, this field can be tokenized. Or alternatively, one can index multiple values in multiple document fields under the same field name.

### CompactMultiValueFacetHandler
Same as MultiValueFacetHandler, multiple values are allowed, the total possible values are limited to 32. However, this is more efficient than MultiValueFacetHandler and has a smaller memory footprint.

### PathFacetHandler
Used to denote facet values with hierarchical structure, for example: "A/B/C/D"
Multiple values in this field are allowed if c-tor parameter multiValue set to true. When being indexed, this field should not be tokenized.

### RangeFacetHandler
Used to denote a range of facet, e.g. dates, prices etc.
Each document can have only 1 value in this field. When being indexed, this field should not be tokenized. Furthermore, the values need to be formatted to ensure sorting by lexical order is the same as the value order.

**IMPORTANT:** Lucene.Net's NumericField index field type is not supported, use Field instead.

#### Range Strings
Range strings are constructed using multiple parts, each with special meaning:

```
[lowerBound TO upperBound]
(lowerBound TO upperBound]
[* TO upperBound]
[lowerBound TO *]
[lowerBound TO upperBound)
```

1. **Opening bracket** - Can be either [ to indicate inclusive of the lower bound or ( to exclude the lower bound.
2. **A lower bound** - Can be any value, but it is most sensible to use numeric or date data. When using date data, you should specify each date part from most significant to least significant (starting with the year) for proper sorting of ranges. Use * to indicate that the lower bound is open-ended - that is, it will match every facet with a value less than the upper bound.
3. **" TO "** - The separator between the lower and upper bounds. Must be upper case, and must contain a space before or after the word TO.
4. **An upper bound** - Can be any value larger than the lower bound, but must match the type exactly. Use * to indicate an open-ended upper bound - that is, it will match any value greater than the lower bound.
5. **Closing bracket** - Can be either ] to indicate inclusive of the upper bound or ) to exclude the upper bound.

Each range string for a given RangeFacetHandler instance need to be the same type, and the value specified for the TermListFactory should match the type as well.

Here is a sample declaration using currency:
```cs
string[] currencyRanges = new string[] { "[* TO 10.00)",       // -∞ - 9.99
                                         "[10.00 TO 20.00)",   // 10.00 - 19.99
                                         "[20.00 TO 50.00)",   // 20.00 - 49.99
                                         "[50.00 TO *]" };     // 50.00 - ∞
IFacetHandler currencyHandler = new RangeFacetHandler(
    "cost", 
    new PredefinedTermListFactory<double>("c"), 
    currencyRanges);
```

Here is a sample declaration using dates:
```cs
string[] dateRanges = new string[] { "[* TO 2001/12/31]",
                                     "[2002/01/01 TO 2003/12/31]",
                                     "[2004/01/01 TO 2005/06/30]",
                                     "[2005/06/30 TO *]" };
IFacetHandler dateHandler = new RangeFacetHandler(
    "open_date", 
    new PredefinedTermListFactory<DateTime>("MM/dd/yyyy"), 
    dateRanges);
```

Range strings serve 3 different purposes:

1. To identify the lower and upper bound of the range.
2. To provide lexical sort order so the range facets can be sorted ascending or descending.
3. To act as key for user selections and for updating counts on the user interface.

For this reason, the range string cannot change from this rigid format when provided to BoboBrowse or when updating the user interface.

##### Custom Range String Formatting (For Display)

To create a custom format for display on the user interface, use the [RangeStringFormatter](https://github.com/NightOwl888/BoboBrowse.Net/blob/master/src/BoboBrowse.Net/BoboBrowse.Net/Support/RangeStringFormatter.cs) class in the `BoboBrowse.Net.Support namespace`. This class was added to the .NET port (it does not exist in the Java version) to provide better flexibility with regard to UI display of range strings.

After a browse operation, you can access the BrowseFacet instances by calling IFacetAccessible.GetFacets(). If they correspond to a facet that uses RangeFacetHandler, you can use a single RangeStringFormatter to format all of the ranges for that handler.

```cs
// Perform browse first (we are assuming the "date" field is configured with a 
// RangeFacetHandler, it is using PredefinedTermListFactory<DateTime>, and it
// is configured with the same dateRanges as the last section.).
IBrowsable browser = new BoboBrowser(boboReader);
BrowseResult result = browser.Browse(browseRequest);

// Get the facet
IFacetAccessible rangeFacet = result.FacetMap["date"];
// Create a range string formatter
// The second and third arguments are optional strings that are used to format
// any open-ended lower bound or open-ended upper bound, respectively.
RangeStringFormatter formatter = new RangeStringFormatter<DateTime>("{0:d} to {1:d}", "Before {1:d}", "{0:d} and After");
// Loop through the facet values
foreach (BrowseFacet facetValue in rangeFacet.GetFacets())
{
    // Format the range string
    var formattedForDisplay = formatter.Format(facetValue.Value);
    
    Console.WriteLine("'" + facetValue.Value + "' was converted to '" + formattedForDisplay + "'");
}
``` 

Output (assuming en-US culture):

```
'[* TO 2001/12/31]' was converted to 'Before 12/31/2001'
'[2002/01/01 TO 2003/12/31]' was converted to '1/1/2002 to 12/31/2003'
'[2004/01/01 TO 2005/06/30]' was converted to '1/1/2004 to 6/30/2005'
'[2005/06/30 TO *]' was converted to '6/30/2005 and After'
```

> NOTE: Formatted range strings are not valid as selection values. Typically, you will still need to store the original range string in a hidden field/attribute on the UI even if you don't display it so you can use it to do another browse after the user changes their selections.

### ComboFacetHandler
Combines the values of 2 or more dependent facet handlers into a single facet separated by a delimiter.

### GeoFacetHandler
A facet handler that has 2 dependent facet handlers - one for longitude and one for latitude values. BrowseSelection values are specified as formatted strings in the format "30,75:100", where 30 is the latitude, 75 is the longitude, and 100 are the number of miles or kilometers (depending on the miles flag set in the constructor). Results are those facets that have latitude and longitude values that fall within the radius of the selection.

### BucketFacetHandler
Can be used to cherry pick specific values that are used to define a "bucket". For example, your documents contain individual values 1 through 5. You wan to put the odd numbers in one bucket and the even numbers in another bucket. You can specify the first bucket as an array `new string[] { "1", "3", "5" }` and the second bucket as `new string[] { "2", "4" }`.

### FilteredRangeFacetHandler
This is a facet handler to builds on another range facet handler with a different set of pre-defined ranges. See the RangeFacetHandler section above for a primer on range strings.

Specify the instance:
```cs
string[] ranges = new string[] { "[2001/01/01 TO 2001/12/30]",
                                 "[2007/01/01 TO 2007/12/30]" };
FilteredRangeFacetHandler handler =
  new FilteredRangeFacetHandler("filtered_date", "date", ranges);
```

Build the selection:
```cs
req.SetFacetSpec("filtered_date", new FacetSpec());
```

Output:
```
facets=[[2001/01/01 TO 2001/12/30](1), [2007/01/01 TO 2007/12/30](1)]
```

Note that this facet handler can be instantiated at runtime and added as a runtime-facet handler:
```cs
BoboBrowser browser = new BoboBrowser();
browser.SetFacetHandler(handler);
```

This is especially useful when we don't know the range set until query time, e.g. "2 days ago from now".

### SimpleGroupbyFacetHandler
This is a composite facet handler that depend on a set of SimpleFacetHandler instances and provides a SQL-GroupBy-like functionality/view on the resulting facets values, e.g.
```
SELECT count(*) FROM ... GROUP BY color,shape,number;
```

Specify the instance:
```cs
List<string> dependsNames = new List<string>();
dependsNames.Add("color");
dependsNames.Add("shape");
dependsNames.Add("number");
 
// separator is the comma
SimpleGroubyFacetHandler handler =
    new SimpleGroupbyFacetHandler("groupby", dependsNames, ",");
```

Build the selection:
```cs
BrowseSelection sel = new BrowseSelection("groupby");
sel.AddValue("red,square");
req.AddSelection(sel);
 
FacetSpec fspec = new FacetSpec();
req.SetFacetSpec("groupby", fspec);
```
Output:
```
facets=[red,square,0005(1), red,square,0010(1)|red,square,0005(1), red,square,0010(1)]
```

### VirtualSimpleFacetHandler
To Be Documented

### MultiValueWithWeightFacetHandler
To Be Documented

### AttributesFacetHandler
To Be Documented

### MultiRangeFacetHandler
To Be Documented

---------
## Prebuilt Runtime Facet Handlers ##

In addition to static facet handlers, which must be defined with pre-determined values, there are also runtime facet handlers. Runtime facet handlers can be injected using a custom RuntimeFacetHandlerFactory or by calling BoboBrowser.SetFacetHandler() and can contain calculated or changing values such as the current time.

They can also be used as a standard facet handlers (if setting the values statically is sensible) because they  support the IFacetHandler interface.

### DynamicTimeRangeFacetHandler
A specialized range facet handler that uses blocks of time measured from the current time. The blocks are specified as a single value in the format dddhhmmss. (ddd: days (000-999), hh : hours (00-23), mm: minutes (00-59), ss: seconds (00-59)). The time ranges must be specified in ascending order and each block assumes the time range from the previous block + 1 second to the current block is the range. 

The current time is specified as the number of milliseconds since January 1, 1970 in universal coordinated time (UTC). For convenience, there is a GetTime() extension method in the BoboBrowse.Net.Support namespace that can be used to convert any DateTime to this format. For example, you can use DateTime.Now.GetTime() for the current time.

### HistogramFacetHandler&lt;T&gt;
HistogramFacetHandler&lt;T&gt; is a runtime facet handler that works on top of a number based facet handler, called the data facet handler. T must be a numeric data type. T and the type of the term list of the data facet handler must match. If the the data facet handler is an instance of RangeFacetHandler, it should not have the predefined ranges, otherwise loading of HistogramFacetHandler will fail.

You must specify the name of the data facet handler, the range (start and end) of values you want to collect a histogram and the unit (the width of a "bin") when you construct the HistogramFacetHandler object.

```cs
public HistogramFacetHandler(String name, String dataHandlerName, T start, T end, T unit)
```

HistogramFacetHandler supports BrowseSelection. It simply passes the selection to the data facet handler to build a filter. ExpandSelection of FacetSpec must be set to true to collect counts of hits that don't match the selection.

The facet values returned by the count collector of HistogramFacetHandler are the bin numbers starting from 0. They are not the values from the data facet handlers. It is applications responsibility to map the bin numbers to intervals of the actual values.

### GeoSimpleFacetHandler
To Be Documented