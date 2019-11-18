*csv_converter* takes tabulated data in the form of arrays or hashes and then groups and transforms such data based on the mappings provided. For example, let's assume we want to process the following _vehicle_owners.csv_ file (for a more complex example check out the [specs](https://github.com/francisco-rojas/csv_converter/tree/master/spec)):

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

This data represents a list of vehicles owned by a person. *csv_converter* assumes that one or more columns represent an entity. In the data sample provided we can identify two entities: owner and vehicle.

Now, let's say we want to associate each attribute to its corresponding entity and also convert some of these attributes such as *Year* and *Purchase Date* into *integer* and *date* objects respectively. Like this:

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
*csv_converter* can accomplish that based on the [data mappings](https://github.com/francisco-rojas/csv_converter/wiki/Data-Mappings) provided.

For *csv_converter* to produce the output it needs to receive the data either as an array of arrays or an array of hashes. Like this:

```ruby
[
  ["John", "Smith", "Ford", "Mustang", "2000", "Black", "01/25/99"], 
  ["Julian", "Moore", "Toyota", "Yaris", "2005", "Red", "04/15/05"], 
  ["Joe", "Black", "Volvo", "V40", "2015", "Gold", "03/02/16"]
]

[
  { "First Name"=>"John", "Last Name"=>"Smith", "Make"=>"Ford", "Model"=>"Mustang", "Year"=>"2000", "Color"=>"Black", "Purchase Date"=>"01/25/99" }, 
  { "First Name"=>"Julian", "Last Name"=>"Moore", "Make"=>"Toyota", "Model"=>"Yaris", "Year"=>"2005", "Color"=>"Red", "Purchase Date"=>"04/15/05" },  
  { "First Name"=>"Joe", "Last Name"=>"Black", "Make"=>"Volvo", "Model"=>"V40", "Year"=>"2015", "Color"=>"Gold", "Purchase Date"=>"03/02/16" } 
]
```
or any Enumerable, such as ruby's `CSV::Table`, where each item of the collection responds to the `[]` method to retrieve the data, such as ruby's `CSV::Row`.

#### Try it yourself

Here the code necessary to process the data above. This might be handy when following these guides.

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
Basically, `CSVConverter::FileProcessor` is the main class used to process a data file. The first argument it receives it's the name of the file, required only to provided a meaningful error message when anything goes wrong but for nothing else. The second argument it receives is the data to be processed as specified above and the last arguments are the mappings used to process such data.
