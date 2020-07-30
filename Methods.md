# Form Component Methods

```js
public function mount($model = null, $action = 'update', $showDelete = false): void
public function beforeFormProperties(): void
public function setFormProperties(): void
public function setup(): void
public function render(): Application|Factory|View
public function formView(): Application|Factory|View
public function fields(): array
public function updated($field): void
public function submit(): void
public function errorMessage($message): string|string[]
public function success(): void
public function create($form_data): void
public function delete(): Application|RedirectResponse|Redirector
public function saveAndStayResponse(): void
public function saveAndGoBackResponse(): Application|RedirectResponse|Redirector
public function saveAndStay(): void
public function saveAndGoBack(): void
```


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

### `setup()`
Executes after form_data is set. Example:
```php
    public function setup() {
        Gate::authorize('edit user');
        $this->fill([
            'formTitle' => trans('global.edit') . ' ' . trans('user.title_singular'),
            'action' => 'update', //or create,
            'showGoBack' => false,
        ]);
    }
```

### `fields()`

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

Declaring `Field`s is similar to declaring Laravel Nova fields. [Jump to the field declaration section](#form-field-declaration) to learn more.

### `rulesIgnoreRealtime()`

This method is used to set rules to ignore during realtime validation.

Example:

    public function rulesIgnoreRealtime()
    {
        return ['confirmed', new MyCustomRule];
    }
    
### `success()`

This method defines what actions should take place when the form is successfully submitted and validation has passed.

Example:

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
    
### `mount($model = null)`

This method sets the initial form properties. If you have to override it, be sure to call `$this->setFormProperties()`.

##### `$model`

The model instance passed to the form component.

Example:

    public function mount($model = null)
    {
        $this->setFormProperties();
        
        // my custom code
    }

### `render()`

This method renders the form component view. If you have to override it, be sure to `return $this->formView()`.

Example:

    public function render()
    {
        // my custom code
        
        return $this->formView();
    }