# Where
Mandatory. The where section of the directive will determine whether this directive can be used to process a particular item. It is the matching criteria that selects a directive. In other words, if an email comes from a specific sender or has a specific subject or attachment we need to use this directive to process the item. 

The where section of a directive determines whether this directive is able to process a particular item. Basically, it is the matching criteria that selects a directive based on the source of the item. 

The following where clauses are available, viz.:
- !from_subject_attachment
- !from_subject
- !file_system

## Syntax
Below is the the general syntax of the where block:

```
where:
```

## !from_subject
This where block is used to match an email message based on the sender's email address and the subject of the email message.

### Syntax
```
where:
    !from_subject
    from: {regular-expression}
    subject: {regular-expression}
```

|Tag|Description|Examples|
|---|---|---|
|`from`|A regular expression that matches the sender's email address|`^joe@test.com$`|
|`subject`|A regular expression that matches the subject of an email|`^ Daily Valuations$`|

## !from_subject_attachment
This where block is used to match an email message based on the sender's email address, the subject of the email and the name of an attachment.

### Syntax
```
where:
    !from_subject_attachment
    from: {regular-expression}
    subject: {regular-expression}
    attachment: {regular-expression}
```

|Tag|Description|Examples|
|---|---|---|
|`from`|A regular expression that matches the sender's email address|`^joe@test.com$`|
|`subject`|A regular expression that matches the subject of an email|`^Daily Valuations$`|
|`attachment`|A regular expression that matches the name of an attachment in the email message|`^Data \(FS[\d]+U\)_[\d]+-[\d]+-[\d]+.xlsx$`|

## !file_system
This where block is used to match a file from the file system based on the path, filename or extension.

### Syntax
```
where:
    !file_system
    filename: {regular-expression}
    path: {regular-expression}
    extension: {regular-expression}
```

|Tag|Description|Examples|
|---|---|---|
|`filename`|A regular expression that matches the name of the file to process.|`^AA 2800 Jun 2018.xlsx$`|
|`path`|Optional. A regular expression that matches the path of where the file resides.|`^c:\\temp\\$`|
|`extension`|Optional. A regular expression that matches the extension of the file to process.|`^.xls[x]*$`|
