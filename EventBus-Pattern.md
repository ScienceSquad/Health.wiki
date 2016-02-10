# EventBus Pattern
The heart of the `EventBus` is the *Publisher-Subscriber* or *Source-Sink* event paradigm -- which allows the three following manipulation options:
```java
+ publish(<Event>) -> Void
+ subscribe(<EventClass>, <Source>, <Action>) -> <Subscription>
+ unsubscribe(<Subscription>) -> Void
```

## Publish

To send an `Event` to any possible sinks, you must first construct an `Event`:
```java
Event event = Event.build(BridgeApplication.TrimMemoryEvent.class, this)
	.assign("level", 20);
	.create();
```
The `Event.build()` method internally invokes `new Event.Builder(...)` with the supplied arguments. The builder pattern is used to provide a generic `Event` builder which works for any subclasses via dynamic runtime reflection. The two mandatory parameters are the `eventClass` and the `Event` source (which in this case, should be you, the object calling this method).

Using the `assign()` flow, any **public and non-static** member fields (aka variables) can be assigned to, *as long as the property string matches the variable name exactly.* That is to say, if your `Event` subclass had a field `public String name`, you would assign the value by invoking `assign("name", "Bob")`.
_Note: Invoking `assign("name", 42)` will result in a `RuntimeException` as the expected type was `String`, but you passed an `int` which auto-boxes to `Integer` -- which is **not** a `String`.

Once any fields required by the `Event` subclass are assigned, invoking `create()` on the builder will result in the Event. To now publish this event, it's as simple as calling `this.eventBus().publish(event)`. Alternatively, both building the `Event` and publishing it may be done in one step like so:
```java
this.eventBus().publish(Event
	.build(BridgeApplication.TrimMemoryEvent.class, this)
	.assign("level", 20);
	.create());
```

The following combination of publishing to the `EventBus` after delaying and executing the lambda on the main thread can simulate (very vaguely) user interaction events:
```java
new Handler(getMainLooper()).postDelayed(() -> {
	this.eventBus().publish(Event.build(BridgeActivity.CreateEvent.class, this).create());
}, 3 * 1000L /* 3 sec */);
```
This technique should only be used for debugging purposes, and the second parameter is encoded as milliseconds, so do not forget to multiply by `1000L` to both typecast and use human-readable seconds values like `3`.

## Subscribe
To create an `Event` sink, the `subscribe()` method can be used like so:
```java
Subscription sub = this.eventBus().subscribe(BridgeActivity.CreateEvent.class, null, event -> {
	Log.i(TAG, "Event: " + event);
});
```
which allows listening to any `BridgeActivity.CreateEvent` events from **any** source, since there was no specified source object (instead, we passed `null`). Upon an event being filtered down, the action given is invoked with the event passed as the parameter. The `Subscription` returned must be referenced strongly by the object, otherwise it will be automatically unsubscribed and deallocated, meaning, the `Event` sink will no longer run.

_**Note:** this lambda may be executed asynchronously, concurrently, or both, unless manually specified to the underlying bus architecture (which is not advised)._

_**Note:** the event itself knows its class type through `getClass()` and bundles the object source as `.source`, while the object sink is the object that received the event (essentially, you)._

_**Note:** using the `Module`'s version of this method allows the `Module` to manage the lifecycle of the `Subscription` and automatically `unsubscribe()` and deallocate it, when the `Module` deallocates. This is not always useful, though, because you may wish to listen to a certain event transiently._

## Unsubscribe
When the `Event` sink is no longer needed (i.e. you no longer need to listen to the event type), you should unsubscribe by one of the two methods here:
* `subscription.unsubscribe()`
* `this.eventBus.unsubscribe(subscription)`

Both invocations have the same net effect, and it does not matter which you use as of this iteration.