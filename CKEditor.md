![CKEditor](../wiki/CKEditor.png)

### 🤝 This field is made in collaboration with [Mert Aşan](https://github.com/mertasan).
* Based on [CKEditor 5](https://ckeditor.com/docs/ckeditor5/latest/index.html)

#### Sponsors only
Please 💗 [sponsor this package 🔗](https://github.com/sponsors/tanthammar) in order to get access to CKEditor.
The **documentation** is available in the sponsor repository.


# Example
#### Supported editor types
* classic
* inline
* balloon
* balloon-block


### Editor configuration options
https://ckeditor.com/docs/ckeditor5/latest/builds/guides/integration/configuration.html
```php
CKEditor::make('Description')
      ->includeExternalScripts()
      ->default('Hello World')
      ->type('classic') //set editor type
      ->options([...]) //set editor options
      ->rules('required|string')
``` 
