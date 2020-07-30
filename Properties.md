# Form Component properties

```php
    public $model;
    public $form_data;
    public $action;
    public $formTitle;
    public $showDelete = false;
    public $showGoBack = true;
    public $inline = true;
    public $spaMode = false;
    public $spaLayout = 'tall-forms::spa-layout';
    private static $storage_disk;
    private static $storage_path;
    public $form_wrapper = 'max-w-screen-lg mx-auto';
    public $previous;
```

### `$model`

Optional [Eloquent](https://laravel.com/docs/master/eloquent) model instance attached to the form component. This is passed in via the `@livewire` blade directive.

Example:

    @livewire('user-edit-form', ['model' => $user])
    
Example of using the model in the component `success` method:

    public function success()
    {
        $this->model->update($this->form_data);
    }
    
### `$form_data`

An array of the current data present in the form. This data is keyed with each field name.

Example:

    $name = $this->form_data['name'];
    
### `$storage_disk`

A static property which sets the disk to use for file uploads. Defaults to `public`.

Example:

    private static $storage_disk = 's3';
    
Or, via `.env` to apply globally:

    FORM_STORAGE_DISK="s3"
    
### `$storage_path`

A static property which sets the path to use for file uploads. Defaults to `uploads`.

Example:

    private static $storage_path = 'avatars';
    
Or, via `.env` to apply globally:

    FORM_STORAGE_PATH="avatars"