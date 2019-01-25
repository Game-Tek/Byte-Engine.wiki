# Event Dispatcher
### The Event Dispatcher is the system in charge of managing Event messaging across the engine and gameplay.


## Class Usage
### Event Creation
To register an event you must first create a variable of type `uint16` to hold the EventId to which we'll refer to the event.

Then you have to call the `CreateEvent` function and assign it's return to the variable.

`uint16 MyEventId = EventDispatcher::CreateEvent()`

### Event Subscription
To subscribe to an event you have to call the `Subscribe` function and pass the EventId to the event you want to subscribe to and a function to call each time the event is dispatched.

`EventDispatcher::Subscribe(MyEventId, & MyClass::MyCallbackFunction)`

_How do i know the EventId to the event i want to subscribe to?_
All engine classes provide static methods to get relevant EventIds. In your case you should probably use the same approach, create static getter to the EventIds of the events you created in your game.