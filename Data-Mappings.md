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

## Processing data based on headers
## Processing data based on column position
## Processing nested data