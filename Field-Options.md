Default field value
    
    public function default($default)
    {
        $this->default = $default;
        return $this;
    }

Autocomplete

    public function autocomplete($autocomplete)
    {
        $this->autocomplete = $autocomplete;
        return $this;
    }

Placeholder text

    public function placeholder($placeholder)
    {
        $this->placeholder = $placeholder;
        return $this;
    }

Help text

    public function help($help)
    {
        $this->help = $help;
        return $this;
    }

Prefix text

    public function prefix($prefix)
    {
        $this->prefix = $prefix;
        return $this;
    }

Icon, placed before prefix if both are applied

    public function icon(string $icon): BaseField
    {
        $this->icon = $icon;
        return $this;
    }