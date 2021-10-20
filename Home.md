# What is Mapex?
Mapex is a dynamic mapping engine to extract, transform and load data using YAML directives from various data sources.

# What is a directive?
A directive is a YAML structured document. It is essentially, a recipe for processing an item. By "item" we mean an email, a file, an attachment, a downloaded document from a web service and so on...

A directive can be seen as a pipeline, with pluggable components, that starts with a where section, followed by an extract section and then followed by a transform section and finally, a map section. A directive may, optionally, have a filter section and an intercept section.

Essentially, every directive must have, at least, the following tags:

```
---
where:
extract:
map:
```

## Writing directives
There are a number of things to remember when writing directives:

1. Indentation matters (a lot!)
2. Do not use tabs, always use spaces
3. Keep indentation consistent

