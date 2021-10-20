# Transform
Optional. A series of transformations to apply to the extracted data in order to shape it into the final form before mapping it to the destination data structure.

A property transformer may used to transform a property value from one value to another. For example, by appending a value to a property, by taking away something from the property value or to replace it with something else.

The default transformer (`!default_transformer`) has a number of built-in property transformers, viz.:
- Append
- Yank
- Trim
- Translate
- Convert
- Resolve
- Alias
- Create

## !default_transformer

### Syntax
Below is the the general syntax of the transform block and its available tags:

```
transform:
    !default_transformer
    properties:
        - property: {property}
          create: {create}
          yank: {regular-expression}
          trim: {regular-expression}
          translate: {translate}
          convert: {convert}
          append: {append}
          resolve: {resolve}
          as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`property`|Name of the property whose value must be transformed. Mandatory. |`PortfolioCode`|
|`as`|Name of the property after the transformation has been applied.|`FundId`|

### Create

The create transformer is used to create properties with a specific value.

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
          create:
              value: {value}
              overwrite: {true|false}
```

|Tag|Description|Examples|
|---|---|---|
|`value`|Value to set on the created property.|Use `"[null]"` for null, or any other value.|
|`overwrite`|Overwrite the property with the given value, if it already exists on the object.|`{true|false}`|

### Append

The appender transformer is used to either append a value to the front of a property or to the back of a property.

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
          append:
              value: {value}
              postfix: {true|false}
          as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`value`|Value to append to the specified property.|`my-`|
|`postfix`|Specifies whether the value must be appended to the front or the back of the property value.|`{true|false}`|

### Yank

The yanker is used to extract a part of a property value, using regular expressions, and replace the original value with the yanked value. 

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
          yank: {regular-expression}
          as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`yank`|Regular expression with a capture group that matches the property name to extract from the property value.|`(?<property>[\d]+)`|

### Trim

The trimmer is used to remove a part of a string.

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
           trim: {regular-expression}
           as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`trim`|Regular expression that matches the part of the string to remove.|`.+[ to ]`|

### Translate

The translator is used to translate a property value from one value to another.

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
          translate:
              - when: {value-1|[empty]}
                then: {alternative-value-1}
              - when: {value-2|[empty]}
                then: {alternative-value-2}
          as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`when`|Value to match. Use `[empty]` to match `null` or empty values |`10` or `[empty]`|
|`then`|Value to replace the matched value with|`Contribution`|

### Convert

The converter is used to convert a property value from one type to another.

#### Syntax
```
transform:
    !default_transformer
    properties:
        - property: {property}
          convert:
              to: {type}
              format: {format}
          as: {alias}
```

|Tag|Description|Examples|
|---|---|---|
|`type`|Type to convert the value to|`System.Decimal, mscorlib` or ``System.Nullable`1[System.Decimal], mscorlib``|
|`format`|Specifies the format of the source date. Mandatory for dates.|`dd/MM/yyyy`|
