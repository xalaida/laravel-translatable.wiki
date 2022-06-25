## 🔨 To Do

- [ ] add info about custom translation model that it should not contain casts or accessors in custom model, but only in original table even it does not contain those fields (not extended values).    
- [ ] add scope `hasTranslatable('title', 'uk')`, `hasTranslatable('title', ['uk', 'en'])`
- [ ] add scope `doesntHaveTranslatable('title', 'uk')`, `doesntHaveTranslatable('title', ['uk', 'en'])`
- [ ] add demo page with full usage
- [ ] add possibility to switch locale during model binding or scope route model binding by currently set locale. need to test with advanced usage.
- [ ] add possibility to force model creation to fallback locale when custom locale is currently enabled for extended strategies 
- [ ] add page for querying translatable models (eager loading, disable eager loading, scopes, etc)
- [ ] add page for model binding using extra table strategy
- [ ] add table builder console command for extra table strategy
- [ ] add possibility to define fallback locales array (localesForEagerLoading should call same array) that uses current and fallback by default and allows to use multiple locales to fallback ['uk', 'en']
- [ ] add possibility to define fallback behaviour that allows to fallback nullable values (not only missing values that throws an error) (consider making it as default) (probably use only for extra table strategy)
- [ ] simplify tests for different strategies (just make sure that strategy correctly sets and gets raw attributes and delegates it to translator)
- [ ] add possibility to delete/unset translations
- [ ] add possibility to use route model binding model to eager load all locales (or given list of locales) similarly to `Route::get()->withTrashed()`
- [ ] add plugin to translate models using third-party API translation services 
- [ ] add possibility to eager load single model with translations for all locales (useful for alternate route generation).
- [ ] add plugin for auto-translation (for example using google translator API).
- [ ] `replicate` method should replicate model with all translations.
- [ ] command to show missing translations
- [ ] add doc to show how to add custom strategy or extend existing
- [ ] add json translations strategy (similar to spatie-translations)
- [ ] refactor eager loading scope to use array of locales syntax extracted to relation strategy (that allow to fallback not to only 2 locales but more, in future can support country specific locales)

##### Eager loading

...

##### Lazy loading

---add example with uuid---
