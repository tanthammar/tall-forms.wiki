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

### Other options and attributes = **tall-forms config file**.
```
php artisan vendor:publish --tag=tall-form-config
```
