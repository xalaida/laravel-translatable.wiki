## 📄 Documentation

##### Querying translations

You can execute queries on translatable models by translatable attributes.

```php
$books = Book::whereTranslatable('title', 'Книга о жирафах')->get();
```

> It will also work with values in default locale.

If you want to query rows only by a specific locale, you should pass it by yourself.

$books = Book::whereTranslatable('title', 'Книга о жирафах', 'uk')->get();

Otherwise, the query builder will return matched rows within all available locales.

Also, you can use different operators for querying translations.

```php
$books = Book::whereTranslatable('title', 'Book about%', null, 'LIKE')->get();
// or
$books = Book::whereTranslatable('title', 'Книги о%', 'uk', 'LIKE')->get();
```

##### Ordering translations

Ordering models by a translatable attribute in the current locale.

```php
$books = Book::orderByTranslatable('title')->get();
```

Ordering models by a translatable attribute in the specific locale.

```php
$books = Book::orderByTranslatable('title', 'desc', 'de')->get();
```

For more complex queries - feel free to use [Laravel relation queries](https://laravel.com/docs/7.x/eloquent-relationships#querying-relationship-existence).

##### Route model binding

Translatable model can be easily resolved using **Route Model Binding** feature.

All you need to do to let Laravel resolve models by a translatable attribute is to set the needed locale that you want to be used for querying models **before** a request will reach `Illuminate\Routing\Middleware\SubstituteBindings::class` middleware.

The simplest solution is to create a new middleware, for example `SetLocaleMiddleware`, attach it to the route where you want to resolve translatable models, and register the middleware in the `$middlewarePriority` array of the `app/Http/Kernel.php` file above the `\Illuminate\Routing\Middleware\SubstituteBindings::class` class.


It may look like this:

```php
// app/Http/Middleware/SetLocaleMiddleware.php
public function handle($request, Closure $next)
{
    // Setting the current locale from cookie
    app()->setLocale($request->cookie('locale'));
}
```

```php
// app/Http/Kernel.php
protected $middlewareGroups = [
    'web' => [
        // ...
        \App\Http\Middleware\SetLocaleMiddleware::class, // <--- your middleware
        \Illuminate\Routing\Middleware\SubstituteBindings::class, // <--- bindings middleware
        // ...
    ],
];

protected $middlewarePriority = [
    // ...
    \App\Http\Middleware\SetLocaleMiddleware::class, // <--- your middleware above
    \Illuminate\Routing\Middleware\SubstituteBindings::class, // <--- bindings middleware below
    // ...
];
```

More about sorting middleware [here](https://laravel.com/docs/8.x/middleware#sorting-middleware).

```php
// routes/web.php
Route::get('posts/{post:slug}', 'BooksController@show');
```

```php
// app/Http/Controllers/BookController.php
public function show(Book $post)
{
    // Book model is resolved by translated slug using the current locale.
}
```
