# TALL-stack form generator v2 upgrade guide

- New stubs, create.stub and update.stub
- Fix for checkboxes, automatically becomes array data
- **Breaking change:** Deleted mount() from form component
- **Breaking change:** renamed setup() to afterFormProperties()
- New LegacyForm trait to cover for breaking changes
- New Relationship field type support
- New Custom field type support
- New custom() field type support
- Updated make command to support multiple stub files
- New DefaultMount trait for slim components


# Breaking changes
Sometimes breaking changes are needed to improve usability.

- the `mount()` method is removed from the form component
  -  The mount() method was removed from the Form component to give you more freedom on which parameters you want to pass in your blade files. Having it in the main component also removes the need to support feature requests on what should be the default values. It was also necessary to move it to fully support Laravel Livewire Route model binding.
- `setup()` method renamed to `afterFormProperties()`
  - When deciding to make a breaking change, method names, inherited from an old package, was renamed. The new names improve code readability. All the form property methods now have a more logical naming:
    - beforeFormProperties()
    - setFormProperties()
    - afterFormProperties() (previously setup)

# v1 Legacy support (easy upgrade)
The easy way to upgrade to v2, is to use the new `LegacyMount` trait in existing components. 
1. search for `extends FormComponent` to find your forms
2. add the trait and all will work as it did before
```php
use Tanthammar\TallForms\Traits\LegacyMount;

class SomeForm extends FormComponent
{
    use LegacyMount;
```

