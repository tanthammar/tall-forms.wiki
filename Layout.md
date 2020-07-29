# Return the form as a view with Route::livewire
You can use [Livewire route registration](https://laravel-livewire.com/docs/rendering-components#route-registration) to directly return a component and benefit from **Laravel route model binding**.
Doing so, you can skip the step to create a laravel blade view. **No render method is needed.**


### Requirements for this feature
- Livewire assumes you have a layout stored in `resources/views/layouts/app.blade.php` that yields a "content" section `@yield('content')` 
- A laravel 7 Blade component: `pages/default.php` with a default `{$slot}`. It will be used as `<x-pages.default />`.

routes/web.php
```
Route::livewire('/users/edit/{$user}', 'users.edit');
```

Users/Edit.php
```
use App\User;

//override the tall-form components mount method
    public function mount(User $user, $action = 'update', $showDelete = false)
    {
        $this->model = $user;
        $this->beforeFormProperties();
        $this->setFormProperties($user);
        $this->action = $action;
        $this->showDelete = $showDelete;
        $this->spaMode = true;
        $this->setup();
        $this->previous = \URL::previous();  //used for saveAndGoBack
    }

```

### Wrap the form with a page design
Simply setting the property `spaMode` to true will wrap your form with `<x-pages.default />`. Don't forget to create the blade component.
```
$this->spaMode = true;
```

#### ("spaMode" property name explained:)
In the early stages of the Livewire community, Route::livewire was nick-named SPA-routes.