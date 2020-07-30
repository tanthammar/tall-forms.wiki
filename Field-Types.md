### `input($type = 'text')`

Sets the field to be an `input` element. Defaults to `text`. 
Any [html5 input types](https://developer.mozilla.org/en-US/docs/Learn/Forms/HTML5_input_types)

    Field::make(trans('fields.title'), 'title')->input(),
    Field::make('Email')->input('email'),

    public function input($type = 'text')
    {
        $this->type = 'input';
        $this->input_type = $type;
        return $this;
    }

Textarea

    Field::make(trans('fields.description'), 'description')->textarea(8),

    public function textarea($rows = 2)
    {
        $this->type = 'textarea';
        $this->textarea_rows = $rows;
        return $this;
    }

Select

    public function select($options = [])
    {
        $this->type = 'select';
        $this->options($options);
        return $this;
    }

Checkbox

    public function checkbox()
    {
        $this->type = 'checkbox';
        return $this;
    }

Checkboxes

    public function checkboxes($options = [])
    {
        $this->type = 'checkboxes';
        $this->options($options);
        return $this;
    }

Radio

    public function radio($options = [])
    {
        $this->type = 'radio';
        $this->options($options);
        return $this;
    }

# Important for date inputs
The browser native date picker for html5 datetime-local input type, requires dateformat `Y-m-d\TH:i`.

You can cast the date field to the correct format with the field `default()` method.

Example
```php
Field::make(trans('fields.start_at'), 'start_at')
->input('datetime-local')
->default(now()->addDays(10)->format('Y-m-d\TH:i')),

```