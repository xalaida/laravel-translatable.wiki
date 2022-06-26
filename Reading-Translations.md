To read translatable attributes, you can use the regular attributes of the model:

[//]: # (add info about casts, accessors and mutators)

```php
echo $book->title;
```

If the translation exists for the model, it will be successfully retrieved in the current application locale.
Otherwise, the [fallback](./Fallback-Translations.md) translation will be used.

## Translator instance

When interacting with translatable model attributes, the model internally delegates all operations to the `Translator` instance (just like Eloquent does with the `Builder` instance to build database queries).

But you can interact with the `Translator` directly to gain more control over the translatable attributes.
There are some methods you can use to read translations:

### `get()`

To retrieve the translation of the attribute in the current locale, use the `get` method:

```php
echo $book->translator()->get('title');
```

You can also retrieve the translation of the attribute in a custom locale:

```php
echo $book->translator()->get('title', 'uk');
```

### `getOrFail()`

The method works identically to the `get` but when the translation is missing instead of the fallback translation, the `Nevadskiy\Translatable\Exceptions\TranslationMissingException` exception will be thrown.

```php
echo $book->translator()->getOrFail('title', 'uk');
```

### `getOr()`

Sometimes you want to return a custom value when the translation is missing instead of the default value in the fallback locale. To do this, you can use the `getOr` method:

```php
echo $book->translator()->getOr('title', 'uk', function () {
    return 'Переклад відсутній'
});
```

Or for the current application locale by passing `null` for the `$locale` argument:

```php
echo $book->translator()->getOr('title', null, function () {
    return __('Translation is missing.')
});
```

### `getRawOrFail()`

To get the raw translation value from the database without modifying the attribute (without accessors or casts), you can use the `getRawOrFail` method.

```php
echo $book->translator()->getRawOrFail('title', 'uk');
```

This method will return a value if the translation was written to the database or the `Nevadskiy\Translatable\Exceptions\TranslationMissingException` exception will be thrown.

### `has()`

To check if a translation exists in the database for the given locale, you can use the `has` method:

```php
$book->translator()->has('title', 'uk')
```
