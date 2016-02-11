# EventBus Pattern
The heart of the `EventBus` is the *Publisher-Subscriber* or *Source-Sink* event paradigm -- which allows the three following manipulation options:
```java
+ publish(<Event>) -> Void
+ subscribe(<EventClass>, <Source>, <Action>) -> <Subscription>
+ unsubscribe(<Subscription>) -> Void
```

## Define

To define an `Event` subclass, the following import statements must be first added to the file:
```java
import com.sciencesquad.health.health.events.Event;
import com.sciencesquad.health.health.events.Event.EventType;
```

The "subclass" is in reality just an interface that conforms to another interface, `Event`. At runtime, code will be generated to create a value class interpretation of this interface which can be used below. The definition is as simple as adding:
```java
@Immutable @EventType
public interface AppTrimMemory extends Event {
	int level();
}
```

This interface will usually be nested within the class that will be sending it. Also, note that the interface name does **not** end in "Event". This is because in code, you've already specified that it `extends Event`, so at runtime, the name of the generated class will be suffixed with `Event` automatically. This is done to decrease verbosity.

The parameters that the `Event` encodes don't need to be marked with an access modifier, but do need to be written as method prototypes (which is simply adding the `()` before the `;`). In addition, the rare case that an Event may want to provide a default value, interfaces cannot be used. 

Instead of the `interface` syntax, the `abstract class` syntax is also valid, like so:
```java
@Immutable @EventType
public static abstract class AppTrimMemory implements Event {
	public abstract int level();
}
```

With this syntactic style, you may specify default values:
```java
@Immutable @EventType
public static abstract class AppTrimMemory implements Event {
	@Default public int level() { return 0; }
}
```

The same code is used to create the `interface`-style and the `abstract class`-style `AppTrimMemoryEvent`. In the case of the latter, however, the `level` property need not be included, as a default implementation backs it up. **Use the `abstract class` syntax format sparingly, as for the case of `Event`s, it will be rare to need default properties.**

_**Note:** Any two `Event` subclasses may not share the same name **AND** be in the same package together. This is due to code generation conflicts with annotations._

## Publish

To send an `Event` to any possible sinks, you must first construct an `Event`:
```java
Event event = AppTrimMemoryEvent.from(this)
	.level(20)
	.create();
```
The builder pattern is used to provide a generic `Event` builder which works for any subclasses via compile-time class generation. The `Event` source is a mandatory parameter which must be supplied (which in this case, should be you, the object calling this method).

Once any fields required by the `Event` subclass are assigned, invoking `create()` on the builder will result in the Event. To now publish this event, it's as simple as calling `this.eventBus().publish(event)`. Alternatively, both building the `Event` and publishing it may be done in one step like so:
```java
this.eventBus().publish(AppTrimMemoryEvent.from(this).level(20).create());
```

The following combination of publishing to the `EventBus` after delaying and executing the lambda on the main thread can simulate (very vaguely) user interaction events:
```java
new Handler(getMainLooper()).postDelayed(() -> {
	this.eventBus().publish(AppTrimMemoryEvent.from(this).level(20).create());
}, 3 * 1000L /* 3 sec */);
```
This technique should only be used for debugging purposes, and the second parameter is encoded as milliseconds, so do not forget to multiply by `1000L` to both typecast and use human-readable seconds values like `3`.

## Subscribe
To create an `Event` sink, the `subscribe()` method can be used like so:
```java
Subscription sub = this.eventBus().subscribe(AppTrimMemoryEvent.class, null, event -> {
	Log.i(TAG, "Event: " + event);
});
```
which allows listening to any `AppTrimMemoryEvent` events from **any** source, since there was no specified source object (instead, we passed `null`). Upon an event being filtered down, the action given is invoked with the event passed as the parameter. The `Subscription` returned must be referenced strongly by the object, otherwise it will be automatically unsubscribed and deallocated, meaning, the `Event` sink will no longer run.

_**Note:** this lambda may be executed asynchronously, concurrently, or both, unless manually specified to the underlying bus architecture (which is not advised)._

_**Note:** the event itself knows its class type through `getClass()` and bundles the object source as `.source`, while the object sink is the object that received the event (essentially, you)._

_**Note:** using the `Module`'s version of this method allows the `Module` to manage the lifecycle of the `Subscription` and automatically `unsubscribe()` and deallocate it, when the `Module` deallocates. This is not always useful, though, because you may wish to listen to a certain event transiently._

## Unsubscribe
When the `Event` sink is no longer needed (i.e. you no longer need to listen to the event type), you should unsubscribe by one of the two methods here:
* `subscription.unsubscribe()`
* `this.eventBus.unsubscribe(subscription)`

Both invocations have the same net effect, and it does not matter which you use as of this iteration.