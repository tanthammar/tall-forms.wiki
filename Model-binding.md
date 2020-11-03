# Requirements
### 1. Add the trait
All forms requires you to add the `TallForm` trait to the Livewire Component.
```
use Tanthammar\TallForms\TallForm;
use Livewire\Component;

class SomeComponent extends Component
{
    use TallForm;
}
```

### 2. Bind a model
The form component expects an **eloquent** model instance via the `mount_form($model)` method. 
<br>It can either be a `new Model` instance or an existing one.

```php
public function mount(?SomeEloquentModel $model) {
    //Laravel automatically creates a new instance, if none is passed in the route
    $this->mount_form($model);
}
```


# Various ways to pass the model to the component

### In a view
blade
```php 
<livewire:some-component :model="$some_model" />
```
component
```php 
public function mount($model) {
    $this->mount_form($model);
}
```

### Route model binding
Using Livewire route, [full-page components](https://laravel-livewire.com/docs/2.x/rendering-components#page-components)
web.php
```php 
Route::get('/user/{user}', UserForm::class);
```
component
```php 
public function mount(User $user) {
    $this->mount_form($user);
}
```

### Optional model binding
Using Livewire route, [full-page components](https://laravel-livewire.com/docs/2.x/rendering-components#page-components)
web.php
```php
Route::get('/user/{user?}', UserForm::class);
```
component
```php
public function mount(?User $user) {
    //Laravel automatically creates a new User if none is passed in the route
    $this->mount_form($user);
}
```
