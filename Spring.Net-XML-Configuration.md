Unlike the original Java version, Spring.Net dependency injection support is provided as a separate [add-on NuGet package](http://www.nuget.org/packages/BoboBrowse.Net.Spring/). This functionality allows the configuration of IFacetHandler implementations in XML rather than in code. This functionality "just works" under the following conditions:

1. The [BoboBrowse.Net.Spring NuGet package](http://www.nuget.org/packages/BoboBrowse.Net.Spring/) is installed into the project.
2. The configuration is based on a Lucene.Net FSDirectory-based index (it won't work based on an in-memory index).
3. There is a Spring.Net XML configuration file named "bobo.spring" in the same directory as the Lucene.Net index that is being targeted.
4. No or a null `IEnumerable<IFacetHandler> facetHandlers` argument is passed to the BoboIndexReader.GetInstance() or the BoboIndexReader.GetInstanceAsSubReader() static method.

Do note that instances of IFacetHandler are the only types that can be automatically injected into BoboBrowse.Net.

### Example Spring.Net Configuration ###

Spring.Net configuration is similar to the Spring (Java) configuration, but is based around the .NET type system. There is already an [extensive guide on how to configure Spring.Net in XML](http://www.springframework.net/doc-latest/reference/html/objects.html#object-factory-properties-detailed), so we will just go over the basics here.

```xml
<objects xmlns="http://www.springframework.net"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.springframework.net http://www.springframework.net/xsd/spring-objects.xsd" >
  
  <!-- This is an example of how facet handlers can be configured using an XML file via the Spring.Net 
       dependency injection container. This requires the BoboBrowse.Net.Spring package, and you must 
       call an overload of BoboIndexReader.GetInstance that does not accept an IEnumerable<IFacetHandler> 
       as an argument. Additionally, you must name the configuration file "bobo.spring" and it must reside 
       in the same directory as a Lucene.Net index. If you have multiple Lucene.Net indexes, you can use
       multiple "bobo.spring" configuration files.
       
       IFacetHandler is the only interface that can be injected automatically into BoboBrowse.Net. 
       
       Consult the Spring.Net documentation at http://www.springframework.net/doc-latest/reference/html/objects.html
       for complete examples of how you can wire up types, specify constructor arguments, and initialize property values.
       -->
  
  <object id="color" type="BoboBrowse.Net.Facets.Impl.SimpleFacetHandler, BoboBrowse.Net">
    <constructor-arg value="color"/>
    <property name="TermCountSize" value="Small"/>
  </object>

  <object id="category" type="BoboBrowse.Net.Facets.Impl.SimpleFacetHandler, BoboBrowse.Net">
    <constructor-arg value="category"/>
    <property name="TermCountSize" value="Medium"/>
  </object>

  <object id="city" type="BoboBrowse.Net.Facets.Impl.PathFacetHandler, BoboBrowse.Net">
    <constructor-arg value="city"/>
    <property name="Separator" value="/" />
  </object>

  <object id="makemodel" type="BoboBrowse.Net.Facets.Impl.PathFacetHandler, BoboBrowse.Net">
    <constructor-arg value="makemodel"/>
    <property name="Separator" value="/" />
  </object>

  <object id="year" type="BoboBrowse.Net.Facets.Impl.RangeFacetHandler, BoboBrowse.Net">
    <constructor-arg name="name" value="year"/>
    <constructor-arg name="termListFactory">
      <object type="BoboBrowse.Net.Facets.Data.PredefinedTermListFactory, BoboBrowse.Net">
        <constructor-arg value="System.Int32"/>
        <constructor-arg value="00000000000000000000" />
      </object>
    </constructor-arg>
    <constructor-arg name="predefinedRanges">
      <list element-type="string">
        <value>[1993 TO 1994]</value>
        <value>[1995 TO 1996]</value>
        <value>[1997 TO 1998]</value>
        <value>[1999 TO 2000]</value>
        <value>[2001 TO 2002]</value>
      </list>
    </constructor-arg>
  </object>

  <object id="price" type="BoboBrowse.Net.Facets.Impl.RangeFacetHandler, BoboBrowse.Net">
    <constructor-arg name="name" value="price"/>
    <constructor-arg name="termListFactory">
      <object type="BoboBrowse.Net.Facets.Data.PredefinedTermListFactory, BoboBrowse.Net">
        <constructor-arg value="System.Single"/>
        <constructor-arg value="00000000000000000000" />
      </object>
    </constructor-arg>
    <constructor-arg name="predefinedRanges">
      <list element-type="string">
        <value>[2001 TO 6700]</value>
        <value>[6800 TO 9900]</value>
        <value>[10000 TO 13100]</value>
        <value>[13200 TO 17300]</value>
        <value>[17400 TO 19500]</value>
      </list>
    </constructor-arg>
  </object>

  <object id="mileage" type="BoboBrowse.Net.Facets.Impl.RangeFacetHandler, BoboBrowse.Net">
    <constructor-arg name="name" value="mileage"/>
    <constructor-arg name="termListFactory">
      <object type="BoboBrowse.Net.Facets.Data.PredefinedTermListFactory, BoboBrowse.Net">
        <constructor-arg value="System.Int32"/>
        <constructor-arg value="00000000000000000000" />
      </object>
    </constructor-arg>
    <constructor-arg name="predefinedRanges">
      <list element-type="string">
        <value>[* TO 12500]</value>
        <value>[12501 TO 15000]</value>
        <value>[15001 TO 17500]</value>
        <value>[17501 TO *]</value>
      </list>
    </constructor-arg>
  </object>

  <object id="tags" type="BoboBrowse.Net.Facets.Impl.MultiValueFacetHandler, BoboBrowse.Net">
    <constructor-arg value="tags" />
  </object>
  
</objects>
```

Each `<object>` element in the above file is a separate instance of `IFacetHandler`. 

The type argument is the [.NET Assembly-Qualified name](http://msdn.microsoft.com/en-us/library/system.type.assemblyqualifiedname(v=vs.110).aspx) of a class that implements `IFacetHandler`. All of the built-in `IFacetHandler` implementations are in the `BoboBrowse.Net.Facets.Impl` namespace.

Within the `<object>` element, there can be zero to many `<constructor-arg>` elements and/or `<property>` elements. 

The `<constructor-arg>` elements specify the arguments that will be passed into a constructor. Do note that sometimes you need to specify the name of the argument to avoid ambiguity between constructor overloads.

The `<property>` element will initialize a named public property of the class with the value that you specify.

The above Spring.Net XML configuration is exactly equivalent to the following C# code:

```cs
var facetHandlers = new List<IFacetHandler>();

facetHandlers.Add(new SimpleFacetHandler("color") 
{ 
	TermCountSize = BoboBrowse.Net.Facets.TermCountSize.Small 
});
facetHandlers.Add(new SimpleFacetHandler("category") 
{ 
	TermCountSize = BoboBrowse.Net.Facets.TermCountSize.Medium 
});
facetHandlers.Add(new PathFacetHandler("city") 
{ 
	Separator = "/" 
});
facetHandlers.Add(new PathFacetHandler("makemodel") 
{ 
	Separator = "/" 
});
facetHandlers.Add(new RangeFacetHandler(
	"year", 
	new PredefinedTermListFactory(typeof(System.Int32), "00000000000000000000"), 
	new string[] { "[1993 TO 1994]", "[1995 TO 1996]", "[1997 TO 1998]", 
		"[1999 TO 2000]", "[2001 TO 2002]" }
));
facetHandlers.Add(new RangeFacetHandler(
	"price", 
	new PredefinedTermListFactory(typeof(System.Single), "00000000000000000000"), 
	new string[] { "[2001 TO 6700]", "[6800 TO 9900]", "[10000 TO 13100]", 
		"[13200 TO 17300]", "[17400 TO 19500]" }
));
facetHandlers.Add(new RangeFacetHandler(
	"mileage", 
	new PredefinedTermListFactory(typeof(System.Int32), "00000000000000000000"), 
	new string[] { "[* TO 12500]", "[12501 TO 15000]", "[15001 TO 17500]", 
		"[17501 TO *]" }
));
facetHandlers.Add(new MultiValueFacetHandler("tags"));
```
