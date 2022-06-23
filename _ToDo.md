## 🔨 To Do

- [x] full 100% test coverage
- [x] ci testing for different laravel versions
- [ ] add possibility to force model creation to fallback locale when custom locale is currently enabled for extended strategies. 
- [ ] add page for querying translatable models (eager loading, disable eager loading, scopes, etc)
- [ ] add info about custom translation model that it should not contain casts or accessors in custom model, but only in original table even it does not contain those fields (not extended values).   
- [ ] add page for model binding using extra table strategy
- [ ] add info how to use reverse translations from extra table (probably need to define separate custom model for that with no casts, just only with relation)
- [ ] add table builder console command for extra table strategy
- [ ] add possibility to define fallback locales array (localesForEagerLoading should call same array) that uses current and fallback by default and allows to use multiple locales to fallback ['uk', 'en']
- [ ] add possibility to define fallback behaviour that allows to fallback nullable values (not only missing values that throws an error) (consider making it as default) (probably use only for extra table strategy)
- [ ] add tests for reverse relation for extra table strategy
- [ ] simplify tests for different strategies (just make sure that strategy correctly sets and gets raw attributes and delegates it to translator)
- [ ] add possibility to delete/unset translations
- [ ] add plugin to translate models using third-party API translation services 
- [ ] cover `Translations` class with tests
- [ ] add possibility to eager load single model with translations for all locales (useful for alternate route generation).
- [ ] add plugin for auto-translation (for example using google translator API).
- [ ] add links to other plugins (nova, google translator api, etc.)
- [ ] `replicate` method should replicate model with all translations.
- [ ] command to show missing translations
- [ ] add doc to show how to add custom strategy or extend existing
- [ ] add json translations strategy (similar to spatie-translations)
- [ ] refactor eager loading scope to use array of locales syntax extracted to relation strategy (that allow to fallback not to only 2 locales but more, in future can support country specific locales)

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



## 
## 
## 
## 
## 
## 
## 

##### Eager loading

...

##### Lazy loading

...

##### Custom fallback locale

...

##### Custom translation model

...

---add example with uuid---

##### Raw translations

...

##### Route model binding

...

##### Restrictions

Note that you cannot create a translatable model by setting translations only for custom locale (without translations in fallback locale) because the model requires the fallback translations to be stored in the original entity table.

To avoid that you can mark translatable fields as nullable in the database migration or force a model creation in fallback locale and add translations to other locales after that.

#### Extra table extended strategy

---image that shows database structure---

...

...
...
...

### Fallback translations

...

### Fallback translations

...

### Storing translations

