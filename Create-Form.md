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

You use form components in views just like any other Livewire component:

    @livewire('user-create-form')

Now all you have to do is update your form component class!

# Stubs
There are two stubs. One for create forms and one for update forms. Make sure to pass the `--action` parameter in the make command.