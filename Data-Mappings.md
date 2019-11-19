## Mappings in YAML files

*csv_converter* assumes that one or more columns represent an entity. In the [data sample](https://github.com/francisco-rojas/csv_converter/wiki) provided we can identify two entities: *owner* and *vehicle*. The columns *First Name* and *Last Name* are attributes of the vehicle owner while *Make, Model, Year, color* and *Purchase Date* are attributes of the vehicle. All attributes are strings, except for _Year_ and _Purchase Date_ which are integers and dates respectively.

In order to process such data we need to provide *csv_converter* with the mappings that will specify what attributes belong to what entity, and the data type of each attribute. The following YAML represents such mappings:

```yml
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
    converters:
      integer:
  color:
    header: Color
  purchase_date:
    header: Purchase Date
    converters:
      date:
        date_format: "%m/%d/%y"
```
Given the previous input data and mappings _csv_converter_ will produce the following output:
```ruby
[
  {
    "owner" => { 
      "first_name" => "John", 
      "last_name" => "Smith"
    }, 
    "vehicle" => { 
      "make" => "Ford", 
      "model" => "Mustang", 
      "year" => 2000, 
      "color" => "Black", 
      "purchase_date" => #<Date: 1999-01-25 ((2451204j,0s,0n),+0s,2299161j)>
    }
  }, 
  {
    "owner" => { 
      "first_name" => "Julian", 
      "last_name" => "Moore"
    }, 
    "vehicle" => { 
      "make" => "Toyota", 
      "model" => "Yaris", 
      "year" => 2005, 
      "color" => "Red", 
      "purchase_date" => #<Date: 2005-04-15 ((2453476j,0s,0n),+0s,2299161j)>
    }
  }, 
  {
    "owner" => { 
      "first_name" => "Joe", 
      "last_name" => "Black"
    }, 
    "vehicle" => { 
      "make" => "Volvo", 
      "model" => "V40", 
      "year" => 2015, 
      "color" => "Gold", 
      "purchase_date" => #<Date: 2016-03-02 ((2457450j,0s,0n),+0s,2299161j)>
    }
  }
] 
```
As you can see, the keys `owner`and `vehicle` in the mappings are the names of the entities. `first_name` and `last_name` are the attributes of the owner and will be used as the keys of the owner hash being returned. The same principle applies to `make, model, year, color, purchase_date` which are the attributes of the vehicle.

When the input data is an array of hashes the `header` in the mappings is the the hash key of the attribute (which is usually the same as the column name in a csv file or spreadsheet).

When the input data is an array of arrays the `header` in the mappings is the index of the attribute in the hash (zero-indexed position of the column in the csv). There is an example of this below.

## Mappings in ruby hashes

We can also use a ruby hash to store the mappings instead of using YAML. The hash would look like this:

```ruby
{ 
  "owner" => { 
    "first_name" => { 
      "header"=>"First Name" 
    }, 
    "last_name" => { 
      "header"=>"Last Name" 
    }
  }, 
  "vehicle" => { 
    "make" => { 
      "header" => "Make" 
    }, 
    "model" => { 
      "header" => "Model" 
    }, 
    "year" => { 
      "header" => "Year", 
      "converters" => { 
        "integer" => nil 
      } 
    }, 
    "color" => { 
      "header" => "Color" 
    }, 
    "purchase_date" => { 
      "header" => "Purchase Date", 
      "converters" => { 
        "date" => { 
          "date_format" => "%m/%d/%y" 
        }
      }
    }
  }
} 
```
## Mappings in hashes vs yml

Both approaches produce the same output. The difference is based on convenience. If you want to generate the mappings dynamically then you might want to use a ruby hash instead of a yml file. Using a ruby hash also allows you to specify lambdas or procs as [data converters](https://github.com/francisco-rojas/csv_converter/wiki/Data-Conversions).

Using a yml allows you to make changes in a config file without modifying your code. Additionally, you can make use of *aliases* to reuse blocks which might come handy when passing the same `default_values`, `empty_values` or `truthy_values`. More on that on [converter options](https://github.com/francisco-rojas/csv_converter/wiki/Data-Conversions#converter-options).

## Processing data based on headers

Refer to the examples above on how to process csv files with headers. Keep in mind, however, that if you are using "header converters" when using the ruby CSV library to load a csv file the value for `header` in the mappings must be the resulting header name after it has been processed. For example if the file has `First Name` as a column header and you load the file like this `CSV.read(path, headers: true, header_converters: :symbol)` then the value for `header` in the mappings must be `first_name` instead of `First Name`.

## Processing data based on column position

When processing a file without headers, e.i., an array of arrays instead of an array of hashes, you must specify the index of the column in the array for each attribute. Here are the mappings for our sample data file assuming it doesn't have a headers row:

```yml
owner:
  first_name:
    header: 0
  last_name:
    header: 1
vehicle:
  make:
    header: 2 
  model:
    header: 3
  year:
    header: 4
    converters:
      integer:
  color:
    header: 5
  purchase_date:
    header: 6
    converters:
      date:
        date_format: "%m/%d/%y"
```
It will produce the exact same output.

## Processing nested data

To process a file that contains a whole entity within a single column like in the following example where the whole vehicle data is contained within a single column:

```csv
First Name,Last Name,Vehicle
John,Smith,"Ford,Mustang,2000,Black,01/25/99"
Julian,Moore,"Toyota,Yaris,2005,Red,04/15/05"
Joe,Black,"Volvo,V40,2015,Gold,03/02/16"
```

| First Name  | Last Name |               Vehicle              |
| ----------- | --------- | ---------------------------------- |
| John        | Smith     | "Ford,Mustang,2000,Black,25/01/99" |
| Julian      | Moore     | "Toyota,Yaris,2005,Red,13/04/05"   |
| Joe         | Black     | "Volvo,V40,2015,Gold,03/02/16"     |

the *nested* option can be used to tell *csv_converter* that the column contains a nested entity. Nested data doesn't contain any headers so attributes are read based on their column position within the nested data. Here are the required mappings in order to process this data:

```yml
owner:
  first_name:
    header: First Name
  last_name:
    header: Last Name
vehicle:
  nested: true
  header: Vehicle
  separator: ","
  mappings:
    make:
      header: 0
    model:
      header: 1
    year:
      header: 2
    color:
      header: 3
    purchase_date:
      header: 4
      converters:
        date:
          date_format: "%m/%d/%y"
```
Notice that the `vehicle` key contains the flag `nested` which tells *csv_converter* that this entity is nested within the column `Vehicle`. The `separator` is optional, by default *csv_converter* will try to split the contents of the column on each comma (","). However, if the nested data is separated by another character like semicolon you can set it using the `separator` option. Finally, the `mappings` key contains the mappings for the nested data just like in the [processing data based on column position](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings#processing-data-based-on-column-position) section. These mappings produce the exact same output as the previous examples.

#### Try it yourself

```ruby
require 'csv'
require 'yaml'

data = <<-DATA
First Name,Last Name,Vehicle
John,Smith,"Ford,Mustang,2000,Black,01/25/99"
Julian,Moore,"Toyota,Yaris,2005,Red,04/15/05"
Joe,Black,"Volvo,V40,2015,Gold,03/02/16"
DATA

config = <<-MAPPINGS
owner:
  first_name:
    header: First Name
  last_name:
    header: Last Name
vehicle:
  nested: true
  header: Vehicle
  separator: ","
  mappings:
    make:
      header: 0
    model:
      header: 1
    year:
      header: 2
    color:
      header: 3
    purchase_date:
      header: 4
      converters:
        date:
          date_format: "%m/%d/%y"
MAPPINGS

rows = CSV.parse(data, headers: true)
mappings = YAML.load(config).with_indifferent_access
CSVConverter::FileProcessor.new('vehicle_owners.csv', rows, mappings).call
```