# Publish the source code

- **(NOT recommended)** Publish the form components view file if you want full control over the styling. [see config](https://github.com/tanthammar/tall-forms/wiki/Config)

# Config styling options
- Publish the config file for default form classes. [see config](https://github.com/tanthammar/tall-forms/wiki/Config) 

# Form wrapper classes

Defaults
```php
$form_wrapper = 'max-w-screen-lg mx-auto';
```
Set yor own:
```php
public function setup() {
    $this->fill([
        'formWrapper' => 'space separated css-classes',
    ]);
}
```


# Field declaration with styling methods, example:
```php
Field::make('City')
   ->input()
   ->rules('required')
   ->colspan(4)
   ->class('text-blue-800')
```

# Field styling methods

### `view(string $viewname)` Custom view

[See view field option](https://github.com/tanthammar/tall-forms/wiki/Field-Options#viewview) Pass a view `path.name` to replace the default field view. Useful for more complex field elements not included in the package.



### `colspan(int 6)` 
The component uses grid cols. **Default** `6` of 6 columns

    Field::make('Name')->colspan(3),


### `width(string $width)` 
Field width. **Default** `sm:w-2/3`

    Field::make('Name')->width('md:w-1/3'),


### `labelWidth(string $width)` 
Label width. Used **only in inline form**. **Default** `sm:w-1/3`

    Field::make('Name')->labelWidth('sm:w-1/4'),


### `class(string $class)` 
Field wrapper classes. Optional classes to add to the field wrapper

    Field::make('Name')->class('bg-gray-300'),



### `groupClass(string $classes)` 
Array/KeyVal wrapper classes. Set on the Field declaration and applied to the outer wrapper surrounding `Array` and `KeyVal` field groups. 

**Default** `rounded border bg-gray-50` 
```php
            Field::make(trans('fields.settings').' '.trans('fields.upfront'), 'upfronts')->keyval([
                KeyValField::make('Auto')->checkbox()->colspan(12),
                KeyValField::make('Amount')->input('number')->prefix('kr')->colspan(6),
                KeyValField::make('Percent')->input('number')->prefix('%')->colspan(6),
            ])->help(trans('fields.upfront_help'))->groupClass('bg-blue-300'),
```