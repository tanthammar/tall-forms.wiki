# Inline form layout
```php
$this->inline = true
```
![InlineForm](https://user-images.githubusercontent.com/21239634/88694243-8f251a00-d100-11ea-9cac-561b0e50c0a3.png)

# Stacked form layout

```php
$this->inline = false
```
![StackedForm](https://user-images.githubusercontent.com/21239634/88694247-8fbdb080-d100-11ea-9572-20bee38c7618.png)


# Return the form as a view with Route::livewire
You can use [Livewire route registration](https://laravel-livewire.com/docs/rendering-components#route-registration) to directly return a component and benefit from **Laravel route model binding**.
Doing so, you can skip the step to create a laravel blade view. **No render method is needed.**


### Requirements for this feature
- Livewire assumes you have a layout stored in `resources/views/layouts/app.blade.php` that yields a "content" section `@yield('content')` 
- **Optional:** A laravel 7 Blade component: `pages/default.php` with a default `{$slot}`. It will be used as `<x-pages.default />`.
  - see at the bottom of this page, `$spaLayout` property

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

### resources/views/components/pages/default.blade.php example
```html
<x-layout.topbar>
    <div class="flex items-center h-full w-full">
        <h1 class="text-2xl font-semibold text-gray-900">{{ $title ?? '' }}</h1>
    </div>
</x-layout.topbar>
<x-session-notifications />
<main class="flex-1 relative z-0 overflow-y-auto py-6 focus:outline-none">
    <div class="w-full mt-4 px-0 sm:px-6 lg:px-8">
        {{ $slot }}
    </div>
</main>
```

# `$spaLayout` Form component property
**If you do not want to create/use the default blade component `<x-pages.default>`** You can create your own layout to use as a wrapper around the form component and set it as the `spaLayout` property. You can also publish the package views and customize to your liking.

Default property setting:

```php
   $spaLayout = 'tall-forms::spa-layout'
```

Default spa-layout.blade.php content:
```html
<x-pages.default :title="$formTitle">
    <div class="px-6 sm:px-0">
        @include('tall-forms::form-layout')
    </div>
</x-pages.default>
```

Set another view
```php
public function setup() {
    $this->fill([
        'spaLayout' => 'path.to.blade.component.name',
    ]);
}
```