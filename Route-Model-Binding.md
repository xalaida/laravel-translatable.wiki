You can use [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) feature to resolve models by a translatable attribute.

For example, let's set up the `Book` model to work with [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) with a translatable `slug` attribute.

The [Extra Table](https://github.com/nevadskiy/laravel-translatable/wiki/Extra-Table) strategy is best for this case.

#
#
#

```php
// routes/web.php
Route::get('posts/{post:slug}', 'BookController@show');
```

```php
// app/Http/Controllers/BookController.php
public function show(Book $book)
{
    // Book model is resolved by translated slug using the current locale.
}
```
