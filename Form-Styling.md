# Component properties related to styling
```
    public bool $inline = true;
    public string $inlineLabelAlignment;

    public string $labelW;
    public string $fieldW;
```


### bool `$inline`
Can be overridden in field declaration

`true`
![Inline](../wiki/inline.png)

`false`

![Stacked](../wiki/stacked.png)


### string `$inlineLabelAlignment`
- A class to set the alignment of the label, in the label column, 
- default is `config('tall-forms.component-attributes.inline-label-alignment')`.

### string `$labelW`
- A class to set the width of the label column, 
- default is ` config('tall-forms.component-attributes.label-width')`.

### string `$fieldW`
- A class to set the width of the field column, 
- default is `config('tall-forms.component-attributes.field-width')`.

### Styling
- Most styling is made in the theme file
- Some parts of the main form component has Blade component classes you can extend or replace
- You can (**not recommended**) publish the views 
```
php artisan vendor:publish --tag=tall-form-views 
```

### Other options and attributes = **tall-forms config file**.
Please read more on the BaseField/Attributes AlpineJS page
```
php artisan vendor:publish --tag=tall-form-config
```
