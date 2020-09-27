# All properties on this page are optional.

```php 
    public string $beforeFormView;

    public string $headView;
    public string $formTitle;
    public string $formSubtitle;


    public string $footerView;
    public string $formFooterTitle;
    public string $formFooterSubtitle;

    public string $afterFormView;
```

### `$beforeFormView`
* `$beforeFormView = 'path/your-blade-view-name'` 
* `@include` a blade view before the form, above the `$headView`/`$formTitle`, `$formSubtitle`

### `$headView` or `$formTitle` and `$formSubtitle`
![HeadView](../wiki/head-view.png)
* `$headView = 'path/your-blade-view-name'` `@include` a blade view in the `$headView` form slot, above the form. Disregards `$wrapWithView`.
* `$formTitle`, displayed above the form if `!$headView` or `!$wrapWithView`
* `$formSubtitle`, displayed above the form, below the `$formTitle`, if `!$headView` or `!$wrapWithView`
* `$wrapWithView`, see [Form Properties](../wiki/Form-Properties) page
* **Styling** in the config file
    * form-head
    * form-title
    * form-sub-title

`form-head.blade.php`
```blade
@if(empty($headView) && !$wrapWithView && ($formTitle || $formSubtitle))
//show formTitle and formSubtitle
@endif
@if(filled($headView))
    @include($headView)
@endif
```
### `$footerView` or `$formTitle` and `$formSubtitle`
![FooterTitle](../wiki/footer-title.png)
* `$footerView = 'path/your-blade-view-name'` `@include` a blade view in the `$footerView` form slot, **above the buttons**. 
* `$formFooterTitle`, displayed above the buttons if `!$footerView`
* `$formFooterSubtitle`, displayed above the buttons, below the `$formFooterTitle`, if `!$footerView`
* **Styling** in the config file
    * form-footer
    * form-footer-title
    * form-footer-sub-title

`form-footer.blade.php`
```blade
@if(empty($footerView) && ($formFooterTitle || $formFooterSubtitle))
//show formFooterTitle and formFooterSubtitle
@endif
@if(filled($footerView))
    @include($footerView)
@endif
```


### `$afterFormView`
* `$afterFormView = 'path/your-blade-view-name'` 
* `@include` a blade view after the form, below the buttons.
