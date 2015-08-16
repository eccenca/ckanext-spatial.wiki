The following configurations are tested against CSW endpoint at: http://www.geomis.sachsen.de/soapServices/CSWStartup

You have to specify configuration in the "configuration" field, while creating a new harvest job. See the screenshot below.
![Harvest Configuration Example](https://dl.dropboxusercontent.com/u/4882345/CkanHarvestConfiguration.png)
To filter out only datasets related to Leipzig, specify the following configuration. On 2015-08-16 (16th August) it resulted in 106 CSW objects.

```
{
"constraints": [
  {
    "type": "PropertyIsLike",
    "propertyname": "csw:AnyText",
    "literal": "*leipzig*"
  }
]
}
```

To collect CSW records, which (has leipzig in any field AND dct:modified between 2015-03-01 and 2015-03-03). On 2015-08-16 (16th August) it resulted in 5 CSW objects.
```
{
"constraints": [
  [{
    "type": "PropertyIsLike",
    "propertyname": "csw:AnyText",
    "literal": "*leipzig*"
  },
  {
    "type": "PropertyIsBetween",
    "propertyname": "dct:modified",
    "lower": "2015-03-01",
    "upper": "2015-03-03"
  }]
]
}
```

You can also collect CSW records, which (has leipzig in any field OR dct:modified between 2015-03-01 and 2015-03-03). Just remove the square brackets. Square brackets group constraints together, so that both of them should be fulfilled at the same time.
On 2015-08-16 (16th August) the following config resulted in 122 CSW objects.
```
{
"constraints": [
  {
    "type": "PropertyIsLike",
    "propertyname": "csw:AnyText",
    "literal": "*leipzig*"
  },
  {
    "type": "PropertyIsBetween",
    "propertyname": "dct:modified",
    "lower": "2015-03-01",
    "upper": "2015-03-03"
  }
]
}
```

The following config is more complex and include AND and OR relations. It will collect all CSW records, which (has leipzig in any field AND dct:modified between 2015-03-01 and 2015-03-03) OR (has dresden in any field). On 2015-08-16 (16th August) it resulted in 1861 CSW objects.
```
{
"constraints": [
  [{
    "type": "PropertyIsLike",
    "propertyname": "csw:AnyText",
    "literal": "*leipzig*"
  },
  {
    "type": "PropertyIsBetween",
    "propertyname": "dct:modified",
    "lower": "2015-03-01",
    "upper": "2015-03-03"
  }],
  {
    "type": "PropertyIsLike",
    "propertyname": "csw:AnyText",
    "literal": "*dresden*"
  }
]
}
```

To get a specific resource by id, you can use "PropertyIsEqualTo" constraint with "dc:identifier" as "propertyname". The following config will fetch exactly three CSW records:
```
{
"constraints": [
  {
    "type": "PropertyIsEqualTo",
    "propertyname": "dc:identifier",
    "literal": "4e73fafe-3534-411e-98c7-765d385bd18d"
  },
  {
    "type": "PropertyIsEqualTo",
    "propertyname": "dc:identifier",
    "literal": "5c708173-8129-4b9e-a546-1617e251974b"
  },
  {
    "type": "PropertyIsEqualTo",
    "propertyname": "dc:identifier",
    "literal": "a9a13167-98ff-4405-bed7-6690db4620c4"
  }
]
}
```

To filter by bounding box use the following configuration. We filter Leipzig by the bounding box taken from [http://isithackday.com/geoplanet-explorer/index.php?woeid=671072](geoplanet-explorer). Received 635 out of 2268 CSW records.
+ LowerCorner is South-West, the values are "longitude latitude"
+ UpperCorner is North-East, the values are "longitude latitude"
```
{
"constraints": [
  {
    "type": "BoundingBox",
    "LowerCorner": "12.24398 51.243069",
    "UpperCorner": "12.55773 51.450062"
  }
]
}
```

To filter out the properties from the result set you can use "PropertyIsNotEqualTo". The following config filters out CSW records with dc:identifier "d9304ca2-b58a-4b26-b5c9-210950e686c3" and "aa59d080-dc23-4e26-8d29-d2f8b659cb9f". Received 633 out of 2268 CSW records.

```
{
"constraints": [
  [{
    "type": "BoundingBox",
    "LowerCorner": "12.24398 51.243069",
    "UpperCorner": "12.55773 51.450062"
  },
  {
    "type": "PropertyIsNotEqualTo",
    "propertyname": "dc:identifier",
    "literal": "d9304ca2-b58a-4b26-b5c9-210950e686c3"
  },
  {
    "type": "PropertyIsNotEqualTo",
    "propertyname": "dc:identifier",
    "literal": "aa59d080-dc23-4e26-8d29-d2f8b659cb9f"
  }
  ]
]
}
```

The following configuration will filter all the datasets which has "gmd:CI_ResponsibleParty" property equal to "Stadt Leipzig, Amt für Geoinformation und Bodenordnung" OR "gmd:organisationName" equal to "Stadt Leipzig, Amt für Geoinformation und Bodenordnung". THIS ONE DOES NOT WORK! Returns 500 error. Because there are no "gmd:CI_ResponsibleParty" or "gmd:organisationName" properties returned. The query can be formed against "dct:abstract" using "PropertyIsLike" clause though.
```
{
"constraints": [
  {
    "type": "PropertyIsEqualTo",
    "propertyname": "gmd:CI_ResponsibleParty",
    "literal": "Stadt Leipzig, Amt für Geoinformation und Bodenordnung"
  },
  {
    "type": "PropertyIsEqualTo",
    "propertyname": "gmd:organisationName",
    "literal": "Stadt Leipzig, Amt für Geoinformation und Bodenordnung"
  }
]
}
```

The use cases above cover all implement constraints, other possible constraints can be found following the link: [owslib.fes source](https://github.com/geopython/OWSLib/blob/master/owslib/fes.py)