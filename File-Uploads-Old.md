# Old documentation do not use this.

#### Note
The current version of the package does not use the native Livewire file upload, it did not exist when this package was developed. **It will soon be added**

### Preparations
Define your paths in the config file
```
'storage_disk' => env('FORM_STORAGE_DISK', 'public'),
'storage_path' => env('FORM_STORAGE_PATH', 'uploads'),
```

### `file()`

Sets the field to be a `file` input element.

File fields should have a nullable `text` database column, and be cast to `array` in your model. 
This array will be populated with useful info for each file, including `file`, `disk`, `name`, `size`, and `mime_type`.

Example migration:

    $table->text('photos')->nullable();

Example model casting:

    protected $casts = ['photos' => 'array'];

Example field declaration:

    Field::make('Photos')->file(),
    
You can allow multiple file selections using the `multiple()` method:

    Field::make('Photos')->file()->multiple(),

# File icons
Define the path to your icons in the config file.
```
'file-icon' => 'light/' //used as light/{$mime_type}
```

You need icons with the following names:
- file-image
- file-audio
- file-video
- file-pdf
- file-word
- file-excel
- file-powerpoint
- file-alt
- file-code
- file-archive
- file

### Fontawesome
The default naming of the files are the same as fontawesome svg files naming. 

# Route `tall-forms.file-upload`
Please observe that this package registers a route named `tall-forms.file-upload` with the url `/tall-forms/file-upload`. 