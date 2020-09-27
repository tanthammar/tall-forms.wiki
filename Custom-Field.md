# Forget the label, help and error messages.
You do not have to create code for labels, help or error messages when creating custom fields.
They are handled by this package. All fields are automatically wrapped with the default field slots.

### 1. Create a `class` that extends `Tanthammar\TallForm\BaseField`
* Name your class in a **non-conflicting** and **descriptive** way
* add the `$type` property, **naming rule** = slug casing the class name.

```php
namespace YourNameSpace;

class MyField extends BaseField
{
    public $type = 'my-field'; //required property!
    public $specialProp; //example adding your own properties

    //now your field has access to all BaseField methods, you can override them or add more
    public function specialProp($prop): self
    {
        $this->specialProp = $prop;
        return $this;
    }
}
```

### 2. Create a corresponding **Blade component class**, with the **same name**
* Minimum requirements is to pass the `$field` and the `$temp_key`
```php
use Illuminate\View\View;
use Illuminate\View\Component;
use YourNameSpace\MyField as Field;
use Tanthammar\TallForms\Traits\Helpers;

class MyField extends Component
{
    use Helpers;

    public Field $field;
    public string $temp_key;

    public function __construct(Field $field, string $tempKey)
    {
        $this->field = $field;
        $this->temp_key = $tempKey;
    }

    public function render(): View
    {
        return view('tall-forms::components.my-field'); //observe the file name
    }
```

### 3. Make the Blade component compatible with `$field` attributes
If you want to share your field, it is required that you use the same method naming as all other fields.
* Apply the `options()`, `class()` and `error()` methods.
```php
   public function options(): array
    {
        $custom = $this->field->getAttr('input');
        $default = [
            $this->field->wire => $this->temp_key,
            'type' => 'text', //example when using an input field
            'name' => $this->temp_key,
            'class' => $this->class()
        ];
        return array_merge($default, $custom);
    }

    public function class()
    {
        $class = "form-input my-1 w-full "; //example class from a default input field
        $class .= $this->field->class;
        return Helpers::unique_words($class);
    }

    public function error()//example class from a default input field
    {
        return Helpers::unique_words($this->class()." border-red-300 text-red-900 placeholder-red-300 focus:border-red-300 focus:shadow-outline-red");
    }
```

### 4. Create the blade component view
* `resources/views/components/my-field.blade.php`. _**Name the view the same as the field `$type`**_.
* You have access to the `$field` and all **component attributes** in your blade view.
    
Example using an input field based on `MyField` blade component class:
```blade
<div>{{ $field->specialProp }}</div>
<input
    value="{{ old($temp_key) }}"
    @foreach($options() as $key => $value) {{$key}}="{{$value}}" @endforeach
    {{ $attributes->merge(['class' => $errors->has($temp_key) ? $error() : $class() ]) }} />
```


#### 5. Create the field blade view
* `resources/views/fields/my-field.blade.php`. _**Name the view the same as the field `$type`**_.
* use the blade component you just created
```
<x-my-component :field="$field" :temp-key="$temp_key" />
```

### Troubleshooting
There are several unresolved issues with Livewire (v2), loosing `$this` context. 
If you run into errors where you get a message that the **property or method does not exist** in `Livewire\LivewireViewCompilerEngine`. 
Then you are probably trying to access <br>`{{$this->someComponentMethod()}}` or `{{$this->someComponentProperty}}` or `{{$someComponentProperty}}`. 
<br>To get around this propblem, you will have to pass the property from the field blade view to the blade component. 
I have several open issues on this topic in the Livewire repo. Will update this comment when/if they are resolved.
* [$this looses its context with nested component in deeply nested layout](https://github.com/livewire/livewire/issues/1653)
* [$this looses its context depending on where a file input is placed in the component view](https://github.com/livewire/livewire/issues/1401)

Also, I am sad to say that `@entangle`, at the time of writing (2020-09-27), is very unstable. 
I would recommend not to create any fields yet, that rely on it. 
[Current `@entangle` issues](https://github.com/livewire/livewire/issues?q=entangle)

# Please share your field!
If you make a new field. Please share it! Make a PR or paste the code in an issue, and I'll add it to the package.