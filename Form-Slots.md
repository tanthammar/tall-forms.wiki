```php 
    public string $headView;
    public string $formTitle;
    public string $formSubtitle;

    public string $afterFormView;
    public string $beforeFormView;

    public string $footerView;
    public string $formFooterTitle;
    public string $formFooterSubtitle;
```
![HeadView](../wiki/head-view.png)
### `$headView`
* `$headView = 'path/your-blade-view-name'` `@include` a blade view in the `$headView` form slot, above the form. Disregards `$wrapWithView`.

### `$formTitle` and `$formSubtitle`
* `$formTitle`, displayed above the form if `!$headView` or `!$wrapWithView`
* `$formSubtitle`, displayed above the form, below the `$formTitle`, if `!$headView` or `!$wrapWithView`
* `$wrapWithView`, see [Form Properties](../wiki/Form-Properties) page
* **Styling** in the config file
    * form-head
    * form-title
    * form-sub-title

`form-head.blade.php`
```
@if(empty($headView) && !$wrapWithView && ($formTitle || $formSubtitle))
//show formTitle and formSubtitle
@endif
@if(filled($headView))
    @include($headView)
@endif
```