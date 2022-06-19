The package provides 4 different strategies that determine how translations will be stored in the database:

- [Extra Table](Extra-Table-Strategy.md)
- [Extra Table Extended](Extra-Table-Extended-Strategy.md)
- [Single Table](Single-Table-Strategy.md)
- [Single Table Extended](Single-Table-Extended-Strategy.md)

## Extended strategies

The word **extended** in the strategy name indicates that this strategy can be easily added to **existing** models to **extend** them with translation functionality without having to change the structure of their database table.

Translatable attributes must be present in both the original table and the separate table for translations.

The values of translatable attributes in the original table are always considered translations for the fallback locale.

[//]: # (add example with a structure for the extra table extended table)
[//]: # (add link to extended table strategy to learn more)

## Links

Here you can read more about different approaches to storing translations in the database:

- https://medium.com/@cemalcanakgul/what-is-the-best-database-design-for-multi-language-data-b21982dd7265
- https://treewebsolutions.com/articles/multilanguage-database-design-in-mysql-6
