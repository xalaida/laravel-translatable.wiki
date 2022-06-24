You can use [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) feature to resolve models by a translatable attribute.

For example, let's set up the `Book` model to work with [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) with a translatable `slug` attribute.

The [Extra Table](https://github.com/nevadskiy/laravel-translatable/wiki/Extra-Table) strategy is best for this case.

[//]: # (TODO: add migration example with unique slug field)
[//]: # (TODO: add model example)
[//]: # (TODO: add routes example)
[//]: # (TODO: add controller example)

#
#
#

```php
// routes/web.php
Route::get('books/{book:slug}', 'BookController@show');
```

```php
// app/Http/Controllers/BookController.php
public function show(Book $book)
{
    //
}
```
