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