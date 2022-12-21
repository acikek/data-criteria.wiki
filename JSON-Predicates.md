A 'predicate' is a function that has a control value and outputs true or false when given a test value. In Java, the `Predicate` interface satisfies these constraints. However, due to the nature of advancements and Minecraft's data-driven systems, these predicates should also be able to be serialized and deserialized losslessly. 

Therefore, Data Criteria introduces a `JsonPredicate` abstract class extending `Predicate` that contains a `toJson` method. Deserializing needs to create a `JsonPredicate` while serializing needs an instance of one; therefore, deserializing must be done statically, and since Java's inheritance doesn't support static members, a new class `JsonPredicateContainer` is also provided.

A `JsonPredicateContainer` should have exactly one instance created and registered. The abstract class contains a `fromJson` method to deserialize and create its corresponding `JsonPredicate`.

## The Issue

Minecraft has numerous predicates covering items, blocks, entities, numbers, and more. They all have static `fromJson` methods, instance `toJson` methods and `test` methods (mostly). However, none of these are standardized; they're unique to their corresponding classes without falling under an interface like `JsonPredicate`. This is understandable for two reasons:

1. Having static-like inheritance requires a wrapper class like `JsonPredicateContainer`, which can be cumbersome to use, and
2. The `test` methods can have different parameter amounts, something that inheritance doesn't allow easily.

## The Solution

Regardless, Data Criteria needs standardization of these builtin predicates for its systems. The `JsonPredicateContainer` already covers the first problem, and since these systems won't be used in code outside of Data Criteria, there's no need to worry about how cumbersome it might be.

The second problem requires a bit of a workaround: requiring all test inputs to be single value regardless of how much information is needed. All this means is that predicates with multiple parameters will get their data shoved into one record class to be compatible with the `JsonPredicate` system. This is why the `Parameters` class in the API exists.

`JsonPredicateContainer` was designed with supporting these non-standard predicates in mind.

## Creating Containers

Here is a sample `JsonPredicateContainer` for a type `Sample`.

```java
public class SampleContainer extends JsonPredicateContainer<Sample, SampleContainer.Predicate> {

    @Override
    public Predicate fromJson(JsonElement element) {
        return new Predicate(Sample.fromJson(element));
    }

    // The "Single" class is a simple extension of JsonPredicate<T, P>.
    // It supplies a single type parameter to both of JsonPredicate's.
    // Normally, T describes the input test value and P describes the contained value (the one to test against).
    // For simple class equality checks, Single works well.
    public static class Predicate extends JsonPredicate.Single<Sample> {

        public Predicate(Sample sample) {
            super(new Builder.Single<Sample>().value(sample));
        }

        // Used for the dynamic parameter system. A parameter value is checked against this type before testing.
        // Generic shenanigans for class types are allowed. '(Class<Test<T>>) (Class<?>) Test.class' is used quite a bit in the builtin predicates.
        @Override
        public Class<Sample> getType() {
            return Sample.class;
        }

        @Override
        public boolean test(Sample sample) {
            return this.value.equals(sample);
        }

        @Override
        public JsonElement toJson() {
            return this.value.toJson();
        }
    }
}
```

That `Builder` passed into the predicate's constructor has methods for specifying the tester, serializer, class type, and value. You should only leave one of them off if you're doing something that takes up a lot of space and you'd rather override the method for clarity. We don't need to do that here, so let's apply this to the predicate class.

```java
    // ...
    public static class Predicate extends JsonPredicate.Single<Sample> {

        public Predicate(Sample sample) {
            super(new Builder.Single<Sample>()
                .value(sample)
                .type(Sample.class)
                .tester(sample::equals)
                .serializer(Sample::toJson));
        }
    }
    // ...
```

There's no need for the static class anymore. We can simplify this further by using a `JsonPredicate.Single<Sample>` directly in the container.

```java
public class SampleContainer extends JsonPredicateContainer<Sample, JsonPredicate.Single<Sample>> {

    @Override
    public JsonPredicate.Single<Sample> fromJson(JsonElement element) {
        Sample sample = Sample.fromJson(element);
        return new JsonPredicate.Single<>(new Builder.Single<Sample>()
                .value(sample)
                .type(Sample.class)
                .tester(sample::equals)
                .serializer(Sample::toJson));
    }
}
```

Come to think of it, there's not really a need for this class either if it's just one method. And we're just going to create one instance of it anyway. `JsonPredicateContainer` has a constructor that takes a `Function<JsonElement, JsonPredicate<T, P>>`. We can use that to further simplify our functionality.

```java
public static final JsonPredicateContainer<Sample, JsonPredicate.Single<Sample>> SAMPLE = new JsonPredicateContainer<>(element ->
    Sample sample = Sample.fromJson(element);
    // Since we're filling all the builder values, the paradigm no longer has use. We can just use the ordered constructor.
    return new JsonPredicate<>(sample, Sample.class, sample::equals, Sample::toJson);
);
```

> This is the way that almost all delegate containers to builtin Minecraft predicates are created.

In fact, there's a helper method that allows us to create equality containers even more concisely.

```java
public static final JsonPredicateContainer<Sample, JsonPredicate.Equality<Sample>> SAMPLE = DataCriteriaAPI.createEquality(
    Sample.class, Sample::toJson, Sample::fromJson
);
```

All of these containers are equivalent. It's up to you to decide what approach you want to take if you're creating one of your own. Browse through the `predicate` package and especially the `JsonPredicates` class for examples of different approaches.

We can now register this container like so:

```java
Registry.register(DataCriteriaAPI.getRegistry(), new Identifier("test", "sample"), SAMPLE);
```