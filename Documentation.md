## 📄 Documentation

##### Automatically store and retrieve translations of the model using translatable attributes

```php
$book = Book::where('title', 'Book about birds')->first();

app()->setLocale('uk');

$book->update(['title' => 'Книга о птицах']);

echo $book->title; // 'Книга о птицах'

app()->setLocale('en');

echo $book->title; // 'Book about birds'
```

##### Manually store and retrieve translations of the model

```php
$book = Book::where('title', 'Book about dolphins')->first();

$book->translate('title', 'Книга о дельфинах', 'uk');

echo $book->getTranslation('title', 'uk'); // 'Книга о дельфинах'
```

##### Methods for reading translation

| Method                    | Description                                                                                                                   |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `getTranslationOrDefault` | Retrieves a translation for the given attribute or a default value if a translation is missing.                               |
| `getTranslation`          | Retrieves a translation for the given attribute or `null` if a translation is missing.                                        |
| `getRawTranslation`       | Retrieves a translation without any Eloquent accessors applied for the given attribute or `null` if a translation is missing. |
| `getDefaultTranslation`   | Retrieves the value in a default locale.                                                                                      |

##### Translatable models creation

Note that translatable models will always be created in **default** locale even when the current locale is different.
Any translations can be attached only to **existing** models.

```php
app()->setLocale('de');
Book::create(...); // This will persist model as usual with the default application locale.
```

##### Displaying collection of models

The package automatically eager loads translations of the current locale for you, so you can easily retrieve collection of models as usual.

```php
// In a controller
app()->setLocale('uk');
$books = Book::paginate(20);

// In a view
@foreach ($books as $book)
    {{ $book->title }} // Shows a title in the current locale OR in the default locale if a translation is missing.
@endforeach
```  

##### Translations work with model accessors

```php
class Book extends Model
{
    // ...

    public function getTitleAttribute()
    {
        return Str::ucfirst($this->attributes['title']);
    }
}

$book = Book::create(['title' => 'book about birds']);
$book->translate('title', 'книга о птицах', 'uk');

// Using attribute with the current locale
app()->setLocale('uk');
echo $book->title; // 'Книга о птицах'

// Using getTranslate method
echo $book->getTranslation('title', 'uk'); // 'Книга о птицах'
```

##### Translations work with model mutators as well

```php
class Book extends Model
{
    public function setDescriptionAttribute($description)
    {
        $this->attributes['description'] = Str::substr($description, 0, 10);
    }
}

$book = Book::create(['description' => 'Very long description']);
$book->translate('description', 'Очень длинное описание', 'uk');

// Using attribute with the current locale
app()->setLocale('uk');
echo $book->description; // 'Очень длин'

// Using getTranslation method
echo $book->getTranslation('description', 'uk'); // 'Очень длин'
```

##### Querying models without translations

Sometimes you may need to query translatable model without the `translations` relation. You can do this using `withoutTranslationsScope` scope.

```php
$books = Book::withoutTranslationsScope()->get();
```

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

##### Disable auto loading

If you do not want to automatically load or save translations when you interact with a translatable property, you can disable the feature.

To disable it for a specific model, override the `getterAsTranslation` or `autoSaveTranslations` methods in your model like so.

```php
class Book extends Model
{
    use HasTranslations;

    protected $translatable = ['title'];

    public function getterAsTranslation()
    {
        return false;
    }

    public function autoSaveTranslations()
    {
        return false;
    }
}
```

Or globally for every model.

```php
use Nevadskiy\Translatable\Translatable;

class AppServiceProvider extends ServiceProvider
{
    public function boot()
    {
        $this->app[Translatable::class]->disableAutoLoading();
        $this->app[Translatable::class]->disableAutoSaving();
    }
}
```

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
