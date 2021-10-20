# Filter
Optional. A set of criteria that specifies which data to include from the extracted data.

The following filters are available, viz.:
- !default_filter

## !default_filter

### Syntax
Below is the the general syntax of the filter block and its available tags:

```
filter:
    !default_filter
    where: {criteria}
```

|Tag|Description|Examples|
|---|---|---|
|`where`|Criteria to use when deciding which data to include. Mandatory. |`Item["TypeCode"].ToString() == "HO" OR Item["TypeCode"].ToString() == "HC"` |
|||`Item["DocAmount"].ToString() != "" AND Item["DocumentDate"].ToString() != "" AND NOT Item["Narrative"].ToString().StartsWith("MFS")`|

To select a property use the format `Item[{property-name}]`.

## Operators

|Operator|Description|
|---|---|
|`==`|equals|
|`!=`|not equal
|`>`|greater than|
|`>=`|greater than or equal|
|`<`|less than|
|`<=`|less than or equal|
|`&&`|and|
|`and`|and|
|`\|\|`|or|
|`or`|or|
