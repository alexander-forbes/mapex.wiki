# Extract
Mandatory. The extract section of the directive provides the how-to for extracting information from the item. In other words, it is where we specify how we want the data to be grouped or summed and which data to select from the item.

A number of extractors exist for extracting data from items, viz.:
- !html_email_body, and
- !excel.

## !html_email_body
To extract data from a HTML email body, the following block of code can be used:

### Syntax
```
extract:
    !html_email_body
    using: {regular-expression}
        options:
            preserve_newlines: {true|false}
```
|Tag|Description|Examples|
|---|---|---|
|`using`|Must specify a [regular expression](http://regexhero.net/reference/), with capture groups, to extract the relevant parts of the email body after all HTML tags have been stripped from the input.|`(?<Date>[\d]+/[\d]+/[\d]+)`|
|`preserve_newlines`|When `preserve_newlines` is set to true, `\r\n` characters will *not* be stripped from the email body. The regular expression must then be written in such a manner that it will deal with whitespace.|`true` or `false`|

## !excel
To extract data from a comma-separated value file, the following block of code can be used. In most cases, auto-mapping can be used to import the data, from CSV, using the headers as property names.

### Syntax
```
extract:
    !excel
    options:
        format: {excel|csv}
        automap: {true|false}
        delimiter: {delimiter}
        rowheader: {true|false}
        skip-last-row: {true|false}
    data:
        aggregations: {aggregations}
        attributes: {attributes}
```
There are two main tags that can be specified under the `extract` tag, viz. `options` and `data`.

### Options
This tag configures the Excel extractor by specifying the type of file that is being extracted, viz. Excel or CSV. In the case of a CSV file, it provides additional information such as the delimiter.

|Tag|Description|Examples|
|---|---|---|
|`format`|Specifies the type of file that is being extracted.|`excel` or `csv`|
|`automap`|Use the column headers as property names, after all spaces have been removed.|`true` or `false`|
|`delimiter`|Specifies the delimiter, in double-quotes, that is used to delimit the fields in the source file|A tab should be specified as `"\t"` and comma as `","`|
|`rowheader`|Indicates that the file has a header row which should be skipped during the data import.|`true` or `false`|
|`skip-last-row`|Indicates whether the last row should be removed from the table before processing. Only applies to CSV.|`true` or `false`|

### Data
Identifies the data that needs to be extracted from the file as well as any aggregations to perform on the data during the extraction process.

|Tag|Description|Examples|
|---|---|---|
|`aggregations`|Aggregations to perform on the data such as sum, min or max. See Aggregations table.||
|`attributes`|Attributes to select from the source file. See Attributes table.||

### Aggregations
```
aggregations:
    - function: {sum|min|max|nop}
      sheet: {string}
      rows: {rows}
      column: {column}
      type: {type}
      using: {using}
      include: {include}
      as: {alias}
```
|Tag|Description|Examples|
|---|---|---|
|`function`|Aggregation function to apply on the specified rows.|`sum`, `min`, `max` or `nop`|
|`sheet`|Name of the sheet from which to extract data. This tag is only required if there are multiple sheets in the file.|`Sheet1`|
|`rows`|Specifies the rows from which to extract data. A question mark can be used when there are an unknown number of rows.|`2..3`, `1..?` or `5..?`|
|`column`|The column on which to perform the aggregation.|`L`|
|`type`|Type of the column on which the aggregation is being performed.|`System.Decimal, mscorlib`|
|`using`|See Using table.||
|`include`|See Include table.||
|`as`|The name of the aggregation result property.|`Total`|

#### Using
Use the `using` clause to specify the data on which to perform the aggregation function.
```
using:
    where: {where}
    group-by: {group-by}
```
|Tag|Description|Examples|
|---|---|---|
|`where`|See Where table.||
|`group-by`|See the GroupBy table.||

#### Where
Use the `where` clause to specify which data to include when grouping data.
```
where:
    column: {column-1}
    - is: {value-1}
    - is: {value-2}
```

|Tag|Description|Examples|
|---|---|---|
|`column`|Name of the column to evaluate|`L`|
|`is`|Values to compare a cell against.|`PARCAS`|

#### Group-By
Use the `group-by` clause to group data based on the values of the specified columns. 
```
group-by:
    - column: {column-1}
      as: {alias-1}
    - column: {column-2}
      as: {alias-2}
```

|Tag|Description|Examples|
|---|---|---|
|`column`|Name of the column to use when grouping data. The order in the directive determines the grouping order.|`L`|
|`as`|Property name to use for the key of the grouping.|`PortfolioID`|

#### Include
Use the `include` clause to include additional columns into the group.
```
include:
    - column: {column-1}
      as: {alias-1}
    - column: {column-2}
      as: {alias-2}
```

|Tag|Description|Examples|
|---|---|---|
|`column`|Name of the column to include into the grouping.|`L`|
|`as`|Property name to use for the included column.|`PortfolioID`|

### Attributes
Attributes are used to get the values from specific cells in an Excel file.
```
attributes:
    - sheet: {sheet}
      cell: {cell}
      where: {where}
      as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`sheet`|Name of the sheet from which to extract cell value.|`Transactions`|
|`cell`|The cell from which to extract the value.|`C2`|
|`where`|See the Where table.||
|`as`|Property name to use for the extracted value.|'PortfolioCode'|
