![livewire-image-cropper](https://user-images.githubusercontent.com/21239634/91200464-7f98f100-e6ff-11ea-833b-b49c1cb986be.gif)

# Requirements
- `@stack('styles')` in the head of your app layout, 
- `@stack('scripts')` **after** Livewire and AlpineJS script tags.
- Based on Croppie JS, https://github.com/Foliotek/Croppie (See below on how to auto include scripts.)

![ImageCropper](../wiki/image-cropper.png)
# Extends [BaseField](../wiki/BaseField)

# Additional methods

### ->dropZoneHelp(string $text)
### ->fileInfo(string $text)
### ->uploadButton(string $text)

### ->includeExternalScripts()
 * Pushes (once) external (cdn-links) for required scripts and styles to your layout
 * Not included by default
 * Omit this method if you import the scripts yourself, https://github.com/Foliotek/Croppie
         
### ->thumbnail(string $class)
* Image preview size (class) in relation to its container


### ->width(int $pixels)
* Cropper width in pixels

### ->height(int $pixels)
* Cropper height in pixels

### ->circle()
* Circular cropper shape

### ->square()
* Square cropper shape

### Example
```php 
ImageCropper::make('Single Image Cropper', 'single_base64')
    ->width(150)
    ->height(150)
    ->square()
    ->includeExternalScripts() //will only be included once if multiple imageCropper fields.
    ->thumbnail('w-1/4')
    ->dropZoneHelp('Drag an image here or click in this area')                      
```

# saveFoo() - save the data
- You must save the uploaded image your self. Read more about how to save ["Custom Data" ->](../wiki/Custom-Data#savefoo---save-the-data).
- The ImageCropper generates a base64 png

Based on the example above, where the field key = `single_base64`
```php
public function saveSingleBase64($base64png) {
    //validate and save as an image url on the model
}
```

# Existing files
This field loads an existing image if it is a valid image url. 
It is up to you to load the field correctly 
and save the field value as a valid url. 

### Blade component
```blade
<x-tall-image-cropper
    :field="$field"
    :temp-key="$temp_key"
    :image-url="data_get($this, $temp_key)"
/>
```

### Styling = Blade component
Extend Blade component (or override in config file)
```
Tanthammar\TallForms\Components\ImageCropper::class
```

### Button translations = config file
```js
 //form buttons translations
    'save' => 'global.save',
    'swap' => 'global.swap',
    'delete' => 'global.delete',
    'edit' => 'global.edit',
```

# Help wanted
- There is a JS error in browser console, that I haven't resolved. 
Would love some assistance to solve it! 
- **Everything is working**, so the error doesn't seem to affect anything, but it's annoying. 
