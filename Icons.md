### [Also read the about icons on the options page->](https://github.com/tanthammar/tall-forms/wiki/Field-Options#iconicon-see-icons-page)
# Only applied to Field of type `input($html5inputType)`
# Publish the config file
- Publish the config file and set the path and name for the array field icons (used with Blade UI package).[see config](https://github.com/tanthammar/tall-forms/wiki/Config)

# Field icons
The `input` field has an icon option. The icon is placed before the prefix (applied with the `prefix($string)` method). Pass the path to the svg file.

```php
   Field::make('Email')->type('email')->icon('light/email')
```

# File upload icons
[See the file upload page](https://github.com/tanthammar/tall-forms/wiki/File-uploads)


# Requirements
- [Blade UI kit - blade-icons](https://github.com/blade-ui-kit/blade-icons). Follow the package installation instructions.
 - **Alternative**: publish the package views and find/replace `@svg()` tag in the source code. 


Example
```php
Field::make('Url')->input('url')->rules('required')->icon('light/globe')->prefix('https://'),
```