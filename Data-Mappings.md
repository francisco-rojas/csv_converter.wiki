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
As you can see, the keys `owner`and `vehicle` in the YAML are the names of the entities. `first_name` and `last_name` are the attributes of the owner and will be used as the keys of the owner hash being returned. The same principle applies to `make, model, year, color, purchase_date` which are the attributes of the vehicle.

## Mappings in ruby hashes
## Processing data based on headers
## Processing data based on column position
## Processing nested data