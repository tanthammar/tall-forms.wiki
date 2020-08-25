![Tall-form-file-upload](https://user-images.githubusercontent.com/21239634/91079382-43548a80-e644-11ea-9782-78709b0eda5d.gif)

![image](https://user-images.githubusercontent.com/21239634/91079617-8f073400-e644-11ea-8ee6-689ec6c70417.png)
![image](https://user-images.githubusercontent.com/21239634/91079750-c4138680-e644-11ea-834f-7a5fee6d1117.png)


# Documentation in progress
Sorry for taking so long but I discovered multiple Livewire bugs that I had to create workarounds for in order to make file uploading as smooth as possible.

### Bugs waiting to be solved:
I will update this package when these bugs are resolved, but you're safe to create file upload fields, I created workarounds.
- https://github.com/livewire/livewire/issues/1402
- https://github.com/livewire/livewire/issues/1401

### Preventing files to be stored if using custom validation
Livewire has default validation rules in its config file. This is all fine until you want to use custom validation. The problem is that the file gets uploaded before your custom validation is executed and the file remains on the server. I created a workaround that deletes the temporary file if the custom validation fails. The user is presented with a general error that you define in the config file.
- https://github.com/livewire/livewire/discussions/1400

### Forcing the user to clean up after themselves
Livewire does not perform any cleanup of the temp folder. This package hides the upload field and forces the user to delete uploaded files before they can select new ones.

# Definition
I have not yet had the time to create complete documentation.
But here are some quick instructions to get you going.
1. read configuration instruction in the main Livewire docs [storage disk AND default file validation ->](https://laravel-livewire.com/docs/file-uploads#configuration) ONLY storage and main validation rules are requried. The rest is handled by this package.
2. read livewire docs about scheduling cleanup of the temporary storage folder
3. read livewire docs about saving the files
4. republish or check the new options in this package config file
5. you have to create a new file icon (see this package config file)
6. **all file upload fields requires you to add a matching `property` to the class**
7. That's it. Everything else is automatic

[See the release note](https://github.com/tanthammar/tall-forms/releases)

# Very important, add property for the field
you must add the property to the form component
```php
public $photos; //without and form_data.
```

Definition example:
```php
Field::make('Upload photos', 'photos')
                ->file()
                ->multiple() //remove if you want single file upload
                ->help('Max 1024kb, png, jpeg, gif or tiff')//important for usability to inform about type/size limitations
                ->rules('nullable|mimes:png,jpg,jpeg,gif,tiff|max:1024'), //only if you want to override livewire main config validation
```

# saveFoo() - save the data
[**Important** read the LiveWire docs about saving files and setting up your storage disk ->](https://laravel-livewire.com/docs/file-uploads)

You must save the data your self, all file upload fields are excluded from the default save method. You can omit `FormData` in the method name, if it is an array like `form_data.name.sv` the method name becomes `saveNameSv()`

**The data is accessed via** the fields `name` property, like `$this->fieldname`.

### The method is executed **AFTER** the model is saved.
Meaning that you have access to `$this->model` even if this is a `create` form.

### Example for a file upload 'photo' field, that accepts a single file
```php
    public function savePhoto()
    {
        if (filled($this->photo)) $photo->store('photos');
        //do something with the model?
        filled($this->model) $this->model ...
    }
```

### Example for a file upload 'photos' field, that accepts multiple files
```php
    public function savePhotos()
    {
        if (filled($this->photos)) {
            foreach ($this->photos as $photo) {
                if (filled($photo)) $photo->store('photos');
            }
        }
        //do something with the model?
        filled($this->model) $this->model ...
    }
```

# Handling existing files
The field is only for adding files. It is a standard html5 file input type. If you want to handle existing files you could use the `Array` field, maybe in combination with making it a custom field. Or you can make it a custom field with a custom view. Read the example in the `Relationships` page for ideas on how to populate an Array field with existing data.

You can handle the update of the file list in either the `updatedFoo()` or the `saveFoo()` method. Depending on if you want to save the files in realtime or when the form is submitted.


# Teaser: Image cropper in progress
I am starting the development for a file upload with image cropper
![livewire-image-cropper](https://user-images.githubusercontent.com/21239634/91200464-7f98f100-e6ff-11ea-833b-b49c1cb986be.gif)
