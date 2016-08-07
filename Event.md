# Summary#
Events are the only method by which services are allowed to use to communicate in the actor model.
# Format#
When an event is internal to the system it is represented by the Event Object which consists of:
* Up to one title or name
* Up to one type
* A Universally Unique Identifier (UUID)
* A Timestamp
* Any number of Fields which are represented by Key/Value pairs which are stored as type String
All Fields must be converted to String before being used to construct an event.
When an event is sent out of the system (ie: with a remote service or networked event queue) the Event Object is converted to a JSON. 

# Best Practices#

## Creating an Event##
When constructing an event the EventBuilder should be used. The EventBuilder enforces the construction of an Event with the UUID and timestamp as auto-generated fields. Alternatively the copy constructor may be used to create an Event which shares name, type, and Fields with another event; every Event Object must have it's own UUID and timestamp. 

## Converting Between Event Object and JSON##
When converting between Objects and JSON strings all properties of the event is preserved including UUID and timestamp.

## WARNING##
The UUID and the timestamp shall not be modified after an event is created. Events with different UUID's are counted as different events internally and the timestamp is always updated with the UUID. The secure way to create similar events is to use the copy constructor which does not copy the UUID or the timestamp. 