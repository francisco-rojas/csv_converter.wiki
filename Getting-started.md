### Table of Contents

1. [Data Mappings](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings)
    - [Mappings in YAML files](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#working-with-yaml-files)
    - [Mappings in ruby hashes](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#mappings-in-ruby-hashes)
    - [Processing data based on headers](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#processing-data-based-on-headers)
    - [Processing data based on column position](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#processing-data-based-on-column-position)
    - [Processing nested data](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#processing-nested-data-csv-within-csv)
2. [Data Conversions](https://github.com/francisco-rojas/csv_converter/wiki/Data-Conversions)


## Introduction

*csv_converter* takes tabulated data in the form of arrays or hashes and then groups and transforms such data based on the mappings provided. These guides assume that the following _vehicle_owners.csv_ file is being processed (for a more complex example check out the [specs](https://github.com/francisco-rojas/csv_converter/tree/master/spec)):

```
First Name,Last Name,Make,Model,Year,Color,Purchase Date
John,Smith,Ford,Mustang,2000,Black,25/01/99
Julian,Moore,Toyota,Yaris,2005,Red,13/04/05
Joe,Black,Volvo,V40,2015,Gold,03/02/16
```

| First Name  | Last Name | Make    | Model   | Year | Color | Purchase Date |
| ----------- | --------- | ------- | ------- | ---- | ----- | ------------- |
| John        | Smith     | Ford    | Mustang | 2000 | Black | 25/01/99      | 
| Julian      | Moore     | Toyota  | Yaris   | 2005 | Red   | 13/04/05      |
| Joe         | Black     | Volvo   | V40     | 2015 | Gold  | 03/02/16      |

This data represents a list of vehicles owned by a person.

#### Try it yourself

```ruby
# run `bundle console` and execute the following code

require 'csv'
require 'yaml'

data = <<-DATA
First Name,Last Name,Make,Model,Year,Color,Purchase Date
John,Smith,Ford,Mustang,2000,Black,25/01/99
Julian,Moore,Toyota,Yaris,2005,Red,13/04/05
Joe,Black,Volvo,V40,2015,Gold,03/02/16
DATA

config = <<-MAPPINGS
owner:
  first_name:
    header: First Name
  last_name:
    header: Last Name
vehicle:
  make:
    header: Make 
  model:
    header: Model
  year:
    header: Year
  color:
    header: Color
  purchase_date:
    header: Purchase Date
MAPPINGS

rows     = CSV.parse(data, headers: true)
mappings = YAML.load(config).with_indifferent_access
CSVConverter::FileProcessor.new('vehicle_owners.csv', rows, mappings).call
```
