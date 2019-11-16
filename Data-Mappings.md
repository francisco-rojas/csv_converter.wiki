# Data Mappings

*csv_converter* takes tabulated data in the form of arrays or hashes and then groups and transforms such data based on the mappings provided. There are two ways to provide such mappings: YAML files or ruby hashes. The following instructions and examples will assume the following CSV data is being processed (for a more complex example checkout the [specs](https://github.com/francisco-rojas/csv_converter/tree/master/spec)):

```
First Name, Last Name, Make, Model, Year, Color
John, Smith, Ford, Mustang, 2000, Black
Julian, Moore, Toyota, Yaris, 2005, Red
Joe, Black, Volvo, V40, 2015, Gold
```

| First Name  | Last Name | Make    | Model   | Year | Color |
| ----------- | --------- | ------- | ------- | ---- | ----- |
| John        | Smith     | Ford    | Mustang | 2000 | Black |
| Julian      | Moore     | Toyota  | Yaris   | 2005 | Red   | 
| Joe         | Black     | Volvo   | V40     | 2015 | Gold  |

This is just a list of vehicles owned by a given person.

#### Working with YAML files

*csv_converter* assumes that one or more columns represent an entity. In the data sample provided above we can identify two entities: *person* and *vehicle*.