
![image](https://user-images.githubusercontent.com/21239634/89547690-5a9f1580-d806-11ea-87a0-d03f4697e028.png)

# `range()`
Add the ->range() method to a field. 

### Required
- step() integer|float
- min() integer|float
- max() integer|float


```php
Field::make('Range')
    ->range()
    ->default(15)
    ->step(5)
    ->min(10)
    ->max(100)
    ->help('With some help text')
    ->rules([
        'nullable',
        'numeric',
        'between:10,100'
    ]),
```