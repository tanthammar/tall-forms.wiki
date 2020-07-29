Any [html5 input types](https://developer.mozilla.org/en-US/docs/Learn/Forms/HTML5_input_types)

    public function input($type = 'text')
    {
        $this->type = 'input';
        $this->input_type = $type;
        return $this;
    }

Textarea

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