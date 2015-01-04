### Index Formatting

When writing fields that will be used by facet handlers to a Lucene.Net index, it is important that they are always stored as formatted strings.

#### Numeric Data
Numeric data should be stored in a `Lucene.Net.Documents.Field`. In most cases, the field should not be tokenized and should be formatted with leading zeros. When storing data in the index, formatting must always be done using the invariant culture to ensure that it can consistently be read back again regardless of the culture of the current thread. For example:

```cs
int number = 19;
string numberFormatted = number.ToString("000000", System.Globalization.CultureInfo.InvariantCulture);
// numberFormatted is now "000019"
Field f = new Field("number", numberFormatted, Field.Store.NO, Field.Index.NOT_ANALYZED_NO_NORMS);
f.OmitTermFreqAndPositions = true;
doc.Add(f); // Add to the document
```

> **IMPORTANT:** Never store numeric data that is to be used as a faceted field in a `Lucene.Net.Documents.NumericField` (although you can use NumericField for fields that are not used by BoboBrowse.Net).

#### Date and Time Data
Dates must be stored as formatted strings in the Lucene.Net index, but there is more flexibility than what was provided in the Java version.

The first attempt is to use a `DateTime.Parse()` method call with the invariant culture. This natively supports the following formats:

* A string with a date and a time component.
* A string with a date but no time component. If the time component is absent, the method assumes 12:00 midnight. If the date component has a two-digit year, it is converted to a year based on the Calendar.TwoDigitYearMax of the current culture's current calendar or the specified culture's current calendar (if you use an overload with a non-null provider argument).
* A string with a time but no date component. The method assumes the current date unless you call the Parse(String, IFormatProvider, DateTimeStyles) overload and include DateTimeStyles.NoCurrentDateDefault in the styles parameter, in which case the method assumes January 1, 0001.
* A string that includes time zone information and conforms to ISO 8601. In the following examples, the first string designates Coordinated Universal Time (UTC), and the second string designates the time in a time zone that's seven hours earlier than UTC:
( 2008-11-01T19:35:00.0000000Z or 2008-11-01T19:35:00.0000000-07:00 ).
* A string that includes the GMT designator and conforms to the RFC 1123 time format; for example:
Sat, 01 Nov 2008 19:35:00 GMT
* A string that includes the date and time along with time zone offset information; for example:
03/01/2009 05:42:00 -5:00

If that parsing fails, a second attempt is made to use the Lucene.Net.Documents.DateTools.StringToDate() method. If you use the corresponding Lucene.Net.Documents.DateTools.DateToString() method (any overload) when storing the data, it will be automatically recognized as a valid date.

Do note that when using the first method of formatting (above) that you must always ensure the date is stored in most significant to least significant number in order to ensure it is sorted correctly by Lucene.Net. That is, the year should always come first, then the month, then the day, etc.

### TermValueList Formatting

TermValueList is an immutable implementation of
```
List<string>
```
with some additional contracts:

- Seal() trims the unused elements
- IndexOf() return value has the same semantic as Array.BinarySearch()

Sometimes given the nature of the field values, it is more efficient to build implementations of TermValueList to contain primitive types.

There are built-in TermValueList types that contain specialized logic for string, int, short, long, float, double, char, and DateTime. By default, if none are specified a TermStringList is used.

To specify another data type, you must provide an instance of PredefinedTermListFactory or PredefinedTermListFactory&lt;T&gt; to the constructor of the facet handler. For example, here is a RangeFacetHandler definition with an double data type that represents a price would be specified:

```cs
IFacetHandler numberFacetHandler = new RangeFacetHandler(
    field, 
    new PredefinedTermListFactory<double>("c"), 
    new List<string> { "[* TO 3.00]", "[4.00 TO *]" });
```

Note that the argument passed to the PredefinedTermListFactory&lt;T&gt; is a [standard numeric format string](http://msdn.microsoft.com/en-us/library/dwhawy9k%28v=vs.110%29.aspx) for currency, so the output results are formatted with the currency of the current culture (the culture of the current thread). You can use any standard or custom format string supported by .NET matching the underlying data type.

You can specify a specific culture by calling another overload of PredefinedTermListFactory&lt;T&gt; that accepts a IFormatProvider instance.

```cs
IFacetHandler numberFacetHandler = new RangeFacetHandler(
    field, 
    new PredefinedTermListFactory<double>("c", new CultureInfo("pt-PT")), 
    new List<string> { "[* TO 3.00]", "[4.00 TO *]" });
```

