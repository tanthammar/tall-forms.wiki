#### Sponsors only
Please 💗 [sponsor this package 🔗](https://github.com/sponsors/tanthammar) in order to get access to tabs. The **documentation** is available in the sponsor repository.

 
# `Tab` is not a field it's a form layout.
The Tab component does **_not_** extend the BaseField. 
It is a blade layout that prepends your form with 
tab links and splits the form into sections, displayed in tab containers.

![Tabs](../wiki/Tabs.png)

### `$errors->any()` are displayed below the tabs

![Tabs](../wiki/Tab-error.png)

### Tabs collapse to `<select>` on small screen

![Tabs](../wiki/TabsSelectOnMobile.png)


# Example
```php
Tab::make('Foo')->fields([
    KeyVal::make('Bar')->fields([
        Input::make('Baz'),
    ]),
]),

Tab::make('Bio')->fields([
    Input::make('Profession')->colspan(6)->rules('required'),
    Input::make('Spouse')->colspan(6)->rules('required'),
    Input::make('Pet')->colspan(6)->rules('required'),
    Input::make('Children')->colspan(6)->rules('required'),
])->tallIcon('icons.add-outline'),
```