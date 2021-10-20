# Map
Mandatory. This is the final step in processing an item where it is mapped to a data structure that can be stored in the Document Exchange database. 

This is the final step in processing an item where it is mapped to a data structure that can be stored in a database. 

The following mappers are available, viz.:
- !default_mapper

## Syntax

Below is the the general syntax of the map block and its available tags:

```
map:
    !default_mapper
    as: {data-structure}
```

|Tag|Description|Examples|
|---|---|---|
|`as`|Canonical type to the map the extracted object to. Mandatory. |`DataModels.Transaction, DataModels`|
