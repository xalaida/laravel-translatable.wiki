The package provides 4 different strategies that determine how translations will be stored in the database:

* [Single Table](#single-table-strategy)
* [Single Table Extended](#single-table-extended-strategy)
* [Extra Table](#extra-table-strategy)
* [Extra Table Extended](#extra-table-extended-strategy)

## Extended strategies

The word **extended** in the strategy name indicates that this strategy can be added to existing models without having to change the structure of the database table, because the translations for the fallback locale are still stored in the original table, and only translations to custom (non-fallback) locales are stored separately.

---ДОДАТИ ОПИС ЩО ЗНАЧЕННЯ АТРИБУТІВ ЩО ПЕРЕКЛАДАЮТЬСЯ В ТАКИХ ТАБЛИЦЯХ АВТОМАТИЧНО ВВАЖАЮТЬСЯ ЯК ЗНАЧЕНЯН ДЛЯ FALLBACK ЛОКАЛІ---

## Links

Here you can read more about different approaches to storing translations in the database:

- https://medium.com/@cemalcanakgul/what-is-the-best-database-design-for-multi-language-data-b21982dd7265
- https://treewebsolutions.com/articles/multilanguage-database-design-in-mysql-6
