# Filters
## Names
* `keep_layers`
* `delete_layers`
* `filter_by_value`
* `filter_by_regex`
* `filter_by_function`

## Semantics
* `keep_layers` and `delete_layers` should return copy of object unless `inplace = True`. In that case function should modify object and return `None`.
* `filter_by_value`, `filter_by_regex` and `filter_by_function` should return iterator instead of list (lazy evaluation)
* Argument `restriction` of `filter_by_value` and `filter_by_regex` should be either dictionary or ordered dictionary.
* There should be warnings if keys of `restriction` do not match attributes of the layer.

 
 