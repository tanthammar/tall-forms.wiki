### Access data
The data is always accessible via:
* `data_get($this->form_data, 'foo')`
* or the fields `name` property, like `$this->foo`, depending on how you setup your form

### Model
The model you pass in the `mount_form($model)` method is accessed as `$this->model`

### Exception
The `FileUpload` field is an exception. Livewire v2 requires you to define the property on the component.
This data is never available in the `form_data` property, you access it with `$this->foo`.