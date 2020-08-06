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

After making a component, you may want to edit the `fields`, `success`, `create`, `saveAndStayResponse` and `saveAndGoBackResponse` methods:
```php
    class UserCreateForm extends FormComponent
    {
        public function fields()
        {
            return [
                Field::make('Name')->input()->rules('required'),
            ];
        }
    
        // NOT needed if this is an "update" form
        public function success()
        {
            //default: $this->model->update($this->form_data);
        }

        //MUST add this method if this is a "create" form
        public function create($form_data)
        {
            User::create($form_data);
        }
    
        //optional
        public function saveAndStayResponse()
        {
            //default is to stay on the same page and display "Saved" next to the submit button
        }
        
        //optional
        public function saveAndGoBackResponse()
        {
            //defaults to returning back() to previous page
        }
    }
```

You don't have to use the `render()` method in your form component or worry about a component view, because the package handles that automatically.

**Protip: you can add the `FillsColumns` trait to your model for automatic `$fillable`s via database column names.**

# Using Form Components

You use form components in views just like any other Livewire component. Don't forget to prefix the component name with the `--path` you defined in the artisan `make:tall-form` command. The default `path` is `App/Http/Livewire/Forms`, wich would make the include syntax like this:

```blade
@livewire('forms.user-create-form')
//or
<livewire:forms.user-create-form />
```

Now all you have to do is update your form component class!

# Stubs
There are two stubs. One for create forms and one for update forms. Make sure to pass the `--action` parameter in the make command.

# mount($anything_you_want)
When you pass the `--action` parameter in the `make` command as `create` or `update` you get different mount() methods from the stub files.
You can pass anything you want to the mount method but you **always** have to call the `mount_form()` method

### create form stub - no $model needed

    public function mount()
    {
        $this->fill([
            'formTitle' => //auto populated with config value
            'action' => 'create', //from the --action option
            'spaMode' => true, //set prop $spaLayout to define a blade layout to wrap the form
            'showGoBack' => false, //or true
            //any other properties

        ]);
        $this->mount_form(); //do not remove! sets the form properties
    }

### update form stub - with route model binding or pass the $model

    use App\Models\SomeModel;

    public function mount(SomeModel $model)
    {
        $this->fill([
            'formTitle' => //auto populated with config value
            'action' => 'update', //from the --action option
            'spaMode' => true,  //set prop $spaLayout to define a blade layout to wrap the form
            'showGoBack' => false, //or true
            //any other properties
        ]);

        $this->mount_form($model); //do not remove! sets the form properties
    }

### DefaultMount trait
If you want to keep your components slim there is a `DefaultMount trait` you can use instead of the `mount()` method
```php
use Tanthammar\TallForms\FormComponent;
use Tanthammar\TallForms\Traits\DefaultMount;

class SomeComponent extends FormComponent
{
    use DefaultMount;
    //...
}
```

The default mount method:

    public function mount($model = null)
    {
        $this->mount_form($model);
    }
