# AGE::Event (Class)
header: Event.h

Event abstract class. 

## Public methods
``` c++
virtual EventType GetEventType() const
```
Returns Event's type.

``` c++
virtual const char* Name() const
```
Return Event's name.

``` c++
virtual int CategoryFlags() const
```
Returns bitfield representing categories assigned to the Event.

``` c++
virtual const age_string_t ToString() const
```
Returns string representation of the Event. Mostly needed for easier logging.

``` c++
inline bool IsInCategory(EventCategory category)
```
Returns true if there is an overlap between Event's category bitfield and provided category.

``` c++
bool Handled
```
True if the Event is handled and must not being propagated further.

# AGE::EventDispatcher (Class)
header: Event.h

Event dispatcher.

## Public methods
``` c++
EventDispatcher(Event& e)
```
Constructor. Accepts an event to dispatch.

``` c++
template<typename E, typename F>
bool Dispatch(const F& func)
```
Dispatches event
Template type parameters:
  E - Event type.
  F - dispatch callback, will be deduced by compiler.
Parameters:
  func - dispatch callback. 

Returns true if event type is correct and an event was dispatched successfully.

# Related
## Macros
``` c++ 
#define EVENT_CLASS_TYPE(type)
```
