### Request/Reply Pattern

Using an `EventBus` to publish and respond to events using Request/Reply.

It’s often the case that you want to receive a reply from a task executed on an EventBus’s configured `Dispatcher`. Reactor’s `EventBus` provides for more event handling models beyond the simple publish/subscribe model. You can also register a `Function` rather than a `Consumer` and have the `EventBus` automatically notify a `replyTo` key of the return value of the `Function`. Rather than using the `.on()` and `.notify()` methods, you use the `.receive()`, and `.send()` methods.

#### Request/Reply
````java
EventBus bus;

bus.on($("reply.sink"), ev -> {
  System.out.printf("Got %s on thread %s%n", ev, Thread.currentThread())
}); 

bus.receive($("job.sink"), ev -> {
  return doWork(ev);
}); 

bus.send("job.sink", Event.wrap("Hello World!", "reply.sink")); 
````
1. Assign a `Consumer` to handle all replies indiscriminantly.
2. Assign a `Function` to perform work in the `Consumer's Scheduler` and return a result.
3. Publish an `Event` into the bus using the given `replyTo` key.

If you don’t have a generic topic on which to publish replies, you can combine the request and reply operation into a single call using the `.sendAndReceive(Object, Event<?>, Consumer<Event<?>>)` method. This performs a `.send()` call and invokes the given replyTo callback on the `Consumer's Scheduler` when the Functions are invoked.

##### sendAndReceive()
````java
EventBus bus;

bus.receive($("job.sink"), (Event<String> ev) -> {
  return ev.getData().toUpperCase();
}); 

bus.sendAndReceive(
    "job.sink",
   Event.wrap("Hello World!"),
   s -> System.out.printf("Got %s on thread %s%n", s, Thread.currentThread())
); 
````
1. Assign a `Function` to perform work in the `Consumer's Scheduler` and return a result.
2. Publish an `Event` into the bus and schedule the given replyTo `Consumer` on the `Consumer's Scheduler`, passing the receive Function’s result as input.

### Cancelling a Task
Sometimes you want to cancel a task to cause it to stop responding to event notifications. The registration methods `.on()` and `.receive()` return a `Registration` object which, if a reference to it is held, can be used later to cancel a `Consumer` or `Function` for a given `Selector`.
````java
EventBus bus;

Registration reg = bus.on($("topic"),
                          s -> System.out.printf("Got %s on thread %s%n", s, Thread.currentThread()));

bus.notify("topic", Event.wrap("Hello World!")); 

// ...some time later...
reg.cancel(); 

// ...some time later...
bus.notify("topic", Event.wrap("Hello World!")); 
````
1. Publish an event to the given topic. Should print `Event.toString()` in the console.
2. Cancel the `Registration` to prevent further events from reaching the `Consumer`.
3. Nothing should happen as a result of this notification.

>>>
Keep in mind that cancelling a `Registration` involves accessing the internal `Registry` in an atomic way. In a system in which a large number of events are flowing into Consumers, it’s likely that your `Consumer` or `Function` might see some values after you’ve invoked the `.cancel()` method, but before the `Registry` has had a chance to clear the caches and remove the `Registration`. The `.cancel()` method could be described as a "request to cancel as soon as possible".

You’ll notice this behavior right away in test classes where there’s no time delay between the `.on()`, `.notify()`, and `.cancel()` invocations.
>>>