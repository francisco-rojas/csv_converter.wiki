Data converters are ruby classes that take the text representation of an attribute and converts it from string to the data type specified in the mappings.

### Data Converters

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
### Built in Converters

*csv_converter* has built in converters that you can use to transform text into most ruby objects. Some of these converters require extra information in order to convert the data, others don't.

A converter is just a PORO (Plain Old Ruby Object) that responds to `#call` and `#call!`. When initialized, the converter is passed the text data and the options provided in the mappings. You can check the full list of built in converters [here](https://github.com/francisco-rojas/csv_converter/tree/master/lib/csv_converter/converters) feel free to check their specs on sample usages and expected errors.

Let's analyze the `CSVConverter::Converters::DateConverter`

```ruby
# frozen_string_literal: true

module CSVConverter
  module Converters
    # Converts a string into a date
    class DateConverter < BaseConverter
      def initialize(raw_data, options = {})
        super(raw_data, options)

        raise CSVConverter::Error.new('no `date_format` provided', options) if options[:date_format].blank?
      end

      def call
        call!
      rescue CSVConverter::Error
        nullable_object
      end

      def call!
        Date.strptime(data, options[:date_format])
      rescue StandardError => e
        raise CSVConverter::Error.new(e.message, options)
      end

      private

      def nullable_object
        nil
      end
    end
  end
end
```

As the comment above the class definition states this class converts or parses a string into a date. It inherits from [`BaseConverter`](https://github.com/francisco-rojas/csv_converter/blob/master/lib/csv_converter/converters/base_converter.rb) which does two important things: first it defines the interface that each converter needs to implement; second it defines the `#data` method, which performs some validations on the data before it is used by `DateConverter`.

`DateConverter` overrides the `initializer` in order to raise an error if the option `date_format` is not provided in the mappings.

Then it defines the `#call` and `#call!` methods. All `#call!` does is take the input data and the provided `date_format` and parse the string into a date using `Date.strptime`. If an error is raised during the date parsing process then `#call!` wraps the error in a `CSVConverter::Error` object which will contain the error message as well as the `options` provided to the converter. Besides the options provided to the converter in the mappings the `options` hash will also contain the filename, the row number and the column header/position of the data in order to facilitate debugging issues in data files.

The `#call` method simply calls `#call!` catches the exception and returns the `nullable_object` for the converter. Whenever safe, the built-in converters will return and empty object of the expected class. For numeric or date objects, however, the built-in converters will simply return `nil`. You can check the source code of each converter so find out what its nullable object is.

### Converter options

**empty_values:** used when your file uses a specific word or character to identify the data as empty. For example, if the value "N/A" in a given column means that there is no data for such column then you can use `empty_values` to tell the converters to return the `default` value or the nullable object when such empty value is present.

### Custom Converter classes

### Callable objects as converters

### Aliasing Converters

### Order of execution