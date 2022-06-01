With this strategy all translatable attributes for all models are stored in the single `translations` table.

See an example of the database structure:

![Database structure](./img/single-table-strategy-example.png)

## Usage

Add the `Nevadskiy\Translatable\Strategies\SingleTable\HasTranslations` trait to your model and specify `translatable` attributes.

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
