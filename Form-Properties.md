```php 
// this page
    public bool $showSave = true;
    public bool $showDelete = true;
    public bool $showReset = true;
    public bool $showGoBack = true;
    public string $onKeyDownEnter;

// see Field/Base Field/Validation
    public bool $labelsAsAttributes = true;

// see form Data
    public Model $model;
    public array $form_data;
    public array $custom_data = [];


// see form Slots
    public string $beforeFormView;

    public string $headView;
    public string $formTitle;
    public string $formSubtitle;

    public string $footerView;
    public string $formFooterTitle;
    public string $formFooterSubtitle;

    public string $afterFormView;

// see form Styling
    public bool $inline = true;
    public string $inlineLabelAlignment;


    public string $labelW;
    public string $fieldW;

// see Wrapper Layout
    public bool $wrapWithView = true;
    public string $wrapViewPath;
    public string $layout;
```

### bool `$showSave`
Show the forms **save** button. 
See [Form Methods](../wiki/Form-Methods) page.

### bool `$showDelete`
Show the forms **delete** button. 
See [Form Methods](../wiki/Form-Methods) page.

### bool `$showReset`
Show the forms **reset** button that automatically resets 
the form fields to the **models initial value** or **each fields default value**.

### bool `$showGoBack`
Show the forms **save and go back** button.
Redirects the user to the previous page after the form is successfully submitted.

### bool `$onKeyDownEnter`
* Default: no action is set as default
* Applied to `wire:submit.prevent`
* Adds a component **method name** to the `<form>` tag that is executed when the user hits the enter key.

Example:
```php 
public function mount(Model $model)
{
    $this->onKeyDownEnter = 'saveAndStay', //or any other component method, wire:submit.prevent
}
```