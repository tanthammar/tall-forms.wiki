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

Pass a view `path.name` to replace the default field view. Useful for more complex field elements not included in the package.

    public function view($view)
    {
        $this->view = $view;
        return $this;
    }


Colspan. Integer. Default `6` of 6 columns

    public function colspan($width)
    {
        $this->colspan = $width;
        return $this;
    }


Field width. Default `sm:w-2/3`

    public function fieldWidth($class)
    {
        $this->fieldW = $class;
        return $this;
    }


Label width. Used only in inline form. Default `sm:w-1/3`

    public function labelWidth($class)
    {
        $this->labelW = $class;
        return $this;
    }


Field wrapper classes

    public function class($classes)
    {
        $this->class = $classes;
        return $this;
    }


Applied to the outer wrapper surrounding `Array` and `KeyVal` field groups. Default `rounded border bg-gray-50` 

    public function groupClass($classes)
    {
        $this->group_class = $classes;
        return $this;
    }