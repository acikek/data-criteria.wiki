You might want to read at least the beginning of [the JSON Predicates page](JSON-Predicates) before reading this page. Definitely refer to [the builtin predicate list](Builtin-Predicates) alongside this page.

## Concepts

A **parameter** has a name and a predicate type. The name is used when specifying criterion conditions in advancement JSON files. The predicate type is used for deserializing the predicate instance from the conditions, testing values, and serializing it again.

Parameters can also be marked as optional. If the conditions do not contain an optional parameter, no exception will be thrown; otherwise, the reverse is true. You can also pass `null` into an optional parameter, or nothing at all, when triggering with no effect.

## Via Datapacks

`criteria` is the datapack folder for new data criteria.

Each criterion file contains a `parameters` key, which is an array of objects. The format for these objects is as follows:
- `name`: The parameter name
- `type`: A predicate type ID; refer to the builtin predicate list above
  - This key can also be `list_of` to wrap the specified type into a `ListContainer` with the input type being `List<previous input type>`
- `optional`: Whether this parameter is optional; defaults to `false`

There is also a top-level `optional` key controlling what the default value for each `optional` key is if unspecified. Many criterias' *arguments* are not dynamic, but their values to check against may be; for example, maximum context is usually passed into the trigger method, then in the criterion conditions, some *constraints* are provided. This is where you might want all your parameters to be optional.

## Via Code

You can use the `CriterionBuilder` class to create a new criterion that uses the same systems as the datapack ones. You do not have to construct the `Parameter` instances manually. You can also access the individual container instances from the `JsonPredicates` class. For example:

```java
DataCriterion criterion = CriterionBuilder.create(new Identifiter("test:test_criterion"))
    .addParameter("number", JsonPredicates.INTEGER)
    .addParameter("condition", JsonPredicates.BOOLEAN, true) // optional = true
    .build();
// You also need to register the criterion manually. Use Fabric API's transitive access widener on 'Criteria' like so:
Criteria.register(criterion);
```

