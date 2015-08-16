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

![Harvest Configuration Example](https://dl.dropboxusercontent.com/u/4882345/CkanHarvestConfiguration.png)