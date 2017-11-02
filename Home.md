House Haunters (WIP)

# Engine Reference

A few references for the engine.

## Events

The `Event` class is composed of only static members. 

There are three steps necessary in order to properly dispatch an event.  

1) Create an Event to dispatch. Use the `Event<Data_T>` class to define an event with a custom data type `Data_T`. This event should be a shared_ptr, which was the best way I could find to prevent object slicing. 

```cpp
auto event = std::make_shared< Event<std::string> >("Hello World"); 
```

2) Dispatch the event by either queuing it or triggering it. Queuing the event will save the dispatching of the event for the next update loop while triggering the event will immediately call the relevant listeners for the event. In both cases you must pass the event type.

```cpp
Events::queueEvent("my_event", event); 
// or
Events::triggerEvent("my_event", event); 

```
3) Create a listener and attach it to an event type. If the event type doesn't exist then it will be created automatically. Note that if an event is dispatched before the event type is created, then the program will fail silently. For this same reason make sure you spell the event type exactly the same way every time.
  The listener itself is simply a function that takes one argument, `std::shared_ptr< BasicEvent >`, but it has been typedefed to `base_event_type` for convenience. The simplest way to create the listener is with a lambda function. Inside that lambda function you will also want to dynamically cast the argument to an event with the appropriate type of data.

```c++
Events::addEventListener("my_event", [=](base_event_type e){
  Event<std::string> e = dynamic_cast< Event<std::string>& >(*event);
  // e.type -> "my_event"
  // e.data -> "Hello World"
}); 
```