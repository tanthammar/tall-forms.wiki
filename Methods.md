# Form component methods

```js
public function mount($model = null, $action = 'update', $showDelete = false): void
public function beforeFormProperties(): void
public function setFormProperties(): void
public function setup(): void
public function render(): Application|Factory|View
public function formView(): Application|Factory|View
public function fields(): array
public function updated($field): void
public function submit(): void
public function errorMessage($message): string|string[]
public function success(): void
public function create($form_data): void
public function delete(): Application|RedirectResponse|Redirector
public function saveAndStayResponse(): void
public function saveAndGoBackResponse(): Application|RedirectResponse|Redirector
public function saveAndStay(): void
public function saveAndGoBack(): void
```