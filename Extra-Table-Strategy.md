---image that shows database structure---

##### Usage

Let's make, for example, a translatable `Book` model that has 2 translatable attributes: `title` and `description`.

The model class may look like this:

```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;
use Nevadskiy\Translatable\Strategies\ExtraTable\HasTranslations;

class Book extends Model
{
    use HasTranslations; 

    protected $translatable = [
        'title', 
        'description',
    ];
}
```

And we need 2 tables: `books` and `book_translations`, let's create them:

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

And the `book_translations` table will contain the `title` and `description` fields:

```php
Schema::create('book_translations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('book_id')->references('id')->on('books')->cascadeOnDelete();
    $table->string('locale', 2);
    $table->string('title');
    $table->text('description');
    $table->timestamps();

    $table->unique(['book_id', 'locale']);
});
```

That's all. The model is now prepared to work with translations.

##### Custom foreign key

...

##### Custom table name

...

##### Custom model

By default, you do not need to create a separate model to work with the translation table.
The strategy uses one `Translation` model internally and dynamically sets the name of the table into it.

But if for some reason you need to create a custom translation model, then you can specify it by overriding the `getTranslationModelClass` method:

```php
<?php

namespace App;

use App\BookTranslation;
use Illuminate\Database\Eloquent\Model;
use Nevadskiy\Translatable\Strategies\ExtraTable\HasTranslations;

class Book extends Model
{
    use HasTranslations;

    public function getTranslationModelClass() : string
    {
        return BookTranslation::class;
    }
}
```

Or specify a custom model globally in the `App\Providers\AppServiceProvider` class:

```php
use Nevadskiy\Translatable\Strategies\ExtraTable\ExtraTableStrategy;
use App\Translation;

public function boot()
{
    ExtraTableStrategy::useModel(Translation::class);
}
```
