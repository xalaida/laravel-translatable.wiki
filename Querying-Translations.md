To perform database queries using translatable attributes, each strategy provides a set of query scopes.

## Eager loading



## `whereTranslatable`

You can execute `where` queries on translatable models using the `whereTranslatable` scope:

```php
$book = Book::whereTranslatable('title', 'Тіні незабутих предків')->first();
```

This query will search for books by the translatable `title` attribute according to the given value among translations for all locales.

To specify a specific locale to search for, it can be passed as the third argument:

```php
$book = Book::whereTranslatable('title', 'Тіні незабутих предків', 'uk')->first();
```

Also, you can use different operators for querying translatable records by passing it as the fourth argument:

```php
$books = Book::whereTranslatable('title', 'Тіні незабутих%', null, 'LIKE')->get();
```

The `or` scope is also available:

```php
$books = Book::query()
    ->whereTranslatable('title', 'Тіні незабутих предків', 'uk')
    ->orWhereTranslatable('title', 'Shadow unforgotten ancestors', 'en')
    ->get();
```

For more complex queries feel free to use custom [Laravel Relation Queries](https://laravel.com/docs/eloquent-relationships#querying-relationship-existence).

## `orderByTranslatable`

To sort models by translatable attribute, you can use the orderByTranslatable scope:

```php
$books = Book::orderByTranslatable('title')->get();
```

This method will sort the models by the current translator locale.

You can also sort models by custom locale:

```php
$books = Book::orderByTranslatable('title', 'desc', 'uk')->get();
```
