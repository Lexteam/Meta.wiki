Keys are a unique identifier for accessing meta from a ValueHolder.

```java
int time = holder.get(Keys.TIME).get();
```

The above above example shows an example of using ValueHolders, something of which is covered elsewhere.

## Storing keys
Most applications that use Meta API will choose to create a final class to contain all the Keys.

```java
public final class Keys {

    public final Key<Value<Integer>> TIME = KeyHelper.newSingleKey(Value.class); //TODO
}
```