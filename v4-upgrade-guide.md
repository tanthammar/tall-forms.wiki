# TALL-stack form generator v4 upgrade guide

- Read Livewire upgrade guide

### Main changes
- $spaMode is now $wrapWithView
- $spaLayout is changed to $wrapViewPath
- $action (create/update) is removed


#### `tailwind.config.js` purge options
Add this package vendor path to Tailwind purge options, to include all classes when purging for production.

```js
    purge: {
        content: [
            './vendor/tanthammar/tall-forms/**/*.php',
        ],
    }
```

### The `mount()` method and optional model binding
Livewire v2 offers a slim way to automatic model binding. This only works if a model is passed to the component. 
If you want to generate a form to use for both updating and creating a model you might use optional route parameters. 
Doing so, you would have to adjust the `mount()` method to support situations where no model key is passed to the component.

Example
```php
Route::get('/user/{user?}', LivewireComponentName::class);
```

If you are **absolutely sure** that you **ALWAYS** pass a model key to the component you can do like this:

```php
public User $user;

public function mount()
{
    $this->mount_form($this->user);
}
```

If you **SOMETIMES** pass a model key, you would have to do like this
```php
// You do not need to declare the $user property here, it is handled by this package
// the $user will be accessed as $this->model

public function mount(?User $user)
{
    $this->mount_form($user);
}
```


