You can use [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) feature to resolve models by a translatable attribute.

For example, let's set up the `Book` model to work with [Route Model Binding](https://laravel.com/docs/routing#route-model-binding) by a translatable `slug` attribute.

The [Extra Table](https://github.com/nevadskiy/laravel-translatable/wiki/Extra-Table) strategy is best for this case.

First we need to define 2 tables: `books` and `book_translations`, create them running the commands:

```php
php artisan make:migration create_books_table
php artisan make:migration create_book_translations_table
```

The simplest `books` table migration might look like this:

```php
Schema::create('books', function (Blueprint $table) {
    $table->id();
    $table->timestamps();
});
```

Define the unique `slug` field in the extra translations table:

```php
Schema::create('book_translations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('book_id')->references('id')->on('books');
    $table->string('locale', 2);
    $table->string('slug')->unique();
    $table->timestamps();

    $table->unique(['book_id', 'locale']);
});
```

The `Book` model will look like this:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;
use Nevadskiy\Translatable\Strategies\ExtraTable\HasTranslations;

class Book extends Model
{
    use HasTranslations; 

    protected $translatable = [
        'slug',
    ];
}
```

Now that all the settings are complete, we can use the model with the Route Model Binding.
For example, you can add the following route to the `routes/web.php` file:

```php
Route::get('books/{book:slug}', function (Book $book) {
    return view('books.show', ['book' => $book]);
});
```

The book model will be resolved from a route using the `slug` attribute.
