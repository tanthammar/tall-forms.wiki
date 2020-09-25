A simple way to try to keep boots from posting forms is to add a honeypot to your form.
- The trick is to `name` the field to something that a boot is very likely to auto populate with a value.
- Add a `validation` rule that the field should be empty using regex
- Add `autocomplete()` to prevent validation errors from browsers autocomplete  when the user tries to save the form.
- Make it `type('hidden')`
- Add the `class('nosy')` to prevent it from taking up space (see the installation tutorial for the nosy class)

```php
Input::make('Street') //name the field to something that a boot has a high likelihood to auto populate
    ->type('hidden')
    ->autocomplete('srteet') //deliberately misspelled autocomplete to avoid browser autofilling value in the honeypot
    ->custom() //just add custom to ignore this field when saving the model
    ->class('nosy') //see the installation tutorial
    ->default('hidden value')
    ->rules('regex:/^$/i'), //the honeypot should be empty
```

### Add the `nosy` class to your `app.css` file:
```css

/* honeypot field class */
.nosy {
    position: absolute;
    opacity: 0;
}
```

After editing the tailwind configs, don't forget to compile your css.
```
npm run dev
```