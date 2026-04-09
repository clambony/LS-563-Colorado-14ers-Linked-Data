# LS-563-Colorado-14ers-Linked-Data

This linked data project looks at all of the fourteen thousand foot peaks in Colorado, and maps their properties to linked data sources.

There are two files present in this project.

The first file, titled, **Colorado14ers_data_mapping_rdf.xlsx**, contains two sheets. The first is called **Data**. Here you will find a table with all 58 14ers, and their properties. The second sheet in this file is called **Mapping Table** and contains the mapping table which maps the properties from the data table to linked data properties with examples. Below that on the same sheet you will find the RDF diagram which displays the same information visually.

The second file, titled, **Colorado_14ers.ttl**, is a Turtle file which represents the RDF transform of the raw data using Terse RDF Triple Language.

## Dataset Description

The data present in this project is a full list of all of the fourteen thousand foot peaks, known as 14ers, in the state of Colorado. They are each described by 5 properties including The instance of the mountain, Mountain Range, Elevation, Prominence, and Difficulty.  

## Ontologies and Controlled Vocabularies

The ontology used for this project was the Wikidata WikiProject Ontology. All properties and URIs were pulled from WikiData.

Properties: p: <http://www.wikidata.org/wiki/Property:> 
Items: wd:    <http://www.wikidata.org/wiki/>

## Linking Strategy

The main linking involved in this data comes from the relationship between mountain and mountain range. If further work was to be done in expanding the dataset, there could be several additional relevant properties pulled in from the mountain range. 

Similarly difficulty is also a URI, because it can link you to other peaks with the same difficulty. 

Prominence and Elevation are naturally literals, because they just describe a measurement.

## Sample Tripples
```
    wd:Q657225  rdf:type       wd:Q8502;
            wd:Property:P2044  "14440"^^xsd:double;
            wd:Property:P2660  "9093"^^xsd:double;
            wd:Property:P4552  wd:Q1478903 .
```
Human readable

```
    Mount Elbert  type      Mountain;
            Elevation_ft  "14440"^^xsd:double;
            Prominence_ft  "9093"^^xsd:double;
            Mountain Range  Sawatch Range .
```
