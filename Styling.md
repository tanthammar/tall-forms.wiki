# Publish the source code

- Publish the form components view file if you want full control over the styling. [see config](https://github.com/tanthammar/tall-forms/wiki/Config)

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

### Custom view

[See view field option](https://github.com/tanthammar/tall-forms/wiki/Field-Options#viewview) Pass a view `path.name` to replace the default field view. Useful for more complex field elements not included in the package.



### Colspan. 
Integer. Default `6` of 6 columns

    Field::make('Name')->colspan(3),


### Field width. 
Default `sm:w-2/3`

    Field::make('Name')->width('md:w-1/3'),


### Label width. 
Used **only in inline form**. Default `sm:w-1/3`

    Field::make('Name')->labelWidth('sm:w-1/4'),


### Field wrapper classes
Optional classes to add to the field wrapper

   Field::make('Name')->class('bg-gray-300'),


### Array/KeyVal wrapper classes
Set on the Field declaration and applied to the outer wrapper surrounding `Array` and `KeyVal` field groups. Default `rounded border bg-gray-50` 

            Field::make(trans('fields.settings').' '.trans('fields.upfront'), 'upfronts')->keyval([
                KeyValField::make(trans('fields.upfront_auto'), 'auto')
                    ->checkbox()
                    ->placeholder(trans('fields.auto'))
                    ->help(trans('fields.upfront_auto_hint'))
                    ->rules('required|boolean')
                    ->colspan(12),
                KeyValField::make(trans('fields.amount'), 'amount')
                    ->input('number')
                    ->prefix('kr')
                    ->placeholder(300)
                    ->help(trans('fields.upfront_amount_hint'))
                    ->rules('nullable|numeric|integer|min:10')
                    ->colspan(6),
                KeyValField::make(trans('fields.percent'),'amount_percent')
                    ->input('number')
                    ->prefix('%')
                    ->placeholder(50)
                    ->help(trans('fields.percent_hint') . ' ' . trans('fields.upfront_percent_hint'))
                    ->rules('nullable|numeric|integer|between:1,100')
                    ->colspan(6),
            ])->help(trans('fields.upfront_help'))->groupClass(''),