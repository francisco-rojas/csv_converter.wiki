## Mappings in YAML files

*csv_converter* assumes that one or more columns represent an entity. In the data sample provided we can identify two entities: *owner* and *vehicle*. The columns *First Name* and *Last Name* are attributes of the vehicle owner while *Make, Model, Year, color* and *Purchase Date* are attributes of the vehicle. All attributes are strings, except for _Year_ and _Purchase Date_ which are integers and dates respectively.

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
  color:
    header: Color
  purchase_date:
    header: Purchase Date
```

Given the previous input data and mappings _csv_converter_ will produce the following output:

```
[
  {
    "owner" => {
      "first_name" => "John", 
      "last_name" => "Smith"
    }, 
    "vehicle" => { 
      "make" => "Ford", 
      "model" => "Mustang", 
      "year" => "2000", 
      "color" => "Black", 
      "purchase_date" => "25/01/99"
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
      "year" => "2005", 
      "color" => "Red", 
      "purchase_date" => "13/04/05"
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
      "year" => "2015", 
      "color" => "Gold", 
      "purchase_date" => "03/02/16"
    }
  }
]
```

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

### Data conversions

In addition to grouping the data, *csv_converter* allows you to convert it into the data type specified in the mappings. For example, if we wanted to have *Year* converted into an integer and *Purchase Date* converted into a date, you can use the following mappings for those attributes:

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

which will produce the following output:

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
*csv_converter* supports data conversion to most of the native ruby classes but you can create a custom converter to process special cases. For more details on converters refer to the [Data Converters wiki](https://github.com/francisco-rojas/csv_converter/wiki/Data-Converters).


## Mappings in ruby hashes
## Processing data based on headers
## Processing data based on column position
## Processing nested data (csv within csv)