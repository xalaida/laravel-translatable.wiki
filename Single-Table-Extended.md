With this strategy fallback translations are stored in the original model's table as usual.

Translations of custom (non-fallback) locales are stored in the single global `translations` table that holds translation for every model that uses [Single Table](#single-table-strategy) strategy.

![Database structure](./img/single-table-extended-strategy-example.png)

## Usage

Let's make, for example, a translatable `Book` model that has 2 translatable attributes: `title` and `description`.

The model class may look like this:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;
use Nevadskiy\Translatable\Strategies\SingleTableExtended\HasTranslations;

class Book extends Model
{
    use HasTranslations; 

    protected $translatable = [
        'title', 
        'description',
    ];
}
```

And we need a `books` table, let's create it:

```php
php artisan make:migration create_books_table
```

The simplest `books` table migration might look like this:

```php
Schema::create('books', function (Blueprint $table) {
    $table->id();
    $table->string('title'); // Used for translations to the fallback locale.
    $table->text('description'); // Used for translations to the fallback locale.
    $table->timestamps();
});
```

Publish the strategy migration using the command:

```bash
php artisan vendor:publish --tag=translations-migration
```

Execute the `migrate` command:

```bash
php artisan migrate
```

## Configuration

All configuration options work similarly to the [Single Table](https://github.com/nevadskiy/laravel-translatable/wiki/Single-Table#configuration) strategy.

## Restrictions

Note that you cannot create a record for translatable model by setting translations only for custom locale (without translations in fallback locale) because the model requires the fallback translations to be stored in the original entity table.

```php
$this->app->setLocale('uk'); // The fallback locale is considered to be `en`.

$book = Book::create($attributes); // This will fail.
```

To avoid that you can mark translatable fields as nullable in the database migration or force a model creation in fallback locale and add translations to other locales after that.
