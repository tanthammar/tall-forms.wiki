### `default($default)`

Sets the default value to use for the field.

##### `$default`

The default value.


    Field::make('City')->input()->default('Toronto'),



### `autocomplete($autocomplete)`

Sets the autocomplete value to use for the field.

##### `$autocomplete`

The autocomplete value.


    Field::make('Password')->input('password')->autocomplete('new-password'),


### `placeholder($placeholder)`

Sets the placeholder value to use for the field.

##### `$placeholder`

The placeholder value.


    Field::make('Country')->input()->placeholder('What country do you live in?'),



### `help($help)`

Sets the help text to use below the field.

##### `$help`

The help text.

    Field::make('City')->input()->help('Please enter your current city.'),



### `prefix($prefix)`

Sets the prefix text displayed in front of the field, with a gray background.

##### `$prefix`

The prefix text.

    Field::make('Url')->input('url')->prefix('https://'),




### `icon($icon)`

Sets the icon displayed in front of the field, with a gray background.

##### `$icon`

The path to the svg icon.

    Field::make('Url')->input('url')->icon('light/globe'),



Icon, placed before prefix if both are applied

    public function icon(string $icon): BaseField
    {
        $this->icon = $icon;
        return $this;
    }