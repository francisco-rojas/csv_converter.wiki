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
### Built-in Converters

*csv_converter* has built in converters that you can use to transform text into most ruby objects. Some of these converters require extra information in order to convert the data, others don't.

A converter is just a PORO (Plain Old Ruby Object) that responds to `#call` and `#call!`. When initialized, the converter is passed the text data and the options provided in the mappings. You can check the full list of built in converters [here](https://github.com/francisco-rojas/csv_converter/tree/master/lib/csv_converter/converters), feel free to check their specs on sample usages and expected errors.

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

The `#call` method simply invokes `#call!`, catches the exception and returns the `nullable_object` for the converter. When safe, the built-in converters will return and empty object of the expected class. For numeric or date objects, however, the built-in converters will simply return `nil`. You can check the source code of each converter so find out what its nullable object is. Having said so, if you provide a `default` option in the mappings then the converter will return the default value you provided instead of the nullable object whenever the data input is empty.

### Converter options

There are some two converter options that work on all converters: `empty_values` and `default:

**empty_values:** is used when your file uses a specific word or character to identify the data as empty. For example, if the value "N/A" in a given column means that there is no data for such column then you can use `empty_values` to tell the converter to ignore the data (it will treat it as an empty value).

**default:** is used to tell a converter what data to use whenever the input data is evaluated as empty. For example, if you have a date column and you want to use a default date whenever the input data is empty you can provide the date as a string in the same format that you would expect, then `DateConverter` will receive this default date string and convert it into a date.  

The following options are specific to some converters:

**truthy_values:** is used by `BooleanConverter`. `BooleanConverter` evaluates a string into an boolean. However, in order for it to know what values are truthy and what values are falsey it needs to receive an array containing the list of values that are considered "truthy". For example, if your data file has a column with values such as: "Y" and "YES" that represent a boolean true then you can pass the list of truthy values in the mappings for the attribute.

**date_format:** as mentioned in the previous examples, **date_format** is used by `DateConverter` in order to properly parse a string into a ruby object. It represents the format in which a string date is represented.

**item_separator:** is required whenever you have a string that you want to split into an array using the `ArrayConverter`. Such a string must have a character separating each element. All you need to provide to `ArrayConverter` for it to work is the "separator". This option is also used by `HashConverter` in order to spit each element of a hash. For example, given the string `"a,b,c"`, in order to produce the array `["a", "b", "c"]` then `item_separator` must be set to `","`.

**key_value_separator:** is required by `HashConverter` to split keys and values apart. As mentioned above, **item_separator** is also required by `HashConverter`. For example, given the string `"a:1, b:2, c:3"`, in order to produce the hash: `{"a" => 1, "b" => 2, "c" => 3}` then `item_separator` must be set to `","` and `key_value_separator` must be set to `":"`.

#### Final notes on converters:

Converters can receive zero or more options. For example, you can provide three options in the mapping for a date attribute: `empty_values`, `default` and `date_format`. The converter will first check if the value is evaluated as empty, if so it will return the default value and then the default value will be parsed into a date using the date format provided.

Finally, if you define a custom converter, more on that below, you can provide any options that you might need for it and they will be passed on initialization.

For examples on how to use each of the converter options mentioned here please refer to the [specs](https://github.com/francisco-rojas/csv_converter/tree/master/spec/fixtures/files).

### Custom Converters

If you need to perform a custom transformation on your data that is not supported by any of the [built-in converters](https://github.com/francisco-rojas/csv_converter/tree/master/lib/csv_converter/converters) you can define your own converter and simply specify the class name of your converter in the mappings. It will be treated as any other converter and will be passed both the data being processed and the options provided in the mappings as explained [above](https://github.com/francisco-rojas/csv_converter/wiki/Data-Conversions#built-in-converters)

### Callable objects as converters

If you are providing the mappings using a ruby hash then you can provide a lambda or a proc as a converter as you can see [here](https://github.com/francisco-rojas/csv_converter/blob/master/spec/support/helpers.rb#L76). The callable object will be passed the same data that is passed to each converter on initialization.

### Converters Aliases

When providing the list of converters you can either provide the name of the class of the converter or the alias for such class. [Here](https://github.com/francisco-rojas/csv_converter/blob/master/lib/csv_converter.rb#L38) you can see the list of aliases for the built-in converters. In the specs you can also see mappings using class names and aliases.

If you are defining a custom converter you can add an alias for it by calling `CSVConverter.add_alias` or `CSVConverter.add_aliases` as you can see [here](https://github.com/francisco-rojas/csv_converter/blob/master/spec/csv_converter_spec.rb). Your aliases will take precedence over the built-in aliases.

### Converters Order of execution

You can provide zero or more converters for an attribute. Converters are invoked in the order in which they are provided. Keep in mind, however, that the result of each converter is passed as the data input to each subsequent converter being invoked.