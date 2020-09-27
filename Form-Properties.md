```php 
// this page
    public bool $showDelete = true;
    public bool $showReset = true;
    public bool $showGoBack = true;
    public string $onKeyDownEnter;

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

    public bool $wrapWithView = true;
    public string $wrapViewPath;

    public string $labelW;
    public string $fieldW;
```

### bool `$showDelete`
Show the forms **delete** button. 
<br>Add your own `delete()` method to your component or use the default one, provided by this package

This is the default `delete()` method:
```php 
    public function delete()
    {
        if (optional($this->model)->exists) {
            $this->model->delete();
            session()->flash('success', 'The object was deleted');
            return redirect(urldecode($this->previous));
        }
        return null;
    }
```

### bool `$showReset`
Show the forms **reset** button. 
Resets the form fields to the models initial value or each fields default value.

### bool `$showGoBack`
Show the forms **save and go back** button.
Redirects the user to the previous page after the form is successfully submitted.

### bool `$onKeyDownEnter`
* Default: no action is set as default
* Adds a component **method name** to the `<form>` tag that is executed when the user hits the enter key.

Example:
```php 
public function mount(Model $model)
{
    $this->onKeyDownEnter = 'saveAndStay', //or any other component method
}
```