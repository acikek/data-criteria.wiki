Creating advancement criteria is via code is repetitive. I know this because I've made quite a few of them, even multiple during one coding session. I noticed just how much I was copy-pasting and editing things slightly but tediously.

Here's a sample criterion that takes an integer range:

```java
public class SampleCriterion extends AbstractCriterion<SampleCriterion.Conditions> {

    public static final Identifier ID = new Identifier("test:sample");
    
    @Override
    protected Conditions conditionsFromJson(JsonObject obj, EntityPredicate.Extended playerPredicate, AdvancementEntityPredicateDeserializer predicateDeserializer) {
        NumberRange.IntRange range = NumberRange.IntRange.fromJson(obj.get("range"));
        return new Conditions(range);
    }

    @Override
    public Identifier getId() {
        return ID;
    }

    public void trigger(ServerPlayerEntity player, int number) {
        trigger(player, conditions -> conditions.matches(number));
    }

    public static class Conditions extends AbstractCriterionConditions {

        public NumberRange.IntRange range;

        public Conditions(EntityPredicate.Extended entity, NumberRange.IntRange range) {
            super(ID, entity);
            this.range = range;
        }

        public boolean matches(int range) {
            return this.range.test(range);
        }

        @Override
        public JsonObject toJson(AdvancementEntityPredicateSerializer predicateSerializer) {
            JsonObject obj = super.toJson(predicateSerializer);
            obj.add("range", range.toJson());
            return obj;
       }
    }
}
```

If you strip out the actual number range part of the code, you get a massive skeleton! It's like this for every individual criterion you want to make. The monotonous part comes down to adding all the parameters, since it's essentially the same process over and over but with tiny differences. So not only is it unavoidably massive, it's boring as well.

Now take a look through [Purpeille's old criteria classes](https://github.com/acikek/purpeille/tree/4866075c3d6cc88e38212763488b6412e2e7fa01/src/main/java/com/acikek/purpeille/advancement). The skeleton remains the same, but there are only small differences between them. All of Minecraft's native advancement criteria are made this way as well.

There isn't a nice way to concisely abstract this system, so I made a library for it instead. I even made it data-driven for easier access.

## Tradeoffs

I've made the decision to keep the abstractions as simple as possible within Data Criteria. Criteria, you say? Oh, well those are just ordered lists of conditions that you pass an ordered list of values to. You might not want this abstraction. After all, within the code, you have full control over how things are checked and how things are deserialized or serialized. I've never capitalized on this freedom, though, and I haven't seen anybody do that either. Even so, you can just achieve the same complexity by creating `JsonPredicateContainer`s. 

Another important thing to consider is the `trigger` method on the criterion. When you have a hard-coded criterion class, you can call `trigger` directly on its instance and hopefully it has types for its parameters. In Data Criteria, this is impossible. Instead, the types are checked at runtime. This is a huge downside of this abstraction, but in my opinion, it's a worthy sacrifice. To mitigate any confusion, you can make helper methods with the proper statically-typed parameters in order, like so:

```java
public static void triggerSample(ServerPlayerEntity player, int number) {
    DataCriteriaAPI.trigger(new Identifier("test:sample"), player, number);
}
```