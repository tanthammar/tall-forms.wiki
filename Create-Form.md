# Requirements
All forms requires you to add the `TallForm` trait to the Livewire Component.
```
use Tanthammar\TallForms\TallForm;
use Livewire\Component;

class SomeComponent extends Component
{
    use TallForm;
}
```
# Making Form Components
Using the `make` command:

    php artisan make:tall-form UserCreateForm --model=User --path=App --action=create

That command would create a new form component in `app/Http/Livewire/App` folder.

## Make command options:

    protected $signature = 'make:tall-form {name} {--model=Model} {--path=Forms} {--modelspath=Models\} {--action=create}';

* **path**: defaults to `App/Http/Livewire/Forms` folder
* **modelspath**: defaults to `App/Models/`
* **action**: create or update


# Set your actions

After making a component, you may want to edit the `fields`, `onCreateModel`, `onUpdateModel`, and `formTitle` methods:
```php
namespace App\Http\Livewire\App;

use App\User;
use Livewire\Component;
use Tanthammar\TallForms\Input;
use Tanthammar\TallForms\TallForm;

class UserCreateForm extends Component
{
    use TallForm;

    public function mount(?User $user)
    {
        //Gate::authorize()
        $this->fill([
            'formTitle' => trans('global.create').' '.trans('crud.user.title_singular'),
            'wrapWithView' => true,
            'showGoBack' => false,
        ]);
        $this->mount_form($user); // $user from hereon, called $this->model
    }
    
    public function onCreateModel($validated_data)
    {
        // Set the $model property in order to conditionally display fields when the model instance exists, on saveAndStayResponse()
        $this->model = User::create($validated_data);
    }

    // OPTIONAL method used for the "Save and stay" button, this method already exists in the TallForm trait
    public function onUpdateModel($validated_data)
    {
        $this->model = $this->model->update($validated_data);
    }
    
    public function fields()
    {
        return [
            Input::make('Name')->rules('required'),
        ];
    }
}
```

You don't have to use the `render()` method in your form component or worry about a component view, because the package handles that automatically.

**Protip: you can add the `FillsColumns` trait to your model for automatic `$fillable`s via database column names.**

### Model
The model you pass in the `mount_form($model)` method is accessed as `$this->model`


# Rendering form Components

You declare form components in views just like any other Livewire component. 
Don't forget to prefix the component name with the `--path` you defined 
in the artisan `make:tall-form` command. 
With the default `path` set to `App/Http/Livewire/Forms`, it would look like this:

```blade
<livewire:forms.user-create-form :user="$user"/>
```

# Stubs
There are two stubs. One for `create` forms and one for `update` forms. 
Make sure to pass the `--action` parameter in the make command.

The `--action=create` stub is suitable for forms with optional route model binding, example:
```php
Route::get('/user/{user?}', UserForm::class);
```
Read more about [route model binding ->](../wiki/Model-binding)