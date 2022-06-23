With this strategy fallback translations are stored in the original model's table as usual.

Translations of custom (non-fallback) locales are stored in the single global `translations` table that holds translation for every model that uses [Single Table](#single-table-strategy) strategy.

![Database structure](./img/single-table-extended-strategy-example.png)

##### Usage

Add the `Nevadskiy\Translatable\Strategies\SingleTableExtended\HasTranslations` trait to your model and specify `translatable` attributes.

Publish the strategy migration using the command:

```bash
php artisan vendor:publish --tag=translations-migration
```

Execute the `migrate` command:

```bash
php artisan migrate
```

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

Note that you cannot create translatable model by setting translations only for custom locale since the model requires the fallback translations to be saved in the original table.
To avoid that you can mark translatable fields as nullable in the database migration or force a model creation in fallback locale.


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

