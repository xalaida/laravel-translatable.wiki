## 🔨 To Do

- [ ] full 100% test coverage
- [ ] ci testing for different laravel versions
- [ ] add recommendation for unique index for extra table strategy (foreign key + locale), probably add table builder console command
- [ ] add possibility to define fallback locales array (localesForEagerLoading should call same array) that uses current and fallback by default and allows to use multiple locales to fallback ['uk', 'en']
- [ ] add possibility to define fallback behaviour that allows to fallback nullable values (not only missing values that throws an error) (consider making it as default) (probably use only for extra table strategy)
- [ ] add tests for reverse relation for extra table strategy
- [ ] simplify tests for different strategies (just make sure that strategy correctly sets and gets raw attributes and delegates it to translator)
- [ ] add possibility to delete/unset translations
- [ ] cover `Translations` class with tests
- [ ] add possibility to eager load single model with translations for all locales (useful for alternate route generation).
- [ ] add plugin for auto-translation (for example using google translator API).
- [ ] add links to other plugins (nova, google translator api, etc.)
- [ ] `replicate` method should replicate model with all translations.
- [ ] command to show missing translations
- [ ] add doc to show how to add custom strategy or extend existing
- [ ] add json translations strategy (similar to spatie-translations)
- [ ] refactor eager loading scope to use array of locales syntax extracted to relation strategy (that allow to fallback not to only 2 locales but more, in future can support country specific locales)
