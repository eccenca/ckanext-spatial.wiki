The following configurations are tested against CSW endpoint at: http://www.geomis.sachsen.de/soapServices/CSWStartup

You have to specify configuration in the "configuration" field, while creating a new harvest job. See the screenshot below.
![Harvest Configuration Example](https://dl.dropboxusercontent.com/u/4882345/CkanHarvestConfiguration.png)
To filter out only datasets related to Leipzig, specify the following configuration:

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

To collect CSW records, which (has leipzig in any field AND dct:modified between 2015-03-01 and 2015-03-03). On 2015-08-16 (16th August) it resulted to 5 CSW objects.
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



The following config will collect all CSW records, which (has leipzig in any field AND dct:modified between 2015-03-01 and 2015-03-03) OR (has dresden in any field). On 2015-08-16 (16th August) it resulted to 1861 CSW objects.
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