# Form Component Methods

```js
public function mount_form($model = null): void //see create form doc
public function beforeFormProperties(): void
public function afterFormProperties(): void
public function fields(): array
public function fields_updated($field): void //see validation page
public function rulesIgnoreRealtime(): array
public function success(): void
public function create($form_data): void // only needed for Create form type
public function delete(): Application|RedirectResponse|Redirector
public function saveAndStayResponse(): void
public function saveAndGoBackResponse(): Application|RedirectResponse|Redirector
public function render(): Application|Factory|View|Mixed
public function autoSelectSingleArrayValue(string $arrayName, string $field): void
```
# Mandatory component methods

### `fields()`,

This method returns an array of `Field`s to use in the form.

Example:
```php
public function fields()
    {
        return [
            Field::make('Name')->input()->rules('required'),
            Field::make('Email')->input('email')->rules(['required', 'email', 'unique:users,email']),
            Field::make('Password')->input('password')->rules(['required', 'min:8', 'confirmed']),
            Field::make('Confirm Password', 'password_confirmation')->input('password'),
        ];
    }
```
# Optional component methods

### `beforeFormProperties()`
Executes before form_data is set. Example:
```php
public function beforeFormProperties()
{
    $condition = true;
    if (!$condition) {
      session()->flash('negative', 'The condition is required!');
      return redirect(route('some_route'));
    } else {
        $this->model->some_prop = true;
    }
}
```

### `afterFormProperties()`
Executes after form_data is set. Example:
```php
    public function afterFormProperties() {
        $this->form_data['someField'] = //change the value of the populated form data
    }
```

Declaring `Field`s is similar to declaring Laravel Nova fields. [Jump to the field declaration section](#form-field-declaration) to learn more.

### `rulesIgnoreRealtime()`

This method is used to set rules to ignore during realtime validation.

Example:

    public function rulesIgnoreRealtime()
    {
        return ['confirmed', new MyCustomRule];
    }
    

### `fields_updated($field)`, edit values in realtime
[See Validation](https://github.com/tanthammar/tall-forms/wiki/Validation#fields_updatedfield)

### `updatedTheFieldName`, edit values in realtime
[See Validation](https://github.com/tanthammar/tall-forms/wiki/Validation#fields_updatedfield)


### `success()`, not needed
**The default success() method** updates the model or calls the `create()` method. Don't forget to set your models `$guarded` or `$fillable` attributes.
```php
public function success()
{
    ($this->action == 'update')
        ? $this->model->update($this->form_data)
        : $this->create($this->form_data);
}
```

If you want to **override** the default method executed when the form is successfully submitted and fields are validated successfully. 

Example, override default:

```php
    public function success()
    {
        $this->form_data['password'] = Hash::make($this->form_data['password']);

        User::create($this->form_data);
    }
```

### `delete()`
You probably want to override the default delete method. [See $showDelete property](https://github.com/tanthammar/tall-forms/wiki/Properties#showdelete)


    
### `saveAndStayResponse()`

This method defines the response after successful submission via the `Save` button. 

Example:

    public function saveAndStayResponse()
    {
        return redirect()->route('users.edit', $this->model->id);
    }
    
### `saveAndGoBackResponse()`

[Also read $showgoback property](https://github.com/tanthammar/tall-forms/wiki/Properties#showgoback)
 This method defines the response after successful submission via the `Save & Go Back` button. By default it uses a version of `redirect()->back()`. See the source code.

Example:

    public function saveAndGoBackResponse()
    {
        return redirect()->route('users.index');
    }
    


### `render()`, not needed

This method renders the form component view. If you have to **override** it, make sure to **`return $this->formView()`**.

Example:

    public function render()
    {
        // my custom code
        
        return $this->formView();
    }

### `autoSelectSingleArrayValue(string $arrayName, string $field)`
Auto populate a field with an option if there is only one value available. Initially developed for `BelongsTo` relationships where a query  might return only one model, but can be used for any field as a conditional value.

- $arrayName = Flat `array` with `key => value`. **IMPORTANT**: Please note that the method only works with a key/value array. It extracts the value, with php array_values(), and uses it to populate the field.
- $field = String. The name of the field that should be auto populated.
- **IMPORTANT NOTE**: This method can only be called after `form_data` is set, perfect for the `afterFormProperties()` method.

Example: If there is only one item in the users array, the user_id field will be auto populated.
```php
public $users;

// in the mount() method. Pretend this query only returns one model
$this->users = Users::query()->someScope()->select('id', 'name')->get()->pluck('id', 'name')->all();

// can only be used after form_data is generated
public function afterFormProperties()
{
    // just pass the string 'users', not $this->users
    $this->autoSelectSingleArrayValue('users', 'user_id');
}

// in the field() method
Field::make('Author', 'user_id')->select($this->users),
```
The method declaration
```php
    public function autoSelectSingleArrayValue(string $arrayName, string $field)
    {
        if (count($this->$arrayName) === 1) {
            $this->form_data[$field] = array_values($this->$arrayName);
        }
    }
```
